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
        self.fm.notify("http://yourdomain/path/%s" % urllib.parse.quote_plus(fname))```