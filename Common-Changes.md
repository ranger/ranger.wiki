# Changing the editor or pager

By default, ranger uses `vim` as the editor and `less` as the pager.  You can change those by setting the environment variables `VISUAL` and `PAGER` (The `EDITOR` variable technically shouldn't be set to a "visual" editor like vi but something like ed, neither of them should be set to a GUI editor).  This can be done in a number of ways.  The easiest is adding these lines to your shell rc file, e.g. `~/.bashrc`:

```sh
export VISUAL=nano
export PAGER=more
```

In the same way you can change the `TERMCMD` (superseded by config in `rifle.conf`) and `SHELL` if necessary.

# Ranger shell prompt indicator

An indicator can be added to your shell's prompt to show when running in a shell spawned by ranger.

Add the following to your shell rc file, eg. `~/.bashrc`:

```sh
if [ -n "$RANGER_LEVEL" ]; then export PS1="[ranger]$PS1"; fi
```