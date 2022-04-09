Using [dragon](https://github.com/mwh/dragon), you can drag and drop files in ranger.

Here are two methods to achieve this.

**PS**: If you are using ArchLinux you might have to replace `dragon` with `dragon-drop` [because they renamed it](https://aur.archlinux.org/packages/dragon-drop/).

### 1st method

Into your `~/.config/ranger/rc.conf` file:

    map <C-d> shell dragon -a -x %p

> Maps `Ctrl-d` keyboard shortcut to `dragon -a -x %p`. (Refer to `man ranger` to learn the meaning of `%p`.)

### 2nd method

Into your `~/.config/ranger/rifle.conf`:

    has dragon, X, flag f = dragon -a -x "$@"