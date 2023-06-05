# A
### allowrevins
#### Type
`boolean` (default `off`)
#### Scope
`global`
#### Description
Allow `CTRL-_` in Insert and Command-line mode. This is default off, to avoid that users that accidentally type `CTRL-_` instead of `SHIFT-_` get into reverse Insert mode, and don't know how to get out. See `revins`.

<br>

### autochdir
#### Type
`boolean` (default `off`)
#### Scope
`global`
#### Description
When on, Vim will change the current working directory whenever you open a file, switch buffers, delete a buffer or open/close a window.

It will change to the directory containing the file which was opened or selected. When a buffer has no name it also has no directory, thus the current directory won't change when navigating to it.

<br>

### autoindent
#### Type
`boolean` (default `on`)
#### Scope
`local to buffer`
#### Description
Copy indent from current line when starting a new line (typing `CR` in Insert mode or when using the `o` or `O` command). If you do not type anything on the new line except `BS` or `CTRL-D` and then type `Esc`, `CTRL-O` or `CR`, the indent is deleted again. Moving the cursor to another line has the same effect, unless the `I` flag is included in `cpoptions`.

When autoindent is on, formatting (with the `gq` command or when you reach `textwidth` in Insert mode) uses the indentation of the first line.
	
When `smartindent` or `cindent` is on the indent is changed in a different way.

<br>

### autoread
#### Type
`boolean` (default `on`)
#### Scope
`global` or `local to buffer` (global-local)
#### Description
When a file has been detected to have been changed outside of Vim and it has not been changed inside of Vim, automatically read it again.

When the file has been deleted this is not done, so you have the text from before it was deleted. When it appears again then it is read.

<br>

### autowrite
#### Type
`boolean` (default `off`)
#### Scope
`global`
#### Description
Write the contents of the file, if it has been modified, on each `:next`, `:rewind`, `:last`, `:first`, `:previous`, `:stop`, `:suspend`, `:tag`, `:!`, `:make`, `CTRL-]` and `CTRL-^` command; and when a `:buffer`, `CTRL-O`, `CTRL-I`, `A-Z0-9`, or `A-Z0-9` command takes one to another file.

A buffer is not written if it becomes hidden, e.g. when `bufhidden` is set to `hide` and `:next` is used.
	
Note that for some commands the `autowrite` option is not used, see `autowriteall` for that.

Some buffers will not be written, specifically when `buftype` is `nowrite`, `nofile`, `terminal` or `prompt`.

<br>

### 
#### Type

#### Scope

#### Description


<br>