# CLI: Cobra + Fang

If the project has a CLI, use `github.com/spf13/cobra` and the **new**
`charm.land/fang/v2` module (v2.x) by default. Fang wraps Cobra and provides styled
help, clean error output, `man` pages, and completions. For a simple utility without
subcommands, `flag` from the standard library is enough — do not pull in Cobra just
for one flag.

> **Important:** use the new module path `charm.land/fang/v2`.
> Legacy `github.com/charmbracelet/fang` (v0.x/v1.x) must not be used in new code;
> migrate existing projects to `charm.land/fang/v2` (import and `go.mod`).
> Import: `"charm.land/fang/v2"` in Go code.

Rules:

- build the command tree in `rootCmd() *cobra.Command` so it can be tested without
  spawning a process;
- flags common to all commands go on the root `PersistentFlags`;
- the root command without a subcommand performs the main action, while subcommands
  are explicit aliases or additional scenarios;
- enable `SilenceUsage` and `SilenceErrors`: Fang prints the error, usage does not
  pollute stderr;
- handle signals once in `main` via `signal.NotifyContext`;
- put real work in a `run(ctx, cfg, output) error` function, not in `RunE`;
- do not add custom `completion` and `man` commands: Fang creates them.

Example `cmd/<app>/main.go`:

```go
package main

import (
	"context"
	"fmt"
	"io"
	"log/slog"
	"os"
	"os/signal"
	"syscall"

	"charm.land/fang/v2"
	"github.com/spf13/cobra"

	"example.com/<app>/internal/server"
)

var (
	version = "dev"
	commit  = "none"
)

func main() {
	ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
	defer stop()

	cmd := rootCmd()
	if err := fang.Execute(ctx, cmd,
		fang.WithVersion(version),
		fang.WithCommit(commit),
	); err != nil {
		os.Exit(1)
	}
}

func rootCmd() *cobra.Command {
	var address string

	run := func(cmd *cobra.Command, _ []string) error {
		return runServer(cmd.Context(), address, cmd.ErrOrStderr())
	}

	root := &cobra.Command{
		Use:               "<app>",
		Short:             "Short description",
		Args:              cobra.NoArgs,
		RunE:              run,
		SilenceUsage:      true,
		SilenceErrors:     true,
		CompletionOptions: cobra.CompletionOptions{DisableDefaultCmd: true},
	}
	root.PersistentFlags().StringVar(&address, "address", "127.0.0.1:8080", "listen address")
	root.AddCommand(&cobra.Command{
		Use:   "serve",
		Short: "Run the server",
		Args:  cobra.NoArgs,
		RunE:  run,
	})
	return root
}

func runServer(ctx context.Context, address string, output io.Writer) error {
	logger := slog.New(slog.NewTextHandler(output, nil))
	if err := server.Run(ctx, address, logger); err != nil {
		return fmt.Errorf("serve: %w", err)
	}
	return nil
}
```

## Version and commit via Cobra, Fang and `-ldflags`

- Declare `version` (and optionally `commit`) as package-level string variables
  in `cmd/<app>/main.go` with safe defaults such as `"dev"` and `"none"`.
  `-X` only works on string variables, and the linker symbol is `main.version`
  / `main.commit` because the code is in `package main`.
- Pass them to Fang in `main`, not in `rootCmd()`:

  ```go
  var (
  	version = "dev"
  	commit  = "none"
  )

  err := fang.Execute(ctx, cmd,
  	fang.WithVersion(version),
  	fang.WithCommit(commit),
  )
  ```

- Fang integrates with Cobra by assigning `root.Version` before executing.
  When it is non-empty, Cobra registers `-v`/`--version` automatically and prints
  the default template (`<app> version <version>`). There is no need to define the
  flag or command yourself. Do not use `fang.WithoutVersion()` when the app should
  support `--version` — it disables the flag. If `fang.WithVersion` is omitted or
  given an empty string, Fang falls back to `debug.ReadBuildInfo()` and usually
  prints `unknown (built from source)` for local builds.
- `fang.WithCommit(commit)` appends the first 7 characters as
  `<version> (<commit>)`; shorter values are ignored. Keep the default `"none"` or
  inject a full/short SHA of at least 7 characters.
- Because Fang sets `root.Version` only inside `fang.Execute`, a test that calls
  `rootCmd().Execute()` directly will not see `--version` or its flag. Test the
  contract by building the binary with `-ldflags "-X main.version=v1.2.3"` and
  running `binary --version`, or test `rootCmd()` for help/flags separately.
  Never hardcode `root.Version = ...` in `rootCmd()` as a substitute.
- Keep the linker flags in the Taskfile, not in Go code. Local builds may use
  `dev` or `git describe`; release builds must inject the release tag explicitly:

  ```yaml
  # Taskfile.yml (see references/taskfile.md for the full build/release setup)
  VERSION_LDFLAGS: "-X main.version={{.VERSION}} -X main.commit={{.COMMIT}}"
  ```

  Then `task release VERSION=v1.2.3` embeds `v1.2.3` and the resulting binary
  reports it via `--version`. Do not add a separate hand-written `version`
  command unless you need extra fields beyond Fang/Cobra's default output.

CLI tests check the contract, not internals:

```go
func TestHelp(t *testing.T) {
	cmd := rootCmd()
	var out bytes.Buffer
	cmd.SetOut(&out)
	cmd.SetArgs([]string{"serve", "--help"})
	if err := cmd.Execute(); err != nil {
		t.Fatal(err)
	}
	if !strings.Contains(out.String(), "--address") {
		t.Fatalf("missing --address in help: %s", out.String())
	}
}
```

Also check: unknown flag returns an error, extra argument returns an error, and
context cancellation stops the app.
