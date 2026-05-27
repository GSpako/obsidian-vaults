> Switches between branches.

## Syntax

```bash
git switch [options] <branch>
```

## Options

| Flag | Description |
|------|-------------|
| `-c <branch>` | Create the branch and switch to it |

## Examples

```bash
git switch main

# Create and switch in one step
git switch -c feature/login
```

## Notes

Introduced in Git 2.23 as a focused replacement for `git checkout`. Prefer this over `git checkout` for branch switching.

## Related

- [[git branch]]
- [[git checkout]]
