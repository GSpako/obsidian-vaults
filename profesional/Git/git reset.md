
Use `git reset` to reset current HEAD to the specified state

```bash 
git reset [<mode>] [<commit>]
```

## Modes

| Mode      | HEAD  | Index     | Working tree |
| --------- | ----- | --------- | ------------ |
| `--soft`  | reset | unchanged | unchanged    |
| `--mixed` | reset | reset     | unchanged    |
| `--hard`  | reset | reset     | reset        |
