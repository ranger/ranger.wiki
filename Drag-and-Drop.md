Using [dragon](https://github.com/mwh/dragon), you can drag and drop files in ranger.

Here are two methods to achieve this.

**PS**: If you are using ArchLinux you might have to replace `dragon` with `dragon-drop` [because they renamed it](https://aur.archlinux.org/packages/dragon-drop/).

### 1st method

Into your `~/.config/ranger/rc.conf` file:

    map <C-d> shell dragon -a -x %p

> Maps `Ctrl-d` keyboard shortcut to `dragon -a -x %p`. (Refer to `man ranger` to learn the meaning of `%p`.)

#### or use wrapper script for background running:

`~/.local/bin/dragon-wrapper.sh` file
```bash
#!/bin/sh

dragon -a -x "$@" 2>/dev/null &
```

and into `~/.config/ranger/rc.conf` file:

    map <C-d> shell dragon-wrapper.sh %p

### 2nd method

Into your `~/.config/ranger/rifle.conf`:

    has dragon, X, flag f = dragon -a -x "$@"

### 3rd possibility

To run dragon-drop in the background of ranger process, without interrupting ranger navigation for more than a fraction of second, you have to use the multi-threading python feature. Just create a custom command in commands.py : 

```python
from threading import Thread

class dragon(Command):

    def execute(self):
        th = Thread(target=self.dragondaemon, daemon=True)
        th.start()
        th.join()

    def dragondaemon(self):
        arguments = 'kitty --class dragon-term -e dragon-daemon {}'.format(" ".join(self.args[1:]))
        self.fm.execute_command(arguments)
```

Then create the dragon-daemon script in /usr/bin/dragon-daemon : 
```bash
#!/bin/bash

_dragon_daemon(){
   setsid dragon-drop -a -x "$@" 2>/dev/null
}

_dragon_daemon "$@" &
sleep 0.1
kill $PPID
```

And map the command in rc.conf, with the %p argument (map KEY dragon %p)

Obviously, replace "kitty" with your terminal. Its class name, here dragon-term, is optional (it serves me to declare a bspwm rule) and can be whatever name you want, as well - of course - the name of the script here "dragon-daemon", or the name of the command here "dragon" and even the name of the thread, here "th". 
If you have bspwm, or something similar, you probably can create a rule to spawn the kitty transitory window hidden, so the command will only spawn, nicely and tidy, the dragon window, without any visual artifact neither in ranger and on your desktop. I put these rules personally in bspwmrc:
```
bspc rule -a dragon-term hidden=on focus=off
bspc rule -a dragon-drop focus=off
```
---
## Alternative to dragon

[ripdrag](https://github.com/nik012003/ripdrag)

```
map <C-d> shell ripdrag %p 
```

or for not interrupting current session, 
```
map <C-d> shell ripdrag %p -x 2>/dev/null & 
```
where `-x` is for exit after successful drag, and redirecting all error with `2>/dev/null` if any.

## Macos Alternative to dragon
[dragterm](https://github.com/Wevah/dragterm)
```
map <C-d> shell drag %p
```