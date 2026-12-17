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

func main() {
	ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
	defer stop()

	cmd := rootCmd()
	if err := fang.Execute(ctx, cmd, fang.WithoutVersion()); err != nil {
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

Version and commit via `-ldflags` and Fang:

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

```yaml
# Taskfile.yml
LDFLAGS: "-extldflags '-static' -w -s -buildid="
GCFLAGS: "all=-dwarf=false -l"
VERSION_LDFLAGS: "-X main.version={{.VERSION}} -X main.commit={{.COMMIT}}"
```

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
