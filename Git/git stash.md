> Temporarily saves uncommitted changes so the working tree is clean.

## Syntax

```bash
git stash [subcommand] [options]
```

## Subcommands

| Subcommand | Description |
|------------|-------------|
| *(default)* | Save current changes to a new stash |
| `save "<name>"` | Save stash with a descriptive name |
| `list` | List all stashes |
| `list --stat` | List stashes with file-level change counts |
| `show stash@{n}` | Show which files changed in a specific stash |
| `pop` | Apply the latest stash and remove it from the list |
| `apply stash@{n}` | Apply a specific stash without removing it |
| `drop stash@{n}` | Delete a specific stash |
| `clear` | Remove all stashes |

## Examples

```bash
git stash

# Stash with a name
git stash save "wip: login form"

# List all stashes
git stash list

# Apply latest stash and remove it
git stash pop

# Apply a specific stash without removing it
git stash apply stash@{2}

# Delete a specific stash
git stash drop stash@{2}

# Delete all stashes
git stash clear
```

## Notes

Applying a stash can produce merge conflicts — Git is effectively merging a temporary branch back into the current one. Avoid keeping multiple stashes; use descriptive `save` names when you must.

## Related

- [[git reflog]]
- [[git branch]]
