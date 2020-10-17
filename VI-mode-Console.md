To enable vi mode on the console you need:

- [#2118](https://github.com/ranger/ranger/pull/2118) until it is merged
- currently supported commands can be found in [rc.conf](https://github.com/laktak/ranger/blob/viconsole/ranger/config/rc.conf#L720) - see `vimap`.

Enable going to vi mode with `ESC` (from insert):
```
copycmap <C-r>       <ESC>
```
You can close the console (abort the command) by pressing `ESC` in command mode.

For some commands you may want to start in vi mode. Use either `-v` (currently only on `rename_append`) or the `viconsole` flag:
```
map a  rename_append -v
map A  eval fm.open_console('rename ' + fm.thisfile.relative_path.replace("%", "%%"), viconsole=True)
```

To indicate which mode you are in set your cursor to either a block or beam:
```
set console_cursor \e[6 q
set viconsole_cursor \e[2 q
set default_cursor \e[2 q
```