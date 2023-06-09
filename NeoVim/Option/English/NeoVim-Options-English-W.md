# warn
### Type
boolean (default on)
### Scope
global
### Description
Give a warning message when a shell command is used while the buffer
 has been changed.

<br>

# whichwrap
### Type
string (default: "b,s")
### Scope
global
### Description
Allow specified keys that move the cursor left/right to move to the
 previous/next line when the cursor is on the first/last character in
 the line. Concatenate characters to allow this for these keys:
 char  key  mode
 b <BS> Normal and Visual
 s <Space> Normal and Visual
 h "h" Normal and Visual (not recommended)
 l "l" Normal and Visual (not recommended)
 < <Left> Normal and Visual
 > <Right> Normal and Visual
 ~ "~" Normal
 [ <Left> Insert and Replace
 ] <Right> Insert and Replace
 For example:
:set ww=<,>,[,]
 allows wrap only when cursor keys are used.
 When the movement keys are used in combination with a delete or change
 operator, the <EOL> also counts for a character. This makes "3h"
 different from "3dh" when the cursor crosses the end of a line. This
 is also true for "x" and "X", because they do the same as "dl" and
 "dh". If you use this, you may also want to use the mapping
 ":map <BS> X" to make backspace delete the character in front of the
 cursor.
 When 'l' is included and it is used after an operator at the end of a
 line (not an empty line) then it will not move to the next line. This
 makes "dl", "cl", "yl" etc. work normally.

<br>

# wildchar
### Type
number (default: <Tab>)
### Scope
global
### Description
Character you have to type to start wildcard expansion in the
 command-line, as specified with 'wildmode'.
 More info here: cmdline-completion.
 The character is not recognized when used inside a macro. See
 'wildcharm' for that.
 Some keys will not work, such as CTRL-C, <CR> and Enter.
 Although 'wc' is a number option, you can set it to a special key:
:set wc=<Tab>

<br>

# wildcharm
### Type
number (default: none (0))
### Scope
global
### Description
'wildcharm' works exactly like 'wildchar', except that it is
 recognized when used inside a macro. You can find "spare" command-line
 keys suitable for this option by looking at ex-edit-index. Normally
 you'll never actually type 'wildcharm', just use it in mappings that
 automatically invoke completion mode, e.g.:
:set wcm=<C-Z>
:cnoremap ss so $vim/sessions/*.vim<C-Z>
 Then after typing :ss you can use CTRL-P & CTRL-N.

<br>

# wildignore
### Type
string (default "")
### Scope
global
### Description
A list of file patterns. A file that matches with one of these
 patterns is ignored when expanding wildcards, completing file or
 directory names, and influences the result of expand(), glob() and
 globpath() unless a flag is passed to disable this.
 The pattern is used like with :autocmd, see autocmd-pattern.
 Also see 'suffixes'.
 Example:
:set wildignore=*.o,*.obj
 The use of :set+= and :set-= is preferred when adding or removing
 a pattern from the list. This avoids problems when a future version
 uses another default.

<br>

# wildignorecase
### Type
boolean (default off)
### Scope
global
### Description
 When set case is ignored when completing file names and directories.
 Has no effect when 'fileignorecase' is set.
 Does not apply when the shell is used to expand wildcards, which
 happens when there are special characters.

<br>

# wildmenu
### Type
boolean (default on)
### Scope
global
### Description
When 'wildmenu' is on, command-line completion operates in an enhanced
 mode. On pressing 'wildchar' (usually <Tab>) to invoke completion,
 the possible matches are shown.
 When 'wildoptions' contains "pum", then the completion matches are
 shown in a popup menu. Otherwise they are displayed just above the
 command line, with the first match highlighted (overwriting the status
 line, if there is one).
 Keys that show the previous/next match, such as <Tab> or
 CTRL-P/CTRL-N, cause the highlight to move to the appropriate match.
 'wildmode' must specify "full": "longest" and "list" do not start
 'wildmenu' mode. You can check the current mode with wildmenumode().
 The menu is cancelled when a key is hit that is not used for selecting
 a completion.
 While the menu is active these keys have special meanings:
 CTRL-Y - accept the currently selected match and stop
  completion.
 CTRL-E - end completion, go back to what was there before
  selecting a match.
 <Left> <Right> - select previous/next match (like CTRL-P/CTRL-N)
 <Down> - in filename/menu name completion: move into a
  subdirectory or submenu.
 <CR> - in menu completion, when the cursor is just after a
  dot: move into a submenu.
 <Up> - in filename/menu name completion: move up into
  parent directory or parent menu.
 If you want <Left> and <Right> to move the cursor instead of selecting
 a different match, use this:
:cnoremap <Left> <Space><BS><Left>
:cnoremap <Right> <Space><BS><Right>
 hl-WildMenu highlights the current match.

<br>

# wildmode
### Type
string (default: "full")
### Scope
global
### Description
Completion mode that is used for the character specified with
 'wildchar'. It is a comma-separated list of up to four parts. Each
 part specifies what to do for each consecutive use of 'wildchar'. The
 first part specifies the behavior for the first use of 'wildchar',
 The second part for the second use, etc.
 Each part consists of a colon separated list consisting of the
 following possible values:
 "" Complete only the first match.
 "full" Complete the next full match. After the last match,
 the original string is used and then the first match
 again. Will also start 'wildmenu' if it is enabled.
 "longest" Complete till longest common string. If this doesn't
 result in a longer string, use the next part.
 "list" When more than one match, list all matches.
 "lastused" When completing buffer names and more than one buffer
 matches, sort buffers by time last used (other than
 the current buffer).
 When there is only a single match, it is fully completed in all cases.
 Examples of useful colon-separated values:
 "longest:full" Like "longest", but also start 'wildmenu' if it is
 enabled. Will not complete to the next full match.
 "list:full" When more than one match, list all matches and
 complete first match.
 "list:longest" When more than one match, list all matches and
 complete till longest common string.
 "list:lastused" When more than one buffer matches, list all matches
 and sort buffers by time last used (other than the
 current buffer).
 Examples:
:set wildmode=full
 Complete first full match, next match, etc. (the default)
:set wildmode=longest,full
 Complete longest common string, then each full match
:set wildmode=list:full
 List all matches and complete each full match
:set wildmode=list,full
 List all matches without completing, then each full match
:set wildmode=longest,list
 Complete longest common string, then list alternatives.
 More info here: cmdline-completion.

<br>

# wildoptions
### Type
string (default "pum,tagfile")
### Scope
global
### Description
A list of words that change how cmdline-completion is done.
 The following values are supported:
  fuzzy Use fuzzy-matching to find completion matches. When
 this value is specified, wildcard expansion will not
 be used for completion. The matches will be sorted by
 the "best match" rather than alphabetically sorted.
 This will find more matches than the wildcard
 expansion. Currently fuzzy matching based completion
 is not supported for file and directory names and
 instead wildcard expansion is used.
  pum Display the completion matches using the popup menu
 in the same style as the ins-completion-menu.
  tagfile When using CTRL-D to list matching tags, the kind of
 tag and the file of the tag is listed. Only one match
 is displayed per line. Often used tag kinds are:
 d #define
 f function

<br>

# winaltkeys
### Type
string (default "menu")
### Scope
global
 {only used in Win32}
### Description
Some GUI versions allow the access to menu entries by using the ALT
 key in combination with a character that appears underlined in the
 menu. This conflicts with the use of the ALT key for mappings and
 entering special characters. This option tells what to do:
  no Don't use ALT keys for menus. ALT key combinations can be
 mapped, but there is no automatic handling.
  yes ALT key handling is done by the windowing system. ALT key
 combinations cannot be mapped.
  menu Using ALT in combination with a character that is a menu
 shortcut key, will be handled by the windowing system. Other
 keys can be mapped.
 If the menu is disabled by excluding 'm' from 'guioptions', the ALT
 key is never used for the menu.
 This option is not used for <F10>; on Win32.

<br>

# winbar
### Type
string (default empty)
### Scope
global or local to window global-local
### Description
When non-empty, this option enables the window bar and determines its
 contents. The window bar is a bar that's shown at the top of every
 window with it enabled. The value of 'winbar' is evaluated like with
 'statusline'.
 When changing something that is used in 'winbar' that does not trigger
 it to be updated, use :redrawstatus.
 Floating windows do not use the global value of 'winbar'. The
 window-local value of 'winbar' must be set for a floating window to
 have a window bar.
 This option cannot be set in a modeline when 'modelineexpr' is off.

<br>

# winblend
### Type
number (default 0)
### Scope
local to window
### Description
Enables pseudo-transparency for a floating window. Valid values are in
 the range of 0 for fully opaque window (disabled) to 100 for fully
 transparent background. Values between 0-30 are typically most useful.
 UI-dependent. Works best with RGB colors. 'termguicolors'

<br>

# window
### Type
number (default screen height - 1)
### Scope
global
### Description
Window height used for CTRL-F and CTRL-B when there is only one
 window and the value is smaller than 'lines' minus one. The screen
 will scroll 'window' minus two lines, with a minimum of one.
 When 'window' is equal to 'lines' minus one CTRL-F and CTRL-B scroll
 in a much smarter way, taking care of wrapping lines.
 When resizing the Vim window, the value is smaller than 1 or more than
 or equal to 'lines' it will be set to 'lines' minus 1.
 Note: Do not confuse this with the height of the Vim window, use
 'lines' for that.

<br>

# winheight
### Type
number (default 1)
### Scope
global
### Description
Minimal number of lines for the current window. This is not a hard
 minimum, Vim will use fewer lines if there is not enough room. If the
 focus goes to a window that is smaller, its size is increased, at the
 cost of the height of other windows.
 Set 'winheight' to a small number for normal editing.
 Set it to 999 to make the current window fill most of the screen.
 Other windows will be only 'winminheight' high. This has the drawback
 that ":all" will create only two windows. To avoid "vim -o 1 2 3 4"
 to create only two windows, set the option after startup is done,
 using the VimEnter event:
au VimEnter * set winheight=999
 Minimum value is 1.
 The height is not adjusted after one of the commands that change the
 height of the current window.
 'winheight' applies to the current window. Use 'winminheight' to set
 the minimal height for other windows.

<br>

# winhighlight
### Type
string (default empty)
### Scope
local to window
### Description
Window-local highlights. Comma-delimited list of highlight
 group-name pairs "{hl-from}:{hl-to},..." where each {hl-from} is
 a highlight-groups item to be overridden by {hl-to} group in
 the window.
 Note: highlight namespaces take precedence over 'winhighlight'.
 See nvim_win_set_hl_ns() and nvim_set_hl().
 Highlights of vertical separators are determined by the window to the
 left of the separator. The 'tabline' highlight of a tabpage is
 decided by the last-focused window of the tabpage. Highlights of
 the popupmenu are determined by the current window. Highlights in the
 message area cannot be overridden.
 Example: show a different color for non-current windows:
set winhighlight=Normal:MyNormal,NormalNC:MyNormalNC

<br>

# winfixheight
### Type
boolean (default off)
### Scope
local to window
### Description
Keep the window height when windows are opened or closed and
 'equalalways' is set. Also for CTRL-W_=. Set by default for the
 preview-window and quickfix-window.
 The height may be changed anyway when running out of room.

<br>

# winfixwidth
### Type
boolean (default off)
### Scope
local to window
### Description
Keep the window width when windows are opened or closed and
 'equalalways' is set. Also for CTRL-W_=.
 The width may be changed anyway when running out of room.

<br>

# winminheight
### Type
number (default 1)
### Scope
global
### Description
The minimal height of a window, when it's not the current window.
 This is a hard minimum, windows will never become smaller.
 When set to zero, windows may be "squashed" to zero lines (i.e. just a
 status bar) if necessary. They will return to at least one line when
 they become active (since the cursor has to have somewhere to go.)
 Use 'winheight' to set the minimal height of the current window.
 This option is only checked when making a window smaller. Don't use a
 large number, it will cause errors when opening more than a few
 windows. A value of 0 to 3 is reasonable.

<br>

# winminwidth
### Type
number (default 1)
### Scope
global
### Description
The minimal width of a window, when it's not the current window.
 This is a hard minimum, windows will never become smaller.
 When set to zero, windows may be "squashed" to zero columns (i.e. just
 a vertical separator) if necessary. They will return to at least one
 line when they become active (since the cursor has to have somewhere
 to go.)
 Use 'winwidth' to set the minimal width of the current window.
 This option is only checked when making a window smaller. Don't use a
 large number, it will cause errors when opening more than a few
 windows. A value of 0 to 12 is reasonable.

<br>

# winwidth
### Type
number (default 20)
### Scope
global
### Description
Minimal number of columns for the current window. This is not a hard
 minimum, Vim will use fewer columns if there is not enough room. If
 the current window is smaller, its size is increased, at the cost of
 the width of other windows. Set it to 999 to make the current window
 always fill the screen. Set it to a small number for normal editing.
 The width is not adjusted after one of the commands to change the
 width of the current window.
 'winwidth' applies to the current window. Use 'winminwidth' to set
 the minimal width for other windows.

<br>

# wrap
### Type
boolean (default on)
### Scope
local to window
### Description
This option changes how text is displayed. It doesn't change the text
 in the buffer, see 'textwidth' for that.
 When on, lines longer than the width of the window will wrap and
 displaying continues on the next line. When off lines will not wrap
 and only part of long lines will be displayed. When the cursor is
 moved to a part that is not shown, the screen will scroll
 horizontally.
 The line will be broken in the middle of a word if necessary. See
 'linebreak' to get the break at a word boundary.
 To make scrolling horizontally a bit more useful, try this:
:set sidescroll=5
:set listchars+=precedes:<,extends:>
 See 'sidescroll', 'listchars' and wrap-off.
 This option can't be set from a modeline when the 'diff' option is
 on.

<br>

# wrapmargin
### Type
number (default 0)
### Scope
local to buffer
### Description
Number of characters from the right window border where wrapping
 starts. When typing text beyond this limit, an <EOL> will be inserted
 and inserting continues on the next line.
 Options that add a margin, such as 'number' and 'foldcolumn', cause
 the text width to be further reduced.
 When 'textwidth' is non-zero, this option is not used.
 See also 'formatoptions' and ins-textwidth.

<br>

# wrapscan
### Type
boolean (default on) E384 E385
### Scope
global
### Description
Searches wrap around the end of the file. Also applies to ]s and
 [s, searching for spelling mistakes.

<br>

# write
### Type
boolean (default on)
### Scope
global
### Description
Allows writing files. When not set, writing a file is not allowed.
 Can be used for a view-only mode, where modifications to the text are
 still allowed. Can be reset with the -m or -M command line
 argument. Filtering text is still possible, even though this requires
 writing a temporary file.

<br>

# writeany
### Type
boolean (default off)
### Scope
global
### Description
Allows writing to any file with no need for "!" override.

<br>

# writebackup
### Type
boolean (default on)
### Scope
global
### Description
Make a backup before overwriting a file. The backup is removed after
 the file was successfully written, unless the 'backup' option is
 also on.
 WARNING: Switching this option off means that when Vim fails to write
 your buffer correctly and then, for whatever reason, Vim exits, you
 lose both the original file and what you were writing. Only reset
 this option if your file system is almost full and it makes the write
 fail (and make sure not to exit Vim until the write was successful).
 See backup-table for another explanation.
 When the 'backupskip' pattern matches, a backup is not made anyway.
 Depending on 'backupcopy' the backup is a new file or the original
 file renamed (and a new file is written).

<br>

# writedelay
### Type
number (default 0)
### Scope
global
### Description
Only takes effect together with 'redrawdebug'.
 The number of milliseconds to wait after each line or each flush