
>pushes files to the specified remote

## Syntax
```bash
git push <remote> <branch>
```

## Options
| Flag                  | Description                                                                              |
| --------------------- | ----------------------------------------------------------------------------------------- |
| `--force`              | discards the content of the branch from the remote and updates it with your local branch |
| `--force-with-lease`   | The same as force but only pushes if remote hasn't been updated by someone else          |

## Examples
```bash
# Push current branch to its tracked remote
git push

# Push to a specific remote and branch
git push origin main

# Push a new local branch and set upstream tracking
git push -u origin feature-branch

# Force push (overwrites remote history)
git push --force

# Force push safely (fails if remote has new commits)
git push --force-with-lease
```

## Related
- [[git add]]
- [[git commit]]
- [[git status]]