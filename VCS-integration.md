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

Four VCSs are supported: git, hg, bzr, and svn.  You can enable or disable them individually as the shipped rc.conf shows.  When enabled, there are two flag characters seen.  The first flag character reflects the state of the upstream branch corresponding to the currently checked out local branch; an `=` sign indicates they are in sync, a `>` means the local branch is ahead, `<` when the local branch is behind, and a `Y` when they have diverged.  Finally, a `⌂` character is used when the locally checked out branch does not have an "upstream branch" defined.

The second flag character reflects the status of the local branch, showing the presence of conflicted (`X`), untracked (`+`), deleted (`-`), changed or staged (`*`), or ignored (`.`) files.  If all the files are in sync, a `√` is shown.