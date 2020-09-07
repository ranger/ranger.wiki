To enable the intergration with version control systems like git, mercurial or bazaar, run the following command:

```
:set vcs_aware true
```

Now it should look like this:

![screenshot](http://ranger.nongnu.org/screenshots/vcs.png)

When you have many repositories, this command will be very slow and it makes sense to only enable it in certain directories like this:

```
setlocal path=/home/hut/repos/ranger vcs_aware true
```

Four VCSs are supported: git, hg, bzr, and svn.  You can enable or disable them individually as the shipped rc.conf shows.  When enabled, there are two flag characters seen.  The first flag character reflects the state of the upstream branch corresponding to the currently checked out local branch. The second flag character reflects the status of the local branch.

### Upstream Status

| flag | meaning                                                               |
| ---- | --------------------------------------------------------------------- |
| `=`  | indicates they are in sync                                            |
| `>`  | local branch is ahead                                                 |
| `<`  | local branch is behind                                                |
| `Y`  | branches have diverged                                                |
| `⌂`  | locally checked out branch does not have an "upstream branch" defined |

### Local Status

| flag | meaning                      |
| ---- | ---------------------------- |
| `X`  | conflicted                   |
| `+`  | untracked                    |
| `-`  | deleted                      |
| `*`  | changed or staged            |
| `.`  | ignored files                |
| `√`  | everything is in sync        |
| `?`  | folder is in multiple states |