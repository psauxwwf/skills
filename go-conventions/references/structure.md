# General Principles and Repository Structure

## General principles

- The repository is a buildable application or library, not a set of drafts. The
  root contains only project metadata, build configuration, and code directories.
- Build, check, and test commands from the README exist as tasks in `Taskfile.yml`.
  Running the app and `docker compose` are used directly. A repeated command becomes
  a task.
- `main` is thin: it assembles dependencies and runs the application. Business logic
  lives in packages and does not know it was called from a CLI.
- Public API is minimal. Everything not needed outside the module lives in
  `internal/`.
- Defaults are safe for local runs. Changeable behavior is controlled by flags;
  infrastructure and secrets come from the environment.
- Errors are wrapped with context, handled once, and logged at the top level.
- Tests are mandatory for parsing, protocols, edge cases, and the CLI contract. Code
  without tests is acceptable only as temporary code.
- Documentation changes in the same commit as the behavior it describes. Drift
  between README, `--help`, and Taskfile is a defect, not a minor issue.
- Standard library first, then dependencies. Every new dependency must save more
  time than its maintenance cost.
- Code must pass `gofmt`/`goimports`, `go vet`, and `go test ./...` without warnings.

Commit format — Conventional Commits, imperative mood, short:

```text
feat: add retry with backoff for upstream requests
fix: do not leak goroutines on shutdown
docs: document environment variables
chore: bump dependencies
```

## Base layout

```text
.
├── AGENTS.md
├── README.md
├── TODO.md                 # optional
├── Taskfile.yml
├── Dockerfile              # if the project ships as a container
├── .dockerignore
├── .gitignore
├── .env.example
├── go.mod
├── go.sum
├── cmd/
│   └── <app>/
│       ├── main.go
│       └── main_test.go
├── internal/               # private application code
│   ├── config/
│   ├── server/
│   └── storage/
├── pkg/                    # reusable packages with public API
│   └── <library>/
├── migrations/             # SQL migrations, if there is a database
├── deploy/                 # compose, service configs, init scripts
├── certs/                  # local certificates (gitignored)
└── bin/                    # build output (gitignored)
```

Placement rules:

| Directory    | Put here                                                        | Do not put here                                  |
|--------------|-----------------------------------------------------------------|--------------------------------------------------|
| `cmd/<app>`  | `main.go`, argument parsing, wiring, `RunE`                     | business logic, direct DB/network access         |
| `internal`   | application logic and infrastructure private to the module      | code another module should import                |
| `pkg`        | standalone packages with documented public API                  | imports of `internal/*`, global state            |
| `migrations` | versioned SQL migrations                                        | Go code                                          |
| `deploy`     | compose files, service configs, init scripts                    | secrets and data                                 |
| `bin`        | build output only                                               | anything committed                               |

Dependency direction is strictly inward:

```text
cmd/<app> ──► internal/server ──► internal/config
    │              │
    │              └───────────► pkg/<library>
    └──────────────► internal/storage
```

`pkg/*` never imports `internal/*` or `cmd/*`. `internal/*` never imports `cmd/*`.
A reverse dependency means the contract should be extracted into a separate package
or an interface next to the consumer.

When the layout can be simplified:

- **library without a binary** — no `cmd/`; everything public lives in the root or
  `pkg/`;
- **one-off utility** — `main.go` in the root is enough, but tests and Taskfile are
  still required;
- **monorepo** — `cmd/`, `internal/`, `pkg/` repeat per module, and shared code moves
  to a separate module.

The module name matches the app or repository name:

```go
// go.mod
module example.com/<app>

go 1.24
```

The Go version in `go.mod`, `Dockerfile`, and CI must match. Do not specify a future
version: it must be available in the build environment.

## Package and path naming

For an app named `broker`:

```text
broker/
├── go.mod                      # module example.com/broker
├── cmd/
│   └── broker/
│       ├── main.go             # package main — only wiring and startup
│       └── main_test.go
├── internal/
│   └── broker/
│       ├── broker.go           # package broker: package comment, New, Service
│       ├── server.go           # named by responsibility, not by type
│       ├── errors.go
│       └── broker_test.go
└── pkg/
    └── <library>/
```

Rules:

- **`cmd/<app>/main.go`** — directory and binary have the app name: `cmd/broker`,
  `./bin/broker`, `Use: "broker"`.
- **`internal/<app>/`** — main domain package. `broker.go` contains the package
  comment and the core type/constructor; other files are named by responsibility
  (`server.go`, `client.go`, `config.go`, `errors.go`), not `helpers.go`,
  `utils.go`, `types.go`.
- **Directory = package name**: `internal/broker/` → `package broker`. Exception:
  `cmd/broker/` → `package main`.
- **Do not duplicate the package name in exported identifiers**: `broker.New()`,
  `broker.Client`, `broker.Server`, not `broker.BrokerClient`. `broker.Broker` is
  allowed, but `broker.Service` or `broker.Core` is better — `broker.New()` already
  says what is created.
- **Do not create `internal/broker/broker`**: if the domain package grows, split it
  by subpackages — `internal/broker/protocol`, `internal/broker/storage` — not by
  types (`models`, `entities`).
- **One package, one reason to exist.** If a package knows about protocol, DB, and
  CLI, split it.
- **Reusable goes in `pkg/broker`, private in `internal/broker`.** Never copy the
  same code into both.

Imports look like this:

```go
import (
	"example.com/broker/internal/broker"
	"example.com/broker/pkg/<library>"
)

func main() {
	svc := broker.New(logger)
	_ = svc
}
```

Repeating `broker` in `example.com/broker/internal/broker` is normal for a
single-binary app. If the repetition gets in the way, the main package can be named
`internal/app` or `internal/core`, but never `internal/broker/broker`.
