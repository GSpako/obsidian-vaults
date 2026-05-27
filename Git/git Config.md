> Manages Git configuration at global or repository level.

## Syntax

```bash
git config [--global | --local] <key> [<value>]
```

## Options

| Flag | Description |
|------|-------------|
| `--global` | Apply to all repositories for the current user |
| `--local` | Apply only to the current repository (default) |
| `-e` | Open the config file in the default editor |
| `--list` | List all current configuration values |

## Examples

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# Open global config in editor
git config --global -e

# List all config values
git config --list
```

## Related

- [[git alias]]
