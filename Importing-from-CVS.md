Notes on converting from CVS repository to separate Git repositories.

## Exclude large files

Useful command to find the largest files in all subdirectories:

```shell
find . -type f -printf '%s %P\n' | sort -nr
```
