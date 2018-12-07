Installing and running
-------------
`git clone https://github.com/ranger/ranger`  
`cd ./ranger`  
`sudo python3 setup.py install --optimize=1 --record=install_log.txt`  
`ranger`  

Navigating, selecting files and base operations
=================================================
Navigating: 
---------------  
 `arrows` or `h,j,k,l` (vim-style key-bindings)  
 `h` go to parent directory  
 `j` go down  
 `k` go up  
 `l` run current file/go to current directory  

Faster navigating: 
-------------------------------------  
`/` (search file or folder in current directory)  
`f` (find file or folder in current directory and run it)  
`J` or `^d` (go half page down)  
`K` or `^u` (go half page up)  

`gg` (go to the top)  
`G` (go to the bottom)  
`g[r,d,e,m,M,o,u,h]` (go to some dirs)  

Hint: After typing the first `g`, you'll see all possible options	
with its description.

Showing hidden files, selecting files, sorting:
---------------------------------------
`zh` or `backspace` (show hidden files)  
`space` (select file)  
`v` (invert selection)  
Sorting operations starts with `o` key.  
Just press `o` and choose preferred sorting option.

Tabs:
----------------------------  
`gt` (create tab)  
`TAB` or `ALT-tabNum` (switch tab)   
`gc`  (close current tab)  

Bookmarks: 
-----------------------------  
`mKey` (create bookmark)  
 `Key (jump to bookmarked location)  
`` (jump back) 

Base operations:  
----------------------	  
`yy` (to yank/copy selected files)  
`dd` (to cut selected files)  
`pp` (to paste copied/cutted files)  
`po` (to paste file with overwriting)  

Hint: After typing the first letter of operation you'll see all options  

Running ranger commands, using bash from ranger, using macros
=============================================================

Ranger commands:	
-----------------------
`:delete` (deletes selected files)  
`:rename` newname (renames current file)  
`:mkdir` dirname  (create directory)  
`:cd` path  

Using bash shell:
---------------------  
`S` (pause ranger and open bash shell)  
`exit` (return to ranger from bash shell)  

`s` or `:shell` (run bash command inside ranger window)  
For example, `:shell chmod a+rw somefile`  

Hint: You can use macros from below instead of actual filenames  
For example,  `:shell chmod a+rw %f`  

Using macros:
----------------  
`%s` - all selected files  
`%f` - highlighted file only  
`%d` - the path of the current directory  

