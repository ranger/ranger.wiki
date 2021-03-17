Using [dragon](https://github.com/mwh/dragon), you can drag and drop files in ranger.

There are two ways to use dragon in ranger.

* Adding `map <C-d> shell dragon -a -x %p --and-exit` to `~/.config/ranger/rc.conf` maps `Ctrl-d` keyboard shortcut to `dragon -a -x %p`. (Refer to `man ranger` to learn the meaning of `%p`.)
* Add `has dragon, X, flag f = dragon -a -x "$@"` to `~/.config/ranger/rifle.conf`

*P.S.* If you are using Archlinux you might have to replace `dragon` with `dragon-drag-and-drop` [because they renamed it](https://aur.archlinux.org/packages/dragon-drag-and-drop/).