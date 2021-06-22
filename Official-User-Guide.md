Contents 
========
* [Introduction](#Introduction)
* [User interface](#User-interface-)
* [Basic navigation](#Basic-navigation-)
* [Key bindings and hints](#key-bindings-and-hints-)
* [Configuration](#configuration-)
* [Previews](#Previews-)
* [Tabs, Bookmarks, Travelling](#Tabs-Bookmarks-Travelling-)
* [Selection, Macros, Tags](#Selection-Macros-Tags-)
* [Filtering, Sorting, Directory Flattening](#Filtering-Sorting-Directory-Flattening-)
* [File operations](#File-operations-)
* [Using Shell and Flags](#Using-Shell-and-Flags-)
* [More tips](#More-tips-)

Introduction
============

This guide will teach you how to efficiently use `ranger`. 
You can use [^](#Contents)-link near top level headings, to jump back to Contents.

User interface [^](#Contents)
==============

The main window consists of three panels by default (it's called [Miller
columns](https://en.wikipedia.org/wiki/Miller_columns) by the way):

-   the middle one with the contents of the current directory,
-   the left one shows the parent directory, with the current directory
    highlighted,
-   the right one serves various previews; I will tell you more about it
    later.

If you're familiar with [vim](http://www.vim.org), you should feel right at home with
`ranger's` UI conventions. `ranger` uses the `hjkl` keys for navigation
and borrows many idioms from `vim`. For example: `yy` (copy line in
`vim`) copies a file, `pp` pastes it and `dd` cuts the file. The more
complex functions may be called from the command line invoked with `:`
(a colon).

The current file's attributes may be seen at the bottom and the current
directory path may be seen at the top.
  
`:`(colon) opens ranger's console - where you can manually run commands.

For the `mc` users
------------------

If you're familiar with `mc` ([Midnight Commander](https://www.midnight-commander.org))
the first thing you may notice is the lack of the second panel for the
file navigation. It may seem like a limitation but in most cases people
use only one panel at a time.
`ranger` allows you to create new tabs (like in a web browser) and
switch between them with either `Alt-number` or `Tab`. If you open just
two tabs, `ranger's` tabs effectively behave just like `mc's` panels.
And you can even open more if such need arises.

Basic Navigation [^](#Contents)
================

For basic movement you can use the `arrow keys` or keys inspired by `vim`:  
`j`/`k` move up and down  
`l` enters the selected directory or opens a file  
`h` returns to the parent directory  
  
More useful keys:  
`i` inspect file or exit from inspecting file. Inspecting a file means to show a preview of the current file fullscreen, available for scrolling.
`q` quit. You can use this key to close active tab, quit from inspecting or quit from ranger if this is the last tab. 

Key bindings and hints [^](#Contents)
================================

A lot of commands can be performed using key bindings, making use of the hints to find the correct mapping. 

Command hints show up whenever a mapping has multiple continuations:  
`g`  for navigation and tabs  
`r`  for :open_with command  
`y`  for yank(copy)  
`d`  for cut/delete  
`p`  for paste  
`o`  for sort  
`.`  for filter_stack  
`z`  for changing settings  
`u`  for "undo"  
`M`  for linemode  
`+`, `-`, `=` for setting access rights to files

Command hints consist of keys in the left column and corresponding commands in right column. When you press a key the corresponding command is invoked or further hints are revealed.


Configuration [^](#Contents)
=============================

`ranger` uses 4 main configuration files:

-   `commands.py` contains various functions' implementation, written in
    Python, used to modify `ranger's` behavior,
-   `rc.conf` is used for setting various options and binding the keys
    to functions,
-   `rifle.conf` decides which program to use for opening which file,
-   `scope.sh` is a shell script used to generate the previews for
    various file types.

It's quite common to use `ranger --copy-config=all` to copy the
default config files to `~/.config/ranger` and modify them there. Be
aware that for `rc.conf` and `commands.py`, ranger reads *both* the global *and*
the user's config (in that order). It allows the user to maintain only a small
config which sets only the things not set in the default one.  For `scope.sh`
and `rifle.conf`, ranger reads *either* the users *or* the global config.

The best practice is to only add the options/keybindings you actually want to
change to your rc.conf, rather than to have a complete copy of the default
rc.conf.  This eliminates the need to update your config manually and gives you
the benefits from new options/keybindings of future ranger versions.
If you want to keep the full rc.conf though, you may want to set the
environment variable `RANGER_LOAD_DEFAULT_RC` to `FALSE` to avoid loading
*both* the default and your own rc.conf.  In this case you have to update your
config manually though.


Changing settings on the fly
----------------------------
You can change some ranger settings without editing config files.
These changes are valid for the current ranger session only.
To do this, press `z` button and use command hint. For example,
`zh` toggles showing/hiding hidden files.

Previews [^](#Contents)
========

I've mentioned the previews in the right column of `ranger`. I believe
they deserve a separate section in this guide.

All file previews are supplied by the `scope.sh` config file. It is a
regular shell script and it's behavior is documented in detail inside of
it.

Image previews
--------------

A very special case of the previews are the image previews. Yes,
`ranger` can display images in your terminal. It uses an utility
supplied with the `w3m` web browser (sometimes packaged in a separate
package, like `w3m-img` in Debian). While it's reliable most of the
time, please be aware that it is a hack and may behave very strangely at
times.

Now `ranger` supports reliable image previews in `urxvt`, `iTerm2`, 
`terminology` terminal emulators. To enable it, open your `rc.conf` file 
and set `preview_images_method` to `urxvt`, `iterm2` or `terminology`, depending
on your terminal. For the `urxvt` method to work on Arch Linux it might be 
needed to install the `rxvt-unicode-pixbuf` package instead of the regular 
`rxvt-unicode`.

To toogle image previewing, use `zi`

Custom image previews
---------------------

In the recent versions of `ranger`, the mechanism of the image previews
was extended and generalized. When calling `scope.sh`, `ranger` sets the
`$cached` environmental variable containing a unique path to a file
where the image preview may be generated if needed. `scope.sh` may then
save an image to that path and exit with the exitcode `6` (documented
inside `scope.sh`, may be a subject to some changes) to tell `ranger` to
use it. 
  
Simply saying: if you can convert a file to a jpg, `ranger` is
able to show a graphical preview for it. Videos, PDFs, all sort of
files.

Tabs, Bookmarks, Travelling [^](#Contents)
===========================
Tabs and/or Bookmarks are used for getting quick access to some directories.
You can also go throughout directories, using `:travel` command. It's also fast.
Ranger does also have command hint, responsible for navigating. Press `g` to invoke it.

Tabs
----

you may create tabs for each directory to which you want to
have a quick access. The tabs are numbered. To switch to the N-th tab,
press `Alt-N`, where `N` is the tab number. If such tab does not exist
yet, it will be created. You can also switch between tabs, using `Tab`
and `shift-Tab` keys. To close a tab, press `q` (if you close the
last tab, the entire `ranger` process will close).

Bookmarks
---------

A bookmark is just a character that is used for getting quick access to a directory.
You can bookmark the current folder using `m<key>` and quickly access it from any 
other place using `'<key>`. Use `''` to move back. Ranger saves your bookmarks by default

Travelling
-----------

What if you need fast access to a directory, that is not in your bookmarks? In that case, you 
can use `:travel` command. Just type `:travel ` in your ranger console and then type first letters 
of directory or file. `:travel` finds the directory and automatically go there, waiting for the name 
of next directory from you. So, you can go throughout multiple nested directories by just partly typing 
their names.

Selection, Macros, Tags [^](#Contents)
========================
Selection and Macros are used in ranger to specify file(s), on which command will be performed.
Commands by default works with files in selection, but you can specify other file for command, using macros.
You can also set a tag to a file(s) and then add files in selection, depending on their tag.
Sometimes it may be very useful.

Selection
---------
Ranger commands by default works with selection. The selection is all
marked files if there are any, otherwise the current file  
  
You can mark current file by pressing `space`, `v` inverts the selection and `V` enters a visual mode where you can mark a range
of files using movement or search  
To mark/unmark files matching regular expressions, use `:mark REGEX` and `:unmark REGEX` respectively  
To mark/unmark files, depending on their TAG, use `:mark_tag TAG` and `:unmark_tag TAG` respectively  
To unmark all marked files, use `:unmark` or `uv`  
  
A yellow __Mrk__ symbol at the bottom right indicates that there are marked files in this directory  

Macros
------
If you type command on ranger console, you can use one of the macros bellow to abbreviate things  

`%f`   the highlighted file  
`%d`   the path of the current directory  
`%s`   the selected files in the current directory  
`%t`   all tagged files in the current directory  
`%c`   the full paths of the currently copied/cut files  
`%p`   the full paths of selected files  
  
Suppose, you have some files selected, but wanted to run `:delete` command only on one file.
If you run just `:delete` it will delete all files of your selection, because commands work by default with selections. 

So, you need to highlight the file you need to delete, and type on ranger console following command `:delete %f`

Tags
-----

Tags are single characters which are displayed left of a filename.
By pressing `t` you can set default tag (which is asterisk `*`) to
a file or remove a tag from the file. To remove tags from selection,
use `ut`. You are not limited by only default tag. Pressing a quotation 
mark `"` followed by any other character sets this character as a tag
for the file. Tags are persistent and will be there until you remove 
them manually. It may be used for example for marking the already read 
e-books, or files that need some action.
  
The tags may also be used to automatically enable some options in
certain directories. Refer to the documentation of the `:setintag`
command.

Filtering, Sorting, Directory Flattening [^](#Contents)
========================================

If there are too many files in the current directory, you can use filtering (`f` key) to show only files matching your regular expression.
Run `:filter REGEX` to show only files, matching REGEX and `:filter` to reset filter

There's also the `:filter_stack` functionality, key `.`. You can add filters to a stack, including binary operators. By default all the filters apply one by one and a file has to pass each of them. Using the OR combinator, `.|`, you can combine filters in an OR relation so files pass the filter if they satisfy either one. For example, `.l.ttext<CR>.|`, would only show symlinks or files with a MIME type containing "text". Use `..` at any time to view your current `filter_stack`.
  
You can also sort files, by pressing `o` and choosing your preferred way of sorting from the hints.

Directory flattening
--------------------

If you're browsing a moderetely nested directory tree, you may find
`:flat` useful. It allows to browse a directory tree in a linear
fashion: all the files up to the n-th level are shown together. It's a
bit hard to explain so just call `:flat 1` and observe what happens.
The argument is the maximum number of directories to flatten. Pass -1
for no limit (use with caution!) and 0 to disable `:flat`.


File operations [^](#Contents)
==============================  
Opening, moving, copy-pasting
-------
To open a file and let Ranger choose which program to use to open it with (via
[`rifle`](#Rifle)), just press Enter. To choose yourself, press `r`, and either choose
from the list or type the program you want to use. You can also use the command
`:open_with`.

To add a file handler to Ranger's repertoire, run the command `ranger
--copy-config=rifle`, then edit the resulting file. For example, to add 
Kolourpaint as an image editor, you could add:

 
    mime ^image, has kolourpaint, X, flag f = kolourpaint -- "$@"
 

The order of statements in this file reflects the order programs will be used
and appear on the `r` list in. 



To copy a file, highlight it, press `yy` to mark it for copying
(analogously to copying a line in `vim` with `yy`), then navigate to a
target directory (or switch a tab if you decided to do it the "`mc`
way") and then press "pp" to paste it (again, almost like in `vim`).

(To copy only the directory, filename, or file path with name as text to
your clipboard — requires that [xclip](https://github.com/astrand/xclip),
[xsel](http://www.vergenet.net/~conrad/software/xsel/) or
[pbcopy](https://www.unix.com/man-page/all/1/pbcopy/) (in case of mac os)
is installed — use `yd`, `yn`, and `yp` respectively.
Copying actual files remains internal to ranger.)

Moving a file differs very little from copying it: just use `dd` instead
of `yy` at the beginning.

To copy/move multiple files, just mark them with `Space` then use
`dd`/`yy`. If you want to operate on multiple files stored in different
directories, you may use `ya`/`da` to add them to the list of files to be
copied/moved before pasting them.

(Note that the copy/cut buffers can be used for other operations as
well, by using the `%c` macro in your commands. For example, adding
files to the cut/copy buffer using `ya`/`da` then using the `:shell -w
printf %c | xargs rm` command allows you to delete multiple files in
multiple directories. Remember to clear the buffer once you're done
using `ud`/`uy`.)

If you'd like to copy files from one ranger instance to another, type
`:save_copy_buffer` in one and `:load_copy_buffer` in the other ranger
instance.  This method can also be used to export a list of files.  They are
saved in the file `~/.config/ranger/copy_buffer`.

### Rifle


`rifle` is a powerful smart file opener bundled with `ranger`. It
tries to guess with what program it should open a given file based on
its MIME type, extension, the available programs and a few other
factors. It is configured with the `rifle.conf` file. It is used by
`ranger` internally but may be used as a standalone program too.

Renaming
--------
To rename a file just highlight it and press `cw` like you would change 
a word with vim, in the bottom of the screen the `:rename` command will appear
waiting for the new file name, type it and press enter. You can also use the %s
when renaming, for example, if you would like to only change the file extension,
you can do `:rename %s.txt`. There's also the `I` and `A` keybindings which
open the console with a rename with the cursor at the start, respectively end,
of the file name.

Bulk renaming 
-------------

`ranger` supports bulk file renaming with the `:bulkrename` command.
Mark the files that you want to rename and call `:bulkrename`. It
should open a file containing a list of these files in your text
editor (determined with `rifle`). You may freely change the names in
that file. When you are done, save the file and close the editor.
`ranger` will show you a preview of what will happen in a few moments.

`:bulkrename` works great with `:flat`!

Deleting and creating
---------------------
You can delete files from selection using `:delete` command. To create file 
or directory, use `:touch FILENAME` and `:mkdir DIRNAME` respectively

Using shell and Flags [^](#Contents)
=====================================
Ranger allows you to use shell. Just type your shell command in ranger's console after `:shell` and press `Enter` to run it. You can use flags there to run program/command in some special way(with root rights, in background, etc) 

Flags
------

Flags is used to make an external command run in some custom way. 

use flag `w` if you need to see output of external command, like this `:shell -w free`  
use flag `t` to fork console program (run in a new terminal window), like this `:shell -t nano`  
use flag `f` to fork GUI program, , like this `:shell -f firefox`  
use flag `r` to run program with root rights. You can use more than one flag at the same time, like this `:shell -rw apt update`

To get more info about flags, go here [Ranger Man #FLAGS](https://ranger.github.io/ranger.1.html#FLAGS)


More tips [^](#Contents)
=========

Getting Help
------------

You can get help while using Ranger by pressing `?`, followed by:

-   `m`: opens the man page for ranger
-   `k`: opens a list of keybindings
-   `c`: opens a list of available commands and descriptions 
-   `s`: opens a list of settings and their current values


Metadata
--------

Storing the file metadata is a brand new feature of `ranger`. It may
be used to add arbitrary key-value data to any file. Calling `:meta
title a very interesting title` will set the tag "title" of the
current file to "a very interesting title".

`:meta` is most commonly used in conjunction with `:linemode`. The
built-in linemodes are bound to "M" followed by some letter. At the
moment of writing this guide, there are 6 built-in linemodes:

-   `filename`: no metadata, the default mode of ranger,
-   `permissions`: file permissions are displayed next to the files,
-   `fileinfo`: show file type information based on shell `file` commmand
-   `mtime`: show the modified time of files
-   `sizemtime`: show the size and the modified time
-   `metatitle`: see below.

The last line mode, `metatitle`, is extremely handy for organizing all
sorts of documents: books, movies, pictures and more. It displays the
files based on their metadata. The current format is:
`[[year - ]title] alignment [authors]`. Bracketed content is ignored
if empty. The `title` field is mandatory for this to work. To define
a custom linemode, please refer to this page:
[[Custom linemodes|Custom linemodes]].

`:meta` stores the metadata in the ".metadata.json" file for each
directory in which it is used.
 