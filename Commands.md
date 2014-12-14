Here's a place for your custom commands!

You can place these commands into your ~/.config/ranger/commands.py file.

### upload files

This command may be used for quickly uploading a file to a server via scp and displaying the URL in ranger afterwards.

```python
import urllib.parse
class up(Command):
    def execute(self):
        fname = self.fm.thisfile.basename
        self.fm.execute_command(["scp", fname, "host:/the/desired/directory"])
        self.fm.notify("http://yourdomain/path/%s" % urllib.parse.quote_plus(fname))
```

### Visit frequently used directories

This command uses [fasd](https://github.com/clvv/fasd) to jump to a frequently visited directory with a given substring of its path.

```python
import subprocess
class fasd(Command):
    """
    :fasd

    Jump to directory using fasd
    """
    def execute(self):
        arg = self.rest(1)
        if arg:
            directory = subprocess.check_output(["fasd", "-d"]+arg.split(), universal_newlines=True).strip()
            self.fm.cd(directory)
```