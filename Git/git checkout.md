> Switches branches or restores files.

## Syntax

```bash
git checkout [options] <branch-or-file>
```

## Options

| Flag | Description |
|------|-------------|
| `-b <branch>` | Create and switch to a new branch |
| `-- <file>` | Restore a file to its last committed version |

## Examples

```bash
git checkout main

# Create and switch in one step
git checkout -b feature/login

# Discard changes to a file
git checkout -- file.txt
```

## Notes

In Git 2.23+, this command was split into [[git switch]] (branches) and [[git restore]] (files). Prefer those for clarity.

## Related

- [[git switch]]
- [[git restore]]
- [[git branch]]
