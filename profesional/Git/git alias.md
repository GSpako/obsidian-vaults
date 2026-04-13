git alias es para creación de abreviaciones para comandos más complejos, los siguientes sirven de ejemplo tanto como de abreviaciones útiles
# Log

[](https://gist.github.com/Klerith/0acf18bbece7923bcac55edb71b03c2b#log)
git lg:
```shell
git config --global alias.lg "log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold green)(%ar)%C(reset) %C(white)%s%C(reset) %C(dim white)- %an%C(reset)%C(bold yellow)%d%C(reset)' --all"

```
# Status

[](https://gist.github.com/Klerith/0acf18bbece7923bcac55edb71b03c2b#status)
git s:

```shell
git config --global alias.s "status --short"
```

# Alternativa útil de status

[](https://gist.github.com/Klerith/0acf18bbece7923bcac55edb71b03c2b#alternativa-%C3%BAtil-de-status)

```shell
git config --global alias.s "status -b"
```