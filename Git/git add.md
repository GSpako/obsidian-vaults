> Stages files so they are included in the next commit.

## Syntax

```bash
git add <path>
```

## Options

| Flag | Description |
|------|-------------|
| `-A` | Stage all changes: new, modified, and deleted files |

## Examples

```bash
# Stage a single file
git add file.txt

# Stage an entire directory
git add src/

# Stage all Python files
git add *.py

# Stage everything in the current directory
git add .
```

## Related

- [[git commit]]
- [[git restore]]
- [[git status]]
