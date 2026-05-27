> Downloads changes from the remote without applying them to the working tree.

## Syntax

```bash
git fetch [<remote>] [<branch>]
```

## Examples

```bash
# Fetch all branches from the default remote
git fetch origin

# Fetch only a specific branch
git fetch origin main
```

## Notes

Use `git fetch` before a merge or rebase to preview incoming changes without affecting your local branches. A `git pull` is essentially `git fetch` followed by `git merge`.

## Related

- [[git remote]]
- [[git merge]]
- [[git rebase]]
