> Integrates changes from one branch into the current branch.

## Syntax

```bash
git merge [options] <branch>
```

## Options

| Flag | Description |
|------|-------------|
| `--no-ff` | Always create a merge commit, even when fast-forward is possible |
| `--squash` | Combine all incoming commits into one before merging |
| `--abort` | Cancel a merge in progress and restore the previous state |

## Examples

```bash
# Merge a feature branch into main
git checkout main
git merge feature/login

# Force a merge commit (no fast-forward)
git merge --no-ff feature/ui

# Cancel a conflicted merge
git merge --abort
```

## Merge strategies

**Fast-forward** — when `main` has not changed since the branch diverged, Git simply moves the pointer forward. No merge commit is created.

**Recursive / Ort** — when both branches have diverged from a common ancestor, Git applies all changes from both sides. If the same file was modified in both branches, a conflict is raised.

```
Before:
A---B---C  main
     \
      D---E  feature

After merge:
A---B---C-------M  main
     \         /
      D---E---
```

## Related

- [[git rebase]]
- [[git branch]]
- [[git fetch]]
