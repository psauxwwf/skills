# Build and Docker

- The binary is static, stripped of debug symbols, and without a build ID by
  default: `CGO_ENABLED=0`, `-tags netgo`, `-trimpath`,
  `-ldflags "-extldflags '-static' -w -s -buildid="`,
  `-gcflags "all=-dwarf=false -l"`. Version and commit are added via
  `-X main.version`/`-X main.commit` (`VERSION_LDFLAGS`) when needed.

- Builds are reproducible: Go and Task versions are pinned, dependencies live in
  `go.sum`.

- Docker builds call the same Task tasks as local builds:

  ```dockerfile
  FROM golang:1.24-alpine AS build
  RUN apk add --no-cache binutils \
      && go install github.com/go-task/task/v3/cmd/task@v3
  WORKDIR /src
  COPY go.mod go.sum ./
  RUN go mod download
  COPY Taskfile.yml ./
  COPY cmd/ ./cmd/
  COPY internal/ ./internal/
  COPY pkg/ ./pkg/
  RUN task build

  FROM alpine:3.22
  COPY --from=build /src/bin/<app> /usr/local/bin/<app>
  USER 65532:65532
  ENTRYPOINT ["<app>"]
  CMD ["serve"]
  ```

- The container runs as non-root; data is mounted into a directory accessible to
  that UID.

- `.dockerignore` includes `bin/`, `.git/`, `data/`, `certs/`, `.env`, and image
  archives.

- Compose describes the whole stack but publishes only needed ports and only on
  `127.0.0.1`. Pick one place for compose (`deploy/` or root) and stick to it.

- Data, certificates, secrets, and archives are not committed:

  ```gitignore
  /bin/
  /certs/
  /data/
  /.env
  *.tar.gz
  ```
