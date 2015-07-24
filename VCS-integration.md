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