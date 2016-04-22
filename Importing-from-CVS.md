Notes on converting from CVS repository to separate Git repositories.

### Exclude large files

Useful command to find the largest files in all subdirectories:

```shell
find . -type f -printf '%s %P\n' | sort -nr
```

### Example command

```shell
git cvsimport -v -d USER@CVSSERVER:/cvs/snovae/IFU -k -C ccd -S ".*\.fits" Ccd
```

This converts the CVS submodule (top-level directory) `Ccd`, creating a new git repository in a new directory `ccd`. It skips all files ending in `.fits`, which we had determined was all we needed to skip in the above step.
