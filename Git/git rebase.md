> Reapplies commits from the current branch on top of another base, producing a linear history.

## Syntax

```bash
git rebase [options] <base>
git rebase -i <commit>
```

## Options

| Flag | Description |
|------|-------------|
| `--continue` | Continue after resolving a conflict |
| `--abort` | Cancel the rebase and restore the original state |
| `--skip` | Skip the current conflicting commit |
| `-i <commit>` | Interactive mode — edit, squash, or reorder commits |

## Examples

```bash
# Update feature branch with latest main
git checkout feature
git fetch origin
git rebase origin/main

# Interactive rebase: edit the last 3 commits
git rebase -i HEAD~3

# After resolving a conflict
git add file.txt
git rebase --continue

# Push after rebase (history was rewritten)
git push --force-with-lease
```

## Interactive rebase actions

When running `git rebase -i`, each commit is assigned an action:

| Action | Description |
|--------|-------------|
| `pick` | Keep the commit as-is |
| `reword` | Keep but edit the commit message |
| `squash` | Merge into the previous commit |
| `fixup` | Merge into the previous commit, discard message |
| `drop` | Remove the commit entirely |

## Merge vs rebase

```
# After merge
A---B---C---F---G  main
     \             \
      D---E---------M  feature

# After rebase
A---B---C---F---G---D'---E'  feature
```

Rebase rewrites commits (`D'`, `E'` are new commits). Merge preserves the original history with a merge commit `M`.

## Notes

- Never rebase commits that have already been pushed and shared. Rewriting history changes commit hashes, breaking synchronization for other contributors.
- After a rebase, use `git push --force-with-lease` instead of `--force` — it refuses to overwrite if someone else has pushed since.

## Related

- [[git merge]]
- [[git fetch]]
- [[git branch]]
