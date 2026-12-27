# Using wtp with Claude Code

Use wtp to create branches in separate Git worktrees, run project setup, and verify changes before merging. Claude Code also has its own worktree support; keep these workflows independent.

## Configure wtp worktrees

For a repo-local layout separate from Claude Code's native worktrees, add and commit the following ignore rule before creating any worktree:

```gitignore
.wtp-worktrees/
.env.local
```

In `.wtp.yml`:

```yaml
version: "1.0"
defaults:
  base_dir: ".wtp-worktrees"
hooks:
  post_create:
    - type: copy
      from: ".env.example"
      to: ".env.local"
```

This example assumes a project has a suitable non-secret `.env.example` and ignores generated `.env.local`; adapt it to your project's setup. Do not blindly copy credentials or add secrets to Git. wtp resolves the source relative to the main worktree and destination relative to the new worktree. If no setup file is needed, omit the hook. Worktree creation can succeed even if a post-create hook reports a warning. Check that the expected setup files exist before starting work.

## Create and use a worktree

For scripts or a shell without wtp navigation hooks, use the path-only flag:

```sh
worktree="$(wtp add --quiet -b feature/example)" || exit 1
(
  cd "$worktree" || exit 1
  # Run project-specific setup and tests here.
)
```

In an interactive terminal with the shell integration enabled, use the documented `wtp cd feature/example` and `wtp cd @` commands instead. To avoid reliance on shell hooks when running a command from the main checkout:

```sh
wtp exec feature/example -- go test ./...
```

The test command is only a Go project example. Replace it with the appropriate project test. You can start Claude Code from the created worktree after setup. wtp does not change Claude Code's native worktree creation behavior.

## Coexist with native Claude Code worktrees

Claude Code uses `.claude/worktrees/` by default and supports `.worktreeinclude` for ignored files. See https://code.claude.com/docs/en/worktrees. Keep wtp's base directory distinct and do not assume that creating a native worktree invokes wtp hooks. Use each tool's own creation and cleanup workflow; check the actual worktree path/status before removal.

## Verify multiple branches

From the main checkout, run the project's verification command separately for each worktree:

```sh
wtp exec feature/example -- go test ./...
wtp exec feature/another -- go test ./...
```

Once work is committed and merged, review Git status and remove the intended wtp worktree with `wtp remove feature/example`. Branch removal is a separate operation; `--with-branch` is for a merged branch. Review and preserve any uncommitted work before removing a worktree.

