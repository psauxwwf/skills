---
name: go-conventions
description: >-
  Use when creating, reviewing, or refactoring a Go repository, service, CLI,
  or library. Covers repository layout (cmd/internal/pkg), package and API
  conventions, Cobra+Fang CLI structure, configuration and secrets, Taskfile.yml
  as the single entry point, static builds and Docker, tests and concurrency
  rules, documentation, Conventional Commits, and the new-package checklist.
  Triggers: "go project", "Go repo", "AGENTS.md", "Taskfile", "cobra", "fang",
  "golang conventions", "Go tests", "go vet", "Conventional Commits",
  "internal/pkg layout".
metadata:
  tags: "go, golang, conventions, repository-structure, cmd, internal, pkg, cli, cobra, fang, taskfile, config, secrets, docker, tests, race, concurrency, documentation, conventional-commits, checklist"
  category: "go-development"
license: MIT
---

# Go Repository Conventions

Universal conventions for Go services, CLI tools, and libraries. They are defaults,
not dogma: if a project deliberately deviates, record the reason in its `README.md`
or `AGENTS.md`. If the repository has its own `AGENTS.md`, it takes precedence over
this skill.

## Reference map

Read the relevant reference before changing that area:

| Area | Reference |
| --- | --- |
| General principles, repository layout, naming | [references/structure.md](references/structure.md) |
| CLI with Cobra + Fang | [references/cli.md](references/cli.md) |
| Packages, public API, configuration and secrets | [references/packages-config.md](references/packages-config.md) |
| `Taskfile.yml` rules and template | [references/taskfile.md](references/taskfile.md) |
| Static builds, ldflags, Docker, `.dockerignore` | [references/build-docker.md](references/build-docker.md) |
| Tests, concurrency, resources | [references/testing-concurrency.md](references/testing-concurrency.md) |
| Documentation and new-package checklist | [references/docs-checklist.md](references/docs-checklist.md) |

## Core rules

- **Thin `main`**: `cmd/<app>/main.go` only parses arguments, wires dependencies,
  and runs the app. Business logic lives in packages and does not know it is called
  from a CLI.
- **Dependency direction**: `cmd` → `internal` → `pkg`. `pkg/*` must never import
  `internal/*` or `cmd/*`; `internal/*` must never import `cmd/*`.
- **Layout**:
  - `cmd/<app>/` — `main.go` (+ tests), `package main`.
  - `internal/<app>/` — domain package, one package per reason to exist.
  - `pkg/<library>/` — reusable packages with documented public API.
  - `bin/` — build output only, ignored by git.
- **Naming**: directory = package name; do not repeat the package name in exported
  identifiers (`broker.New()`, not `broker.BrokerClient`); avoid `util`, `common`,
  `helpers`; files named by responsibility (`server.go`, `errors.go`), not by type.
- **Packages/API**: every package starts with a package comment; exported types and
  functions are documented with defaults and limits; dependencies come through
  constructors, not globals or `init()`; interfaces are declared next to the
  consumer with only the needed methods; `context.Context` is the first argument of
  I/O functions and is not stored in structs.
- **Errors and logging**: wrap with `fmt.Errorf("operation: %w", err)`, inspect with
  `errors.Is`/`errors.As`, either return or log an error — never both; inject
  `*slog.Logger`, never use a global logger, never log secrets.
- **CLI**: use `github.com/spf13/cobra` and the **new** `charm.land/fang/v2`
  module (v2.x). Do not use legacy `github.com/charmbracelet/fang` (v0/v1) in new
  code; migrate existing projects. Build the tree in `rootCmd() *cobra.Command` for
  testability, enable `SilenceUsage` and `SilenceErrors`, handle signals once in
  `main` with `signal.NotifyContext`, put real work in `run(ctx, cfg, output) error`,
  and do not add custom `completion`/`man` commands (Fang creates them).
- **Config**: flags control process behavior; environment holds infrastructure and
  secrets; env vars use `<APP>_*` prefix; only `.env.example` is committed (`.env`
  is gitignored); validate config at startup and exit with a clear error.
- **Taskfile**: `Taskfile.yml` is the single entry point for build, checks, and
  tests. `task check` runs `go vet`, `go fmt`, `go fix`; `task test` depends on
  `check` and runs tests plus `-race`; `task build` depends on `setup` and `check`.
  Every task has `desc`, repeated paths/params live in `vars`, destructive tasks use
  `preconditions`, namespaces use `:` grouping.
- **Build**: static, stripped, no build ID by default (`CGO_ENABLED=0`, `-tags netgo`,
  `-trimpath`, `-ldflags "-extldflags '-static' -w -s -buildid="`,
  `-gcflags "all=-dwarf=false -l"`), version/commit via `main.version`/`main.commit`
  injected by the Taskfile (`VERSION_LDFLAGS`); expose `--version` with
  `fang.WithVersion`/`WithCommit` (not `WithoutVersion`), and have `task release`
  inject the release tag explicitly. Go version in `go.mod`, `Dockerfile`, and CI must match. Docker build calls the same
  Task tasks as local builds; containers run as non-root; `.dockerignore` excludes
  `bin/`, `.git/`, data, certs, `.env`, image archives.
- **Tests**: mandatory for parsing, protocols, edge cases, and CLI contract
  (help, unknown flag, extra argument, context cancellation); tests live next to code
  (`server.go` → `server_test.go`); use table-driven tests and `net.Pipe`/`httptest`/
  `bytes.Buffer` instead of real network or `time.Sleep`; tests must not require
  Docker, external DB, or internet; `task test` includes `-race`.
- **Concurrency**: every goroutine has an owner and stop path; close everything
  (`defer rows.Close()`, `defer resp.Body.Close()`, `defer cancel()`); HTTP clients
  have timeouts; servers have `ReadHeaderTimeout` and body/header limits; use
  `golang.org/x/sync/errgroup` for goroutine groups; bound buffers/queues and
  document overflow behavior; graceful shutdown on `SIGINT`/`SIGTERM`.
- **Dependencies**: standard library first; every new dependency must save more time
  than its maintenance cost.
- **Documentation**: README explains what it is, how to build/run/check, where data
  and secrets live; README lists only tasks that exist in `Taskfile.yml` with literal
  task names; `TODO` is a flat list of unfinished work with reason and expected
  result, no dates; public libraries include compiling `Example*` tests; update
  README, `--help`, and `AGENTS.md` in the same commit as behavior/contract changes.
- **Quality gate**: code passes `gofmt`/`goimports`, `go vet`, and `go test ./...`
  without warnings.
- **Commits**: Conventional Commits, imperative mood, short
  (`feat:`, `fix:`, `docs:`, `chore:`).

## Workflow for a new package or command

1. Decide the layer: `pkg` (reusable) or `internal` (private).
2. Add a package comment and doc comments for public API.
3. Pass dependencies via constructors, not globals.
4. Write tests next to the code; for CLI cover help, errors, and context cancellation.
5. Update `GO_PACKAGES` in `Taskfile.yml` if the directory set changed.
6. Run `task test` (including race) and `task build`.
7. Update `README.md`/`TODO.md`/`AGENTS.md` if the contract changed.
8. Commit using Conventional Commits.
