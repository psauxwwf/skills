# Documentation and New Package / Command Checklist

## Documentation

- README answers: what is it, how to build, how to run, how to check, where data
  and secrets live.
- README contains only commands that actually exist in the Taskfile.
- TODO is a flat list of unfinished work with reason and expected result, no dates.
- For public libraries — doc comments and examples (`Example*`) that compile and
  are checked by `go test`.
- When CLI, flags, tasks, structure, or contract change, update README, `--help`,
  and `AGENTS.md` in the same change.

## New package or command checklist

1. Decide the layer: `pkg` (reusable) or `internal` (private).
2. Add a package comment and doc comments for public API.
3. Pass dependencies via constructors, not global variables.
4. Write a test next to the code; for CLI — test help, errors, and context
   cancellation.
5. Update `GO_PACKAGES` in `Taskfile.yml` if the directory set changed.
6. Run `task test` (including race tests) and `task build`.
7. Update README/TODO/AGENTS.md if the contract changed.
8. Commit in Conventional Commits format.
