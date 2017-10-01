# Changing the editor or pager

By default, ranger uses `vim` as the editor and `less` as the pager.  You can change those by setting the environment variables `$EDITOR` and `$PAGER`.  This can be done in a number of ways.  The easiest is adding these lines to your shell rc file, e.g. `~/.bashrc`:

```sh
export EDITOR=nano
export PAGER=more
```

In the same way you can change the TERMCMD and SHELL if necessary.