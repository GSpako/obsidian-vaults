> Lists every movement of HEAD, including resets and orphaned commits.

## Syntax

```bash
git reflog
```

## Examples

```bash
git reflog

# Use a reflog entry as a reset target
git reset --hard HEAD@{2}
```

## Notes

Unlike `git log`, `reflog` tracks local HEAD movements even after a reset discards commits. Use it to recover work that seems lost.

## Related

- [[git log]]
- [[git reset]]
