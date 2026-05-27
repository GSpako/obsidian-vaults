> Lists the commit history of the repository.

## Syntax

```bash
git log [options] [<range>]
```

## Options

| Flag | Description |
|------|-------------|
| `--oneline` | Compact one-line output per commit |
| `--graph` | Show ASCII branch/merge graph |
| `--decorate` | Show branch and tag names next to commits |
| `--abbrev-commit` | Show short commit hashes |
| `--all` | Include all branches |

## Examples

```bash
git log

# Compact overview
git log --oneline

# Visual branch graph
git log --graph --oneline --decorate --all
```

## Notes

See [[git alias]] for a pre-configured `lg` alias that produces a well-formatted graph log.

## Related

- [[git reflog]]
- [[git show]]
- [[git alias]]
