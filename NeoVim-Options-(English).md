# A
### allowrevins
#### Type
`boolean` (default `off`)
#### Scope
`global`
#### Description
Allow `CTRL-_` in Insert and Command-line mode. This is default off, to avoid that users that accidentally type `CTRL-_` instead of `SHIFT-_` get into reverse Insert mode, and don't know how to get out. See `revins`.

<br>

### ambiwidth
#### Type
`string` (default `"single"`)
#### Scope
`global`
#### Description
Tells Vim what to do with characters with East Asian Width Class Ambiguous (such as Euro, Registered Sign, Copyright Sign, Greek letters, Cyrillic letters).
	
There are currently two possible values:
|Value|Effect|
|:---:|:---|
|`"single"`|Use the same width as characters in US-ASCII. This is expected by most users.|
|`"double"`|Use twice the width of ASCII characters.|
	
The value `"double"` cannot be used if `listchars` or `fillchars` contains a character that would be double width. These errors may also be given when calling `setcellwidths()`.

The values are overruled for characters specified with `setcellwidths()`.
	
There are a number of CJK fonts for which the width of glyphs for those characters are solely based on how many octets they take in legacy/traditional CJK encodings. In those encodings, Euro, Registered sign, Greek/Cyrillic letters are represented by two octets, therefore those fonts have `wide` glyphs for them. This is also true of some line drawing characters used to make tables in text file. Therefore, when a CJK font is used for GUI Vim or Vim is running inside a terminal (emulators) that uses a CJK font (or Vim is run inside an xterm invoked with `-cjkwidth` option.), this option should be set to `"double"` to match the width perceived by Vim with the width of glyphs in the font. Perhaps it also has to be set to `double` under CJK MS-Windows when the system locale is set to one of CJK locales.

<br>

### autochdir
#### Type
`boolean` (default `off`)
#### Scope
`global`
#### Description
When on, Vim will change the current working directory whenever you open a file, switch buffers, delete a buffer or open/close a window. It will change to the directory containing the file which was opened or selected. When a buffer has no name it also has no directory, thus the current directory won't change when navigating to it.

<br>

### arabic
#### Type
`boolean` (default `off`)
#### Scope
`local to window`
#### Description
This option can be set to start editing Arabic text.
	
Setting this option will :
+ Set the `rightleft` option, unless `termbidi` is set.
+ Set the `arabicshape` option, unless `termbidi` is set.
+ Set the `keymap` option to `arabic`; in Insert mode `CTRL-^` toggles between typing English and Arabic key mapping.
+ Set the `delcombine` option
	
Resetting this option will :
+ Reset the `rightleft` option.
+ Disable the use of `keymap` (without changing its value). Note that `arabicshape` and `delcombine` are not reset (it is a global option).

<br>

### arabicshape
#### Type
`boolean` (default `on`)
#### Scope
`global`
#### Description
When on and `termbidi` is off, the required visual character corrections that need to take place for displaying the Arabic language take effect. Shaping, in essence, gets enabled.

The term is a broad one which encompasses:
1. The changing/morphing of characters based on their location within a word (initial, medial, final and stand-alone).
2. The enabling of the ability to compose characters
3. The enabling of the required combining of some characters

When disabled the display shows each character's true stand-alone form.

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

### autowriteall
#### Type
`boolean` (default `off`)
#### Scope
`global`
#### Description
Like `autowrite`, but also used for commands `:edit`, `:enew`, `:quit`, `:qall`, `:exit`, `:xit`, `:recover` and closing the Vim window. Setting this option also implies that Vim behaves like `autowrite` has been set.

<br>

# B
### background
#### Type
`string` (default `"dark"`)
#### Scope
`global`
#### Description
When set to `"dark"` or `"light"`, adjusts the default color groups for that background type. The TUI or other UI sets this on startup (triggering OptionSet) if it can detect the background color.

This option does NOT change the background color, it tells Nvim what the `inherited`(terminal/GUI) background looks like.
	
See `:hi-normal` if you want to set the background color explicitly.
	
When a color scheme is loaded (the `g:colors_name` variable is set) setting `background` will cause the color scheme to be reloaded. If the color scheme adjusts to the value of `background` this will work. However, if the color scheme sets `background` itself the effect may be undone. First delete the `g:colors_name` variable when needed.

Normally this option would be set in the vimrc file. Possibly depending on the terminal name. 

Example:
```
:if $TERM ==# "xterm"
:  set background=dark
:endif
```

When this option is set, the default settings for the highlight groups will change. To use other settings, place `:highlight` commands AFTER the setting of the `background` option. This option is also used in the `$VIMRUNTIME/syntax/syntax.vim` file to select the colors for syntax highlighting. After changing this option, you must load syntax.vim again to see the result. This can be done with ":syntax on".

<br>

### backspace
#### Type
`string` (default `"indent,eol,start"`)
#### Scope
`global`
#### Description
Influences the working of `BS`, `Del`, `CTRL-W` and `CTRL-U` in Insert mode. This is a list of items, separated by commas. Each item allows a way to backspace over something:
|Value|Effect|
|:---:|:---|
|`indent`|allow backspacing over autoindent|
|`eol`|allow backspacing over line breaks (join lines)|
|`start`|allow backspacing over the start of insert. `CTRL-W` and `CTRL-U` stop once at the start of insert.|
|`nostop`|like start, except `CTRL-W` and `CTRL-U` do not stop at the start of insert.|

When the value is empty, Vi compatible backspacing is used, none of the ways mentioned for the items above are possible.

For backwards compatibility with version 5.4 and earlier:
|Value|Effect|
|:---:|:---|
|`0`|same as `:set backspace=` (Vi compatible)|
|`1`|same as `:set backspace=indent,eol`|
|`2`|same as `:set backspace=indent,eol,start`|
|`3`|same as `:set backspace=indent,eol,nostop`|

<br>

### backup
#### Type
`boolean` (default `off`)
#### Scope
`global`
#### Description
Make a backup before overwriting a file.  Leave it around after the file has been successfully written.  If you do not want to keep the backup file, but you do want a backup while the file is being written, reset this option and set the `writebackup` option (this is the default).  If you do not want a backup file at all reset both options (use this if your file system is almost full).  See the backup-table for more explanations.
	
When the `backupskip` pattern matches, a backup is not made anyway.
	
When `patchmode` is set, the backup may be renamed to become the oldest version of a file.

<br>

### backupcopy
#### Type
`string` (default: `"auto"`)			
#### Scope
`global` or `local to buffer` (global-local)
#### Description
When writing a file and a backup is made, this option tells how it's done. This is a comma-separated list of words.

The main values are:
|Value|Effect|
|:---:|:---|
|`"yes"`|make a copy of the file and overwrite the original one|
|`"no"`|rename the file and write a new one|
|`"auto"`|one of the previous, what works best|

Extra values that can be combined with the ones above are:
|Value|Effect|
|:---:|:---|
|`"breaksymlink"`|always break symlinks when writing|
|`"breakhardlink"`|always break hardlinks when writing|

Making a copy and overwriting the original file:
- Takes extra time to copy the file.
- When the file has special attributes, is a (hard/symbolic) link or has a resource fork, all this is preserved.
- When the file is a link the backup will have the name of the link, not of the real file.

Renaming the file and writing a new one:
- It's fast.
- Sometimes not all attributes of the file can be copied to the new file.
- When the file is a link the new file will not be a link.

The `"auto"` value is the middle way: When Vim sees that renaming the file is possible without side effects (the attributes can be passed on and the file is not a link) that is used.  When problems are expected, a copy will be made.

The `"breaksymlink"` and `"breakhardlink"` values can be used in combination with any of `"yes"`, `"no"` and `"auto"`.  When included, they force Vim to always break either symbolic or hard links by doing exactly what the "no" option does, renaming the original file to become the backup and writing a new file in its place.  This can be useful for example in source trees where all the files are symbolic or hard links and any changes should stay in the local source tree, not be propagated back to the original source.
	
One situation where `"no"` and `"auto"` will cause problems: A program that opens a file, invokes Vim to edit that file, and then tests if the open file was changed (through the file descriptor) will check the backup file instead of the newly created file.  `crontab -e` is an example.

When a copy is made, the original file is truncated and then filled with the new text.  This means that protection bits, owner and symbolic links of the original file are unmodified.  The backup file, however, is a new file, owned by the user who edited the file.  The group of the backup is set to the group of the original file.  If this fails, the protection bits for the group are made the same as for others.

When the file is renamed, this is the other way around: The backup has the same attributes of the original file, and the newly written file is owned by the current user.  When the file was a (hard/symbolic) link, the new file will not!  That's why the `"auto"` value doesn't rename when the file is a link.  The owner and group of the newly written file will be set to the same ones as the original file, but the system may refuse to do this.  In that case the `"auto"` value will again not rename the file.

<br>

### backupdir
#### Type
`string` (default `".,$XDG_STATE_HOME/nvim/backup//"`)
#### Scope
`global`
#### Description
List of directories for the backup file, separated with commas.
- The backup file will be created in the first directory in the list where this is possible.  If none of the directories exist Nvim will attempt to create the last directory in the list.
- Empty means that no backup file will be created (`patchmode` is impossible).  Writing may fail because of this.
- A directory `.` means to put the backup file in the same directory as the edited file.
- A directory starting with `./` (or `.\` for MS-Windows) means to put the backup file relative to where the edited file is.  The leading `.` is replaced with the path name of the edited file. (`.` inside a directory name has no special meaning).
- Spaces after the comma are ignored, other spaces are considered part of the directory name.  To have a space at the start of a directory name, precede it with a backslash.
- To include a comma in a directory name precede it with a backslash.
- A directory name may end in an `'/'`.
- For Unix and Win32, if a directory ends in two path separators `"//"`, the swap file name will be built from the complete path to the file with all path separators changed to percent `'%'` signs. This will ensure file name uniqueness in the backup directory. On Win32, it is also possible to end with `"\\"`.  However, When a separating comma is following, you must use `"//"`, since `"\\"` will include the comma in the file name. Therefore it is recommended to use `'//'`, instead of `'\\'`.
- Environment variables are expanded `:set_env`.
- Careful with `'\'` characters, type one before a space, type two to get one in the option (see `option-backslash`), for example:

  ```
  :set bdir=c:\\tmp,\ dir\\,with\\,commas,\\\ dir\ with\ spaces
  ```
- For backwards compatibility with Vim version 3.0 a `'>'` at the start of the option is removed. See also `backup` and `writebackup` options. If you want to hide your backup files on Unix, consider this value:

  ```
  :set backupdir=./.backup,~/.backup,.,/tmp
  ```

  You must create a `.backup` directory in each directory and in your home directory for this to work properly. The use of `:set+=` and `:set-=` is preferred when adding or removing directories from the list.  This avoids problems when a future version uses another default. This option cannot be set from a `modeline` or in the `sandbox`, for security reasons.

<br>

### backupext
#### Type
`string` (default `"~"`)
#### Scope
`global`
#### Description
String which is appended to a file name to make the name of the backup file.  The default is quite unusual, because this avoids accidentally overwriting existing files with a backup file.  You might prefer using `.bak`, but make sure that you don't have files with `.bak` that you want to keep.
	
Only normal file name characters can be used; `/\*?[|<>` are illegal.

If you like to keep a lot of backups, you could use a BufWritePre autocommand to change 'backupext' just before writing the file to include a timestamp.

```
:au BufWritePre * let &bex = '-' .. strftime("%Y%b%d%X") .. '~'
```	

Use `backupdir` to put the backup in a different directory.

<br>

### backupskip
#### Type
`string` (default `"$TMPDIR/*,$TMP/*,$TEMP/*"`)
|OS|Value|
|:---:|:---|
|Unix|`"/tmp/*,$TMPDIR/*,$TMP/*,$TEMP/*"`|
|Mac|`"/private/tmp/*,$TMPDIR/*,$TMP/*,$TEMP/*"`|
#### Scope	
`global`
#### Description
A list of file patterns.  When one of the patterns matches with the name of the file which is written, no backup file is created.  Both the specified file name and the full path name of the file are used. The pattern is used like with `:autocmd`, see `autocmd-pattern`. Watch out for special characters, see `option-backslash`. When `$TMPDIR`, `$TMP` or `$TEMP` is not defined, it is not used for the default value.  `/tmp/*` is only used for Unix.

##### Warning
Not having a backup file means that when Vim fails to write your buffer correctly and then, for whatever reason, Vim exits, you lose both the original file and what you were writing.  Only disable backups if you don't care about losing the file.

Note that environment variables are not expanded.  If you want to use $HOME you must expand it explicitly, e.g.:
>
		:let &backupskip = escape(expand('$HOME'), '\') .. '/tmp/*'

<	
Note that the default also makes sure that "crontab -e" works (when a backup would be made by renaming the original file crontab won't see the newly created file).  Also see 'backupcopy' and |crontab|.

<br>

### belloff	
#### Type
string (default "all")
#### Scope
global
#### Description
Specifies for which events the bell will not be rung. It is a comma-separated list of items. For each item that is present, the bell will be silenced. This is most useful to specify specific events in insert mode to be silenced.

	item	    meaning when present	~
	all	    All events.
	backspace   When hitting <BS> or <Del> and deleting results in an
		    error.
	cursor	    Fail to move around using the cursor keys or
		    <PageUp>/<PageDown> in |Insert-mode|.
	complete    Error occurred when using |i_CTRL-X_CTRL-K| or
		    |i_CTRL-X_CTRL-T|.
	copy	    Cannot copy char from insert mode using |i_CTRL-Y| or
		    |i_CTRL-E|.
	ctrlg	    Unknown Char after <C-G> in Insert mode.
	error	    Other Error occurred (e.g. try to join last line)
		    (mostly used in |Normal-mode| or |Cmdline-mode|).
	esc	    hitting <Esc> in |Normal-mode|.
	hangul	    Ignored.
	lang	    Calling the beep module for Lua/Mzscheme/TCL.
	mess	    No output available for |g<|.
	showmatch   Error occurred for 'showmatch' function.
	operator    Empty region error |cpo-E|.
	register    Unknown register after <C-R> in |Insert-mode|.
	shell	    Bell from shell output |:!|.
	spell	    Error happened on spell suggest.
	wildmode    More matches in |cmdline-completion| available
		    (depends on the 'wildmode' setting).

This is most useful to fine tune when in Insert mode the bell should be rung. For Normal mode and Ex commands, the bell is often rung to indicate that an error occurred. It can be silenced by adding the "error" keyword.

<br>

### binary
#### Type
boolean (default off)
#### Scope
local to buffer
#### Description
This option should be set before editing a binary file.  You can also use the |-b| Vim argument.  When this option is switched on a few options will be changed (also when it already was on):
		'textwidth'  will be set to 0
		'wrapmargin' will be set to 0
		'modeline'   will be off
		'expandtab'  will be off
	
Also, 'fileformat' and 'fileformats' options will not be used, the file is read and written like 'fileformat' was "unix" (a single <NL> separates lines). The 'fileencoding' and 'fileencodings' options will not be used, the file is read without conversion.
	
NOTE: When you start editing a(nother) file while the 'bin' option is on, settings from autocommands may change the settings again (e.g., 'textwidth'), causing trouble when editing.  You might want to set 'bin' again when the file has been loaded. The previous values of these options are remembered and restored when 'bin' is switched from on to off.  Each buffer has its own set of saved option values. To edit a file with 'binary' set you can use the |++bin| argument. This avoids you have to do ":set bin", which would have effect for all files you edit.
	
When writing a file the <EOL> for the last line is only written if there was one in the original file (normally Vim appends an <EOL> to the last line if there is none; this would make the file longer).  See the 'endofline' option.

<br>

### bomb
#### Type
boolean (default off)
#### Scope
local to buffer
#### Description
When writing a file and the following conditions are met, a BOM (Byte Order Mark) is prepended to the file:
	- this option is on
	- the 'binary' option is off
	- 'fileencoding' is "utf-8", "ucs-2", "ucs-4" or one of the little/big endian variants.

Some applications use the BOM to recognize the encoding of the file. Often used for UCS-2 files on MS-Windows.  For other applications it causes trouble, for example: "cat file1 file2" makes the BOM of file2 appear halfway through the resulting file.  Gcc doesn't accept a BOM. When Vim reads a file and 'fileencodings' starts with "ucs-bom", a check for the presence of the BOM is done and 'bomb' set accordingly. Unless 'binary' is set, it is removed from the first line, so that you don't see it when editing.  When you don't change the options, the BOM will be restored when writing the file.

<br>

### breakat
#### Type
string (default " ^I!@*-+;:,./?")
#### Scope
global
#### Description
This option lets you choose which characters might cause a line break if 'linebreak' is on.  Only works for ASCII characters.

<br>

### breakindent
#### Type
boolean (default off)
#### Scope
local to window
#### Description
Every wrapped line will continue visually indented (same amount of space as the beginning of that line), thus preserving horizontal blocks of text.

<br>

### breakindentopt
#### Type
string (default empty)
#### Scope
local to window
#### Description
Settings for 'breakindent'. It can consist of the following optional items and must be separated by a comma:
		min:{n}	    Minimum text width that will be kept after
			    applying 'breakindent', even if the resulting
			    text should normally be narrower. This prevents
			    text indented almost to the right window border
			    occupying lot of vertical space when broken.
			    (default: 20)
		shift:{n}   After applying 'breakindent', the wrapped line's
			    beginning will be shifted by the given number of
			    characters.  It permits dynamic French paragraph
			    indentation (negative) or emphasizing the line
			    continuation (positive).
			    (default: 0)
		sbr	    Display the 'showbreak' value before applying the
			    additional indent.
			    (default: off)
		list:{n}    Adds an additional indent for lines that match a
			    numbered or bulleted list (using the
			    'formatlistpat' setting).
		list:-1	    Uses the length of a match with 'formatlistpat'
			    for indentation.
			    (default: 0)
		column:{n}  Indent at column {n}. Will overrule the other
			    sub-options. Note: an additional indent may be
			    added for the 'showbreak' setting.
			    (default: off)

<br>

### browsedir
#### Type
string	(default: "last")
#### Scope
global
#### Description
Which directory to use for the file browser:
	   last		Use same directory as with last file browser, where a
			file was opened or saved.
	   buffer	Use the directory of the related buffer.
	   current	Use the current directory.
	   {path}	Use the specified directory

<br>

### bufhidden
#### Type
string (default: "")
#### Scope
local to buffer
#### Description
This option specifies what happens when a buffer is no longer displayed in a window:
	  <empty>	follow the global 'hidden' option
	  hide		hide the buffer (don't unload it), even if 'hidden' is
			not set
	  unload	unload the buffer, even if 'hidden' is set; the
			|:hide| command will also unload the buffer
	  delete	delete the buffer from the buffer list, even if
			'hidden' is set; the |:hide| command will also delete
			the buffer, making it behave like |:bdelete|
	  wipe		wipe the buffer from the buffer list, even if
			'hidden' is set; the |:hide| command will also wipe
			out the buffer, making it behave like |:bwipeout|

CAREFUL: when "unload", "delete" or "wipe" is used changes in a buffer are lost without a warning.  Also, these values may break autocommands that switch between buffers temporarily. This option is used together with 'buftype' and 'swapfile' to specify special kinds of buffers.   See |special-buffers|.

<br>

### buflisted
#### Type
boolean (default: on)
#### Scope
local to buffer
#### Description
When this option is set, the buffer shows up in the buffer list.  If it is reset it is not used for ":bnext", "ls", the Buffers menu, etc. This option is reset by Vim for buffers that are only used to remember a file name or marks.  Vim sets it when starting to edit a buffer. But not when moving to a buffer with ":buffer".

<br>

### buftype
#### Type
string (default: "")
#### Scope
local to buffer
#### Description
The value of this option specifies the type of a buffer:
	  <empty>	normal buffer
	  acwrite	buffer will always be written with |BufWriteCmd|s
	  help		help buffer (do not set this manually)
	  nofile	buffer is not related to a file, will not be written
	  nowrite	buffer will not be written
	  quickfix	list of errors |:cwindow| or locations |:lwindow|
	  terminal	|terminal-emulator| buffer
	  prompt	buffer where only the last line can be edited, meant
			to be used by a plugin, see |prompt-buffer|

This option is used together with 'bufhidden' and 'swapfile' to specify special kinds of buffers.   See |special-buffers|. Also see |win_gettype()|, which returns the type of the window.

Be careful with changing this option, it can have many side effects! One such effect is that Vim will not check the timestamp of the file, if the file is changed by another program this will not be noticed.

A "quickfix" buffer is only used for the error list and the location list.  This value is set by the |:cwindow| and |:lwindow| commands and you are not supposed to change it.

"nofile" and "nowrite" buffers are similar:
	both:		The buffer is not to be written to disk, ":w" doesn't
			work (":w filename" does work though).
	both:		The buffer is never considered to be |'modified'|.
			There is no warning when the changes will be lost, for
			example when you quit Vim.
	both:		A swap file is only created when using too much memory
			(when 'swapfile' has been reset there is never a swap
			file).
	nofile only:	The buffer name is fixed, it is not handled like a
			file name.  It is not modified in response to a |:cd|
			command.
	both:		When using ":e bufname" and already editing "bufname"
			the buffer is made empty and autocommands are
			triggered as usual for |:edit|.

"acwrite" implies that the buffer name is not related to a file, like "nofile", but it will be written.  Thus, in contrast to "nofile" and "nowrite", ":w" does work and a modified buffer can't be abandoned without saving.  For writing there must be matching |BufWriteCmd|, |FileWriteCmd| or |FileAppendCmd| autocommands.

<br>

### 
#### Type

#### Scope

#### Description