Use `git checkout` to move betwen branches, or restoring files to their last confirmed version.

This command has been split into [[git restore]] and [[git switch]] in newer versions of git

```bash
git checkout <nombre-de-la-rama>
```
## Opciones

- `-b` -> create and swith to a new branch
- `-- <archivo>` ->restoring a file

```bash
git checkout -b <nombre-de-la-rama> -> Create and switch to a branch
git checkout -- <archivo> -> Restore a file to its last committed version
```