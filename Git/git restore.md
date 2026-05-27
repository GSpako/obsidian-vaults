> File modification command. It can restore files to their state in the last commit, or remove them from the current index (stage area).

## Syntax

```bash
git restore [options] <path>
```

## Options

| Flag | Description |
|------|-------------|
| `--staged` | Unstage the file (remove from index, keep changes) |
| `--worktree` | Restore the working tree file (default) |
| `--source=<commit>` | Restore file content from a specific commit |

## Examples

```bash
# Discard changes to a file
git restore file.txt

# Unstage a file without losing changes
git restore --staged file.txt

# Unstage and discard changes
git restore --staged --worktree file.txt
```

## Notes

Introduced in Git 2.23 alongside [[git switch]] as a focused replacement for the file-restoration part of `git checkout`.

## Related

- [[git checkout]]
- [[git reset]]
