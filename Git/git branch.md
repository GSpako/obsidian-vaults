> Lists, creates, or deletes branches.

## Syntax

```bash
git branch [options] [<branch-name>]
```

## Options

| Flag | Description |
|------|-------------|
| `-d <branch>` | Delete a branch (only if fully merged) |
| `-D <branch>` | Force delete a branch |
| `-a` | List all branches including remote-tracking |
| `-v` | Show last commit on each branch |

## Examples

```bash
# List local branches
git branch

# Create a new branch (does not switch to it)
git branch feature/login

# Delete a merged branch
git branch -d feature/login

# List all branches including remotes
git branch -a
```

## Notes

To switch to a branch after creating it, use [[git switch]] or pass `-c` to `git switch`.

## Related

- [[git switch]]
- [[git checkout]]
- [[git merge]]
