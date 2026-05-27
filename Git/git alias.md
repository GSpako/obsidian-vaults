> Creates shortcuts for complex or frequently-used Git commands.

## Syntax

```bash
git config --global alias.<name> "<command>"
```

## Examples

```bash
# Visual graph log
git config --global alias.lg "log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold green)(%ar)%C(reset) %C(white)%s%C(reset) %C(dim white)- %an%C(reset)%C(bold yellow)%d%C(reset)' --all"

# Short status
git config --global alias.s "status --short"

# Short status with branch info
git config --global alias.sb "status -b"
```

Once configured, use aliases as regular git subcommands:

```bash
git lg
git s
git sb
```

## Related

- [[git Config]]
- [[git log]]
- [[git status]]
