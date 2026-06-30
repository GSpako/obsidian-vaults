> Saves the current staged snapshot to the project history.

## Syntax

```bash
git commit [options]
```

## Options

| Flag                     | Description                                                      |
| ------------------------ | ---------------------------------------------------------------- |
| `-m "<message>"`         | Commit message; a second `-m` is treated as the body/description |
| `-a`                     | Automatically stage all tracked modified files before committing |
| `--amend -m "<message>"` | Rewrite the most recent commit message                           |
| --no-edit                | Bypass the need to change the commit msg when using the --ammend |
|                          |                                                                  |

## Examples

```bash
# Commit with a message
git commit -m "Add login feature"

# Commit with a subject and body
git commit -m "Add login feature" -m "Handles OAuth and email/password flows"

# Stage tracked files and commit in one step
git commit -a -m "Fix typo in header"

# Rename the last commit
git commit --amend -m "Fix: correct commit message"
```

## Related

- [[git add]]
- [[git reset]]
- [[git log]]
