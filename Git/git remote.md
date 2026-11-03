> Manages connections to remote repositories.

## Syntax

```bash
git remote [subcommand] [options]
```

## Subcommands

| Subcommand           | Description                      |
| -------------------- | -------------------------------- |
| `add <name> <url>`   | Register a new remote            |
| `-v`                 | List all remotes with their URLs |
| `remove <name>`      | Remove a remote                  |
| `rename <old> <new>` | Rename a remote                  |

## Examples

```bash
git remote add origin https://github.com/user/repo.git
git remote -v

git remote remove origin
git remote rename origin upstream
```

## Notes

The conventional name for the primary remote is `origin`. When working with a fork, a second remote pointing to the source repo is often named `upstream`.

## Related

- [[git fetch]]
