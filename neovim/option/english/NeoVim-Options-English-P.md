# packpath
### Type
string (default: see 'runtimepath')
### Description
Directories used to find packages. See packages andrtp-packages.

<br>

# paragraphs
### Type
string (default "IPLPPPQPP TPHPLIPpLpItpplpipbp")
### Scope
global
### Description
Specifies the nroff macros that separate paragraphs. These are pairs
 of two letters (see object-motions).

<br>

# patchexpr
### Type
string (default "")
### Scope
global
### Description
Expression which is evaluated to apply a patch to a file and generate
 the resulting new version of the file. See diff-patchexpr.

<br>

# patchmode
### Type
string (default "")
### Scope
global
### Description
When non-empty the oldest version of a file is kept. This can be used
 to keep the original version of a file if you are changing files in a
 source distribution. Only the first time that a file is written a
 copy of the original file will be kept. The name of the copy is the
 name of the original file with the string in the 'patchmode' option
 appended. This option should start with a dot. Use a string like
 ".orig" or ".org". 'backupdir' must not be empty for this to work
 (Detail: The backup file is renamed to the patchmode file after the
 new file has been successfully written, that's why it must be possible
 to write a backup file). If there was no file to be backed up, an
 empty file is created.
 When the 'backupskip' pattern matches, a patchmode file is not made.
 Using 'patchmode' for compressed files appends the extension at the
 end (e.g., "file.gz.orig"), thus the resulting name isn't always
 recognized as a compressed file.
 Only normal file name characters can be used, "/\*?[|<>" are illegal.

<br>

# path
### Type
string (default: ".,,")
### Scope
global or local to buffer global-local
### Description
This is a list of directories which will be searched when using the
 gf, [f, ]f, ^Wf, :find, :sfind, :tabfind and other commands,
 provided that the file being searched for has a relative path (not
 starting with "/", "./" or "../"). The directories in the 'path'
 option may be relative or absolute.
Use commas to separate directory names:
:set path=.,/usr/local/include,/usr/include
Spaces can also be used to separate directory names (for backwards compatibility with version 3.0). To have a space in a directory name, precede it with an extra backslash, and escape the space:
:set path=.,/dir/with\\\ space
To include a comma in a directory name precede it with an extra backslash:
:set path=.,/dir/with\\,comma
To search relative to the directory of the current file, use:
:set path=.
To search in the current directory use an empty string between two commas:
:set path=,,
A directory name may end in a ':' or '/'.
Environment variables are expanded :set_env.
When using netrw.vim URLs can be used. For example, adding "https://www.vim.org" will make ":find index.html" work.
Search upwards and downwards in a directory tree using "*", "**" and ";". See file-searching for info and syntax.
Careful with '\' characters, type two to get one in the option:
:set path=.,c:\\include
  Or just use '/' instead:
:set path=.,c:/include
 Don't forget "." or files won't even be found in the same directory as
 the file!
 The maximum length is limited. How much depends on the system, mostly
 it is something like 256 or 1024 characters.
 You can check if all the include files are found, using the value of
 'path', see :checkpath.
 The use of :set+= and :set-= is preferred when adding or removing
 directories from the list. This avoids problems when a future version
 uses another default. To remove the current directory use:
:set path-=
 To add the current directory use:
:set path+=
 To use an environment variable, you probably need to replace the
 separator. Here is an example to append $INCL, in which directory
 names are separated with a semi-colon:
:let &path = &path .. "," .. substitute($INCL, ';', ',', 'g')
 Replace the ';' with a ':' or whatever separator is used. Note that
 this doesn't work when $INCL contains a comma or white space.

<br>

# preserveindent
### Type
boolean (default off)
### Scope
local to buffer
### Description
When changing the indent of the current line, preserve as much of the
 indent structure as possible. Normally the indent is replaced by a
 series of tabs followed by spaces as required (unless 'expandtab' is
 enabled, in which case only spaces are used). Enabling this option
 means the indent will preserve as many existing characters as possible
 for indenting, and only add additional tabs or spaces as required.
 'expandtab' does not apply to the preserved white space, a Tab remains
 a Tab.
 NOTE: When using ">>" multiple times the resulting indent is a mix of
 tabs and spaces. You might not like this.
 Also see 'copyindent'.
 Use :retab to clean up white space.

<br>

# previewheight
### Type
number (default 12)
### Scope
global
### Description
Default height for a preview window. Used for :ptag and associated
 commands. Used for CTRL-W_} when no count is given.

<br>

# previewwindow
### Type
boolean (default off)
### Scope
local to window
### Description
Identifies the preview window. Only one window can have this option
 set. It's normally not set directly, but by using one of the commands
 :ptag, :pedit, etc.

<br>

# pumblend
### Type
number (default 0)
### Scope
global
### Description
Enables pseudo-transparency for the popup-menu. Valid values are in
 the range of 0 for fully opaque popupmenu (disabled) to 100 for fully
 transparent background. Values between 0-30 are typically most useful.
 It is possible to override the level for individual highlights within
 the popupmenu using highlight-blend. For instance, to enable
 transparency but force the current selected element to be fully opaque:
:set pumblend=15
:hi PmenuSel blend=0
 UI-dependent. Works best with RGB colors. 'termguicolors'

<br>

# pumheight
### Type
number (default 0)
### Scope
global
### Description
Maximum number of items to show in the popup menu
 (ins-completion-menu). Zero means "use available screen space".

<br>

# pumwidth
### Type
number (default 15)
### Scope
global
### Description
Minimum width for the popup menu (ins-completion-menu). If the
 cursor column + 'pumwidth' exceeds screen width, the popup menu is
 nudged to fit on the screen.

<br>

# pyxversion
### Type
number (default 3)
### Scope
global
### Description
Specifies the python version used for pyx* functions and commands
 python_x. As only Python 3 is supported, this always has the value
 1. Setting any other value is an error.
 This option cannot be set from a modeline or in the sandbox, for
 security reasons.