> Creates, lists, or deletes tags on commits.

## Syntax

```bash
git tag [options] [<tag-name>] [<commit>]
```

## Options

| Flag             | Description                        |
| ---------------- | ---------------------------------- |
| `-a <name>`      | Create an annotated tag            |
| `-m "<message>"` | Add a description (used with `-a`) |
| `-d <name>`      | Delete a tag                       |

## Examples

```bash
# Lightweight tag on current commit
git tag v1.0.0

# Annotated tag with a message
git tag -a v1.0.0 -m "First stable release"

# Tag a specific commit
git tag -a v0.9.0 abc1234 -m "Beta"

# Delete a tag
git tag -d v0.9.0

# Push all tags to remote
git push --tags
```

## Notes

Tags are not pushed to the remote automatically — always run `git push --tags` explicitly.

## Related

- [[git log]]
- [[git show]]
