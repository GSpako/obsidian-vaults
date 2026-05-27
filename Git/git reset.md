> Moves HEAD to a specified commit, optionally resetting the index and working tree.

## Syntax

```bash
git reset [<mode>] [<commit>]
```

## Modes

| Mode | HEAD | Index | Working tree |
|------|------|-------|--------------|
| `--soft` | reset | unchanged | unchanged |
| `--mixed` (default) | reset | reset | unchanged |
| `--hard` | reset | reset | reset |

## Examples

```bash
# Undo last commit, keep changes staged
git reset --soft HEAD~1

# Undo last commit, unstage changes (default)
git reset HEAD~1

# Undo last commit, discard all changes
git reset --hard HEAD~1

# Reset to a specific commit
git reset --hard abc1234
```

## Related

- [[git reflog]]
- [[git restore]]
- [[Gloassary]]
