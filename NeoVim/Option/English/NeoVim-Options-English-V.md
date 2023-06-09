# varsofttabstop
### Type
string (default "")
### Scope
local to buffer
### Description
A list of the number of spaces that a <Tab> counts for while editing,
 such as inserting a <Tab> or using <BS>. It "feels" like variable-
 width <Tab>s are being inserted, while in fact a mixture of spaces
 and <Tab>s is used. Tab widths are separated with commas, with the
 final value applying to all subsequent tabs.
 For example, when editing assembly language files where statements
 start in the 9th column and comments in the 41st, it may be useful
 to use the following:
:set varsofttabstop=8,32,8
 This will set soft tabstops with 8 and 8 + 32 spaces, and 8 more
 for every column thereafter.
 Note that the value of 'softtabstop' will be ignored while
 'varsofttabstop' is set.

<br>

# vartabstop
### Type
string (default "")
### Scope
local to buffer
### Description
A list of the number of spaces that a <Tab> in the file counts for,
 separated by commas. Each value corresponds to one tab, with the
 final value applying to all subsequent tabs. For example:
:set vartabstop=4,20,10,8
 This will make the first tab 4 spaces wide, the second 20 spaces,
 the third 10 spaces, and all following tabs 8 spaces.
 Note that the value of 'tabstop' will be ignored while 'vartabstop'
 is set.

<br>

# verbose
### Type
number (default 0)
### Scope
global
### Description
Sets the verbosity level. Also set by -V and :verbose.
 Tracing of options in Lua scripts is activated at level 1; Lua scripts
 are not traced with verbose=0, for performance.
 If greater than or equal to a given level, Nvim produces the following
 messages:
 Level Messages
 ----------------------------------------------------------------------
 1 Lua assignments to options, mappings, etc.
 2 When a file is ":source"'ed, or shada file is read or written.
 3 UI info, terminal capabilities.
 4 Shell commands.
 5 Every searched tags file and include file.
 8 Files for which a group of autocommands is executed.
 9 Executed autocommands.
 11 Finding items in a path.
 12 Vimscript function calls.
 13 When an exception is thrown, caught, finished, or discarded.
 14 Anything pending in a ":finally" clause.
 15 Ex commands from a script (truncated at 200 characters).
 16 Ex commands.
 If 'verbosefile' is set then the verbose messages are not displayed.

<br>

# verbosefile
### Type
string (default empty)
### Scope
global
### Description
When not empty all messages are written in a file with this name.
 When the file exists messages are appended.
 Writing to the file ends when Vim exits or when 'verbosefile' is made
 empty. Writes are buffered, thus may not show up for some time.
 Setting 'verbosefile' to a new value is like making it empty first.
 The difference with :redir is that verbose messages are not
 displayed when 'verbosefile' is set.

<br>

# viewdir
### Type
string (default: "$XDG_STATE_HOME/nvim/view//")
### Scope
global
### Description
Name of the directory where to store files for :mkview.
 This option cannot be set from a modeline or in the sandbox, for
 security reasons.

<br>

# viewoptions
### Type
string (default: "folds,cursor,curdir")
### Scope
global
### Description
Changes the effect of the :mkview command. It is a comma-separated
 list of words. Each word enables saving and restoring something:
 word save and restore
 cursor cursor position in file and in window
 curdir local current directory, if set with :lcd
 folds manually created folds, opened/closed folds and local
 fold options
 options options and mappings local to a window or buffer (not
 global values for local options)
 localoptions same as "options"
 slash deprecated Always enabled. Uses "/" in filenames.
 unix deprecated Always enabled. Uses "\n" line endings.

<br>

# virtualedit
### Type
string (default "")
### Scope
global or local to window global-local
### Description
A comma-separated list of these words:
 block Allow virtual editing in Visual block mode.
 insert Allow virtual editing in Insert mode.
 all Allow virtual editing in all modes.
 onemore Allow the cursor to move just past the end of the line
 none When used as the local value, do not allow virtual
 editing even when the global value is set. When used
 as the global value, "none" is the same as "".
 NONE Alternative spelling of "none".
 Virtual editing means that the cursor can be positioned where there is
 no actual character. This can be halfway into a tab or beyond the end
 of the line. Useful for selecting a rectangle in Visual mode and
 editing a table.
 "onemore" is not the same, it will only allow moving the cursor just
 after the last character of the line. This makes some commands more
 consistent. Previously the cursor was always past the end of the line
 if the line was empty. But it is far from Vi compatible. It may also
 break some plugins or Vim scripts. For example because l can move
 the cursor after the last character. Use with care!
 Using the $ command will move to the last character in the line, not
 past it. This may actually move the cursor to the left!
 The g$ command will move to the end of the screen line.
 It doesn't make sense to combine "all" with "onemore", but you will
 not get a warning for it.
 When combined with other words, "none" is ignored.

<br>

# visualbell
### Type
boolean (default off)
### Scope
global
### Description
Use visual bell instead of beeping. Also see 'errorbells'.