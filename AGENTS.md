# wtp

Use the Go version in `go.mod` and the tasks in [Taskfile.yml](Taskfile.yml).

- For Go changes, run `go tool task fmt`, `go tool task lint`, and `go tool task test`. Formatting runs across the module, so check the diff for unrelated edits.
- Cover logic changes with unit tests. For changes to Git worktree behavior, add or update a scenario in `test/e2e/` and run `go tool task test-e2e` to exercise the freshly built CLI.

See [development commands](docs/agents/dev-commands.md) and [code and tests](docs/agents/code-and-tests.md).
