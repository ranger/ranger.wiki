It is fairly easy to implement a custom linemode (see [this section][1] of the ranger guide for an explanation what is a linemode).

[1]: https://github.com/hut/ranger/wiki/Official-user-guide#metadata

Let's try to implement a linemode displaying a filename with a comment (added via `:meta`) on the left side and the file owner on the right. So it would look like this:

    my_video.mp4 (sweet cats)                             john

Each linemode is a class implementing the `LinemodeBase` interface, so we start with:

```Python
class MyLinemode(LinemodeBase):
```

A linemode must have a name:

```Python
    name = "awesome_linemode"
```

...then we specify that we will be using the metadata (see: `:meta`) and `ranger` should load it:

```Python
    uses_metadata = True
```

We may use `required_metadata` list to specify which metadata tags are necessary for our linemode to make sense (it will fall back to the default linemode if any of them is not set):

```Python
    required_metadata = ["comment"]
```

Now we will define two methods, one for each side of the line. Each takes two arguments: a file object (`FSObject`) and an object with the metadata.

```Python
    def filetitle(self, file, metadata):
        return file.relative_path + " (" + metadata.comment + ")"
    def infostring(self, file, metadata):
        return file.user
```

It's almost over. What's left is registering the brand new linemode:

```Python
register_linemode(MyLinemode)
```

To summarize:

```Python
@register_linemode     # It may be used as a decorator too!
class MyLinemode(LinemodeBase):
    name = "awesome_linemode"

    uses_metadata = True
    required_metadata = ["comment"]

    def filetitle(self, file, metadata):
        return file.relative_path + " (" + metadata.comment + ")"

    def infostring(self, file, metadata):
        return file.user
```

And here is how the above linemode would look as a plugin in ranger's config directory:
```Python
import ranger.api
import ranger.core.linemode

class MyLinemode(ranger.core.linemode.LinemodeBase):
    name = "awesome_linemode"

    uses_metadata = True
    required_metadata = ["comment"]

    def filetitle(self, file, metadata):
        return file.relative_path + " (" + metadata.comment + ")"

    def infostring(self, file, metadata):
        return file.user

old_hook_ready = ranger.api.hook_ready

def hook_ready(fm):
    ranger.core.linemode.MyLinemode = MyLinemode
    ranger.api.register_linemode(MyLinemode)
    return old_hook_ready(fm)

ranger.api.hook_ready = hook_ready
```


To actually see it in action, you need to tag some files with the "comment" tag using `:meta` and set an appropriate linemode:

    :meta comment sweet cats
    :linemode awesome_linemode

You may also set the default linemode in your `rc.conf` with `:default_linemode`.
