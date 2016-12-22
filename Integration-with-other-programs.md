# Bulk

Bulk is a command similar to, and more powerful than `:bulkrename`: https://github.com/alexherbo2/bulk

# fasd

[fasd](https://github.com/clvv/fasd) is an amazing utility that allow to quickly jump to recent files / directories.
You can log files opened in ranger to fasd by creating ~/.config/ranger/plugins/plugin_fasd_log.py containing :

```
import ranger.api

old_hook_init = ranger.api.hook_init

def hook_init(fm):
    def fasd_add():
        fm.execute_console("shell fasd --add " + fm.thisfile.path)
    fm.signal_bind('execute.before', fasd_add)
    return old_hook_init(fm)

ranger.api.hook_init = hook_init
```

See also [Visit frequently used directories](https://github.com/ranger/ranger/wiki/Commands#visit-frequently-used-directories) for using fasd inside ranger.