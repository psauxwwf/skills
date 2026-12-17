# Taskfile.yml

`Taskfile.yml` is the single entry point for builds and checks. All tasks have
`desc`, paths and parameters live in `vars`, and destructive tasks are guarded by
`preconditions`.

The reference `Taskfile.yml` in the repository root is canonical: new tasks and
projects copy its structure, variable names, and command set. If there is a
mismatch, the file in the root wins.

```yaml
---
# yaml-language-server: $schema=https://taskfile.dev/schema.json
version: "3"

vars:
  GOBIN: go
  GO_PACKAGES: "./..."
  BIN: "{{.ROOT_DIR}}/bin"
  APP: icapbroker
  APP_BIN: "{{.BIN}}/{{.APP}}"
  VERSION:
    sh: git describe --tags --always --dirty 2>/dev/null || echo dev
  COMMIT:
    sh: git rev-parse --short HEAD 2>/dev/null || echo none
  LDFLAGS: "-extldflags '-static' -w -s -buildid="
  GCFLAGS: "all=-dwarf=false -l"
  VERSION_LDFLAGS: "-X main.version={{.VERSION}} -X main.commit={{.COMMIT}}"

tasks:
  setup:
    desc: Set up the build directory
    internal: true
    silent: true
    cmds:
      - mkdir -p "{{.BIN}}"

  check:
    desc: Run Go static analysis
    dir: "{{.ROOT_DIR}}"
    cmds:
      - "{{.GOBIN}} vet {{.GO_PACKAGES}}"
      - "{{.GOBIN}} fmt {{.GO_PACKAGES}}"
      - "{{.GOBIN}} fix {{.GO_PACKAGES}}"

  test:
    desc: Run Go tests
    dir: "{{.ROOT_DIR}}"
    deps: [check]
    cmds:
      - "{{.GOBIN}} test {{.GO_PACKAGES}}"
      - "{{.GOBIN}} test -race {{.GO_PACKAGES}}"

  build:
    desc: Build the static binary
    dir: "{{.ROOT_DIR}}"
    env:
      CGO_ENABLED: "0"
      GOARCH: amd64
      GOOS: linux
    deps: [setup, check]
    cmds:
      - >
        {{.GOBIN}} build
        -tags netgo
        -ldflags="{{.LDFLAGS}} {{.VERSION_LDFLAGS}}"
        -trimpath
        -gcflags="{{.GCFLAGS}}"
        -o {{.APP_BIN | quote}}
        ./cmd/{{.APP}}
```

Rules:

- `test` depends on `check`, `build` depends on `setup` and `check`; repeated checks
  are not duplicated.

- Tasks are grouped with colons: `db:migrate`, `db:reset`, `release:snapshot`.

- A task that creates files does not overwrite existing ones:

  ```yaml
  certs:
    desc: Generate local TLS certificates
    preconditions:
      - sh: command -v openssl
        msg: Install OpenSSL to generate certificates
      - sh: test ! -e certs
        msg: Certificates already exist; refusing to overwrite them
    cmds:
      - mkdir certs
      - chmod 700 certs
      - openssl req -x509 -newkey rsa:2048 -sha256 -noenc -days 365 \
          -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost" \
          -keyout certs/localhost.key -out certs/localhost.crt
  ```

- `GO_PACKAGES` defaults to `./...`. List directories explicitly only when generated
  or vendored code must be excluded.

- User-facing commands go through `task`; raw `go build`/`go test` are acceptable
  for debugging.

- README, `--help`, and Taskfile describe the same command set; task names in the
  README are written literally.

### Version and release builds

- Keep version injection in `VERSION_LDFLAGS`, never hardcoded in Go:

  ```yaml
  VERSION_LDFLAGS: "-X main.version={{.VERSION}} -X main.commit={{.COMMIT}}"
  ```

  and add it to the build command:

  ```yaml
  -ldflags="{{.LDFLAGS}} {{.VERSION_LDFLAGS}}"
  ```

- Local `task build` may default `VERSION` to `dev` or
  `git describe --tags --always --dirty`; that is for development only. A release
  build must take the version from the release tag, explicitly:

  ```yaml
  release:
    desc: Build and publish a release
    requires:
      vars: [VERSION]
    deps: [build]
    cmds:
      - tar -czf "{{.RELEASE_LINUX_ARCHIVE}}" -C "{{.BIN}}" "{{.APP}}"
      - gh release create "{{.VERSION}}" "{{.RELEASE_LINUX_ARCHIVE}}" --target "$(git rev-parse HEAD)" --generate-notes
  ```

  Invoke it as `task release VERSION=v1.2.3` (or let CI pass the tag it pushed).
  Dependencies inherit the task/CLI `VERSION`, so `build` embeds the same tag
  without duplicating it. Do not derive a release version from a dirty working
  tree or from `git describe --dirty`.
- `requires: vars: [VERSION]` guards against publishing with an empty version.
- Gotcha: if `VERSION` is not declared as a top-level var, a top-level
  `LDFLAGS`/`VERSION_LDFLAGS` template referencing `{{.VERSION}}` can render empty
  even when `VERSION` is passed on the CLI or via a `task:` call. Either declare
  `VERSION` in top-level `vars` (with a default) or put the conditional directly
  in the build command, for example:

  ```yaml
  -ldflags="{{.LDFLAGS}}{{if .VERSION}} -X main.version={{.VERSION}}{{end}}"
  ```

  Verify with `task --dry release VERSION=v1.2.3` that the printed `go build`
  command contains `-X main.version=v1.2.3`.
- The injected value reaches Fang through `main.version` (see
  `references/cli.md`): `fang.WithVersion(version)` exposes it through Cobra's
  built-in `--version` flag.
