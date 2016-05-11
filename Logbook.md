### Converting from CVS repository to separate Git repositories

We want to exclude large data files from the import, so they're not in the git repository history. Useful command to find the largest files in all subdirectories:

```shell
find . -type f -printf '%s %P\n' | sort -nr
```

Here's an example command to actually do the import:

```shell
git cvsimport -v -d USER@CVSSERVER:/cvs/snovae/IFU -k -C ccd -S ".*\.fits" Ccd
```

This converts the CVS submodule (top-level directory) `Ccd`, creating a new git repository in a new directory `ccd`. It skips all files ending in `.fits`, which we had determined was all we needed to skip in the above step.

### Problem with `git cvsimport`

I've realized that `git cvsimport` actually does a pretty bad job importing our CVS repositories. I noticed
this after importing the `IFU/IFU_C_iolibs` CVS module into a git repository. What ended up being on the master branch was not the same as what you get with a simple `cvs checkout`. At least for some files on the master branch, there was a more recent commit on a different branch. With cvs checkout, you seem to get the most recent version of all files.

From looking at [this post](http://gitolite.com/archived/cvs2git.html) it sounds like `git cvsimport` just doesn't work that well for anything more than a simple linear CVS repository. The post recommends the `cvs2git` (aka `cvs2svn`) tool. However, that tool requires access to the root CVS repository, which I've already requested from IN2P3 and was refused. They apparently have no mechanism for this.

At this point, it seems like I should just ditch the history, at least for `IFU_C_iolibs`. The full history doesn't seem to actually be in CVS anyway, because at some point the code was imported (simply copied) from a different project.
