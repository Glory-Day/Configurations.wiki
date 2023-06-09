# tabline
### Type
string (default empty)
### Scope
global
### Description
When non-empty, this option determines the content of the tab pages
 line at the top of the Vim window. When empty Vim will use a default
 tab pages line. See setting-tabline for more info.
 The tab pages line only appears as specified with the 'showtabline'
 option and only when there is no GUI tab line. When 'e' is in
 'guioptions' and the GUI supports a tab line 'guitablabel' is used
 instead. Note that the two tab pages lines are very different.
 The value is evaluated like with 'statusline'. You can use
 tabpagenr(), tabpagewinnr() and tabpagebuflist() to figure out
 the text to be displayed. Use "%1T" for the first label, "%2T" for
 the second one, etc. Use "%X" items for closing labels.
 When changing something that is used in 'tabline' that does not
 trigger it to be updated, use :redrawtabline.
 This option cannot be set in a modeline when 'modelineexpr' is off.
 Keep in mind that only one of the tab pages is the current one, others
 are invisible and you can't jump to their windows.

<br>

# tabpagemax
### Type
number (default 50)
### Scope
global
### Description
Maximum number of tab pages to be opened by the -p command line
 argument or the ":tab all" command. tabpage

<br>

# tabstop
### Type
number (default 8)
### Scope
local to buffer
### Description
Number of spaces that a <Tab> in the file counts for. Also see
 the :retab command, and the 'softtabstop' option.
 Note: Setting 'tabstop' to any other value than 8 can make your file
 appear wrong in many places.
 The value must be more than 0 and less than 10000.
 There are four main ways to use tabs in Vim:
 1. Always keep 'tabstop' at 8, set 'softtabstop' and 'shiftwidth' to 4
 (or 3 or whatever you prefer) and use 'noexpandtab'. Then Vim
 will use a mix of tabs and spaces, but typing <Tab> and <BS> will
 behave like a tab appears every 4 (or 3) characters.
 1. Set 'tabstop' and 'shiftwidth' to whatever you prefer and use
 'expandtab'. This way you will always insert spaces. The
 formatting will never be messed up when 'tabstop' is changed.
 1. Set 'tabstop' and 'shiftwidth' to whatever you prefer and use a
 modeline to set these values when editing the file again. Only
 works when using Vim to edit the file.
 1. Always set 'tabstop' and 'shiftwidth' to the same value, and
 'noexpandtab'. This should then work (for initial indents only)
 for any tabstop setting that people use. It might be nice to have
 tabs after the first non-blank inserted as spaces if you do this
 though. Otherwise aligned comments will be wrong when 'tabstop' is
 changed.
 The value of 'tabstop' will be ignored if 'vartabstop' is set to
 anything other than an empty string.

<br>

# tagbsearch
### Type
boolean (default on)
### Scope
global
### Description
When searching for a tag (e.g., for the :ta command), Vim can either
 use a binary search or a linear search in a tags file. Binary
 searching makes searching for a tag a LOT faster, but a linear search
 will find more tags if the tags file wasn't properly sorted.
 Vim normally assumes that your tags files are sorted, or indicate that
 they are not sorted. Only when this is not the case does the
 'tagbsearch' option need to be switched off.
 When 'tagbsearch' is on, binary searching is first used in the tags
 files. In certain situations, Vim will do a linear search instead for
 certain files, or retry all files with a linear search. When
 'tagbsearch' is off, only a linear search is done.
 Linear searching is done anyway, for one file, when Vim finds a line
 at the start of the file indicating that it's not sorted:
!_TAG_FILE_SORTED 0 /some comment/
 [The whitespace before and after the '0' must be a single <Tab>]
 When a binary search was done and no match was found in any of the
 files listed in 'tags', and case is ignored or a pattern is used
 instead of a normal tag name, a retry is done with a linear search.
 Tags in unsorted tags files, and matches with different case will only
 be found in the retry.
 If a tag file indicates that it is case-fold sorted, the second,
 linear search can be avoided when case is ignored. Use a value of '2'
 in the "!_TAG_FILE_SORTED" line for this. A tag file can be case-fold
 sorted with the -f switch to "sort" in most unices, as in the command:
 "sort -f -o tags tags". For Universal ctags and Exuberant ctags
 version 5.x or higher (at least 5.5) the --sort=foldcase switch can be
 used for this as well. Note that case must be folded to uppercase for
 this to work.
 By default, tag searches are case-sensitive. Case is ignored when
 'ignorecase' is set and 'tagcase' is "followic", or when 'tagcase' is
 "ignore".
 Also when 'tagcase' is "followscs" and 'smartcase' is set, or
 'tagcase' is "smart", and the pattern contains only lowercase
 characters.
 When 'tagbsearch' is off, tags searching is slower when a full match
 exists, but faster when no full match exists. Tags in unsorted tags
 files may only be found with 'tagbsearch' off.
 When the tags file is not sorted, or sorted in a wrong way (not on
 ASCII byte value), 'tagbsearch' should be off, or the line given above
 must be included in the tags file.
 This option doesn't affect commands that find all matching tags (e.g.,
 command-line completion and ":help").

<br>

# tagcase
### Type
string (default "followic")
### Scope
global or local to buffer global-local
### Description
This option specifies how case is handled when searching the tags
 file:
 followic Follow the 'ignorecase' option
 followscs Follow the 'smartcase' and 'ignorecase' options
 ignore Ignore case
 match Match case
 smart Ignore case unless an upper case letter is used

<br>

# tagfunc
### Type
string (default: empty)
### Scope
local to buffer
### Description
 This option specifies a function to be used to perform tag searches.
 The function gets the tag pattern and should return a List of matching
 tags. See tag-function for an explanation of how to write the
 function and an example. The value can be the name of a function, a
 lambda or a Funcref. See option-value-function for more
 information.

<br>

# taglength
### Type
number (default 0)
### Scope
global
### Description
If non-zero, tags are significant up to this number of characters.

<br>

# tagrelative
### Type
boolean (default: on)
### Scope
global
### Description
If on and using a tags file in another directory, file names in that
 tags file are relative to the directory where the tags file is.

<br>

# tags
### Type
string (default "./tags;,tags")
### Scope
global or local to buffer global-local
### Description
Filenames for the tag command, separated by spaces or commas. To
 include a space or comma in a file name, precede it with a backslash
 (see option-backslash about including spaces and backslashes).
 When a file name starts with "./", the '.' is replaced with the path
 of the current file. But only when the 'd' flag is not included in
 'cpoptions'. Environment variables are expanded :set_env. Also see
 tags-option.
 "*", "**" and other wildcards can be used to search for tags files in
 a directory tree. See file-searching. E.g., "/lib/**/tags" will
 find all files named "tags" below "/lib". The filename itself cannot
 contain wildcards, it is used as-is. E.g., "/lib/**/tags?" will find
 files called "tags?".
 The tagfiles() function can be used to get a list of the file names
 actually used.
 The use of :set+= and :set-= is preferred when adding or removing
 file names from the list. This avoids problems when a future version
 uses another default.

<br>

# tagstack
### Type
boolean (default on)
### Scope
global
### Description
When on, the tagstack is used normally. When off, a ":tag" or
 ":tselect" command with an argument will not push the tag onto the
 tagstack. A following ":tag" without an argument, a ":pop" command or
 any other command that uses the tagstack will use the unmodified
 tagstack, but does change the pointer to the active entry.
 Resetting this option is useful when using a ":tag" command in a
 mapping which should not change the tagstack.

<br>

# termbidi
### Type
boolean (default off)
### Scope
global
### Description
The terminal is in charge of Bi-directionality of text (as specified
 by Unicode). The terminal is also expected to do the required shaping
 that some languages (such as Arabic) require.
 Setting this option implies that 'rightleft' will not be set when
 'arabic' is set and the value of 'arabicshape' will be ignored.
 Note that setting 'termbidi' has the immediate effect that
 'arabicshape' is ignored, but 'rightleft' isn't changed automatically.
 For further details see arabic.txt.

<br>

# termguicolors
### Type
boolean (default off)
### Scope
global
### Description
Enables 24-bit RGB color in the TUI. Uses "gui" :highlight
 attributes instead of "cterm" attributes. guifg
 Requires an ISO-8613-3 compatible terminal.

<br>

# termpastefilter
### Type
string (default: "BS,HT,ESC,DEL")
### Scope
global
### Description
A comma-separated list of options for specifying control characters
 to be removed from the text pasted into the terminal window. The
 supported values are:
 BS  Backspace
 HT  TAB
 FF  Form feed
 ESC  Escape
 DEL  DEL
 C0  Other control characters, excluding Line feed and
  Carriage return < ' '
 C1  Control characters 0x80...0x9F

<br>

# textwidth
### Type
number (default 0)
### Scope
local to buffer
### Description
Maximum width of text that is being inserted. A longer line will be
 broken after white space to get this width. A zero value disables
 this.
 When 'textwidth' is zero, 'wrapmargin' may be used. See also
 'formatoptions' and ins-textwidth.
 When 'formatexpr' is set it will be used to break the line.

<br>

# thesaurus
### Type
string (default "")
### Scope
global or local to buffer global-local
### Description
List of file names, separated by commas, that are used to lookup words
 for thesaurus completion commands i_CTRL-X_CTRL-T. See
 compl-thesaurus.
 This option is not used if 'thesaurusfunc' is set, either for the
 buffer or globally.
 To include a comma in a file name precede it with a backslash. Spaces
 after a comma are ignored, otherwise spaces are included in the file
 name. See option-backslash about using backslashes. The use of
 :set+= and :set-= is preferred when adding or removing directories
 from the list. This avoids problems when a future version uses
 another default. Backticks cannot be used in this option for security
 reasons.

<br>

# thesaurusfunc
### Type
string (default: empty)
### Scope
global or local to buffer global-local
### Description
This option specifies a function to be used for thesaurus completion
 with CTRL-X CTRL-T. i_CTRL-X_CTRL-T See compl-thesaurusfunc.
 The value can be the name of a function, a lambda or a Funcref.
 See option-value-function for more information.
 This option cannot be set from a modeline or in the sandbox, for
 security reasons.

<br>

# tildeop
### Type
boolean (default off)
### Scope
global
### Description
When on: The tilde command "~" behaves like an operator.

<br>

# timeout
### Type
boolean (default on)
### Scope
global
### Description
This option and 'timeoutlen' determine the behavior when part of a
 mapped key sequence has been received. For example, if <c-f> is
 pressed and 'timeout' is set, Nvim will wait 'timeoutlen' milliseconds
 for any key that can follow <c-f> in a mapping.

<br>

# ttimeout
### Type
boolean (default on)
### Scope
global
### Description
This option and 'ttimeoutlen' determine the behavior when part of a
 key code sequence has been received by the TUI.
 For example if <Esc> (the \x1b byte) is received and 'ttimeout' is
 set, Nvim waits 'ttimeoutlen' milliseconds for the terminal to
 complete a key code sequence. If no input arrives before the timeout,
 a single <Esc> is assumed. Many TUI cursor key codes start with <Esc>.
 On very slow systems this may fail, causing cursor keys not to work
 sometimes. If you discover this problem you can ":set ttimeoutlen=9999".
 Nvim will wait for the next character to arrive after an <Esc>.

<br>

# timeoutlen
### Type
number (default 1000)
### Scope
global
### Description
Time in milliseconds to wait for a mapped sequence to complete.

<br>

# ttimeoutlen
### Type
number (default 50)
### Scope
global
### Description
Time in milliseconds to wait for a key code sequence to complete. Also
 used for CTRL-\ CTRL-N and CTRL-\ CTRL-G when part of a command has
 been typed.

<br>

# title
### Type
boolean (default off)
### Scope
global
### Description
When on, the title of the window will be set to the value of
 'titlestring' (if it is not empty), or to:
 filename [+=-] (path) - NVIM
 Where:
 filename the name of the file being edited
 - indicates the file cannot be modified, 'ma' off
 + indicates the file was modified
 = indicates the file is read-only
 =+ indicates the file is read-only and modified
 (path) is the path of the file being edited
NVIM the server name v:servername or "NVIM"

<br>

# titlelen
### Type
number (default 85)
### Scope
global
### Description
Gives the percentage of 'columns' to use for the length of the window
 title. When the title is longer, only the end of the path name is
 shown. A '<' character before the path name is used to indicate this.
 Using a percentage makes this adapt to the width of the window. But
 it won't work perfectly, because the actual number of characters
 available also depends on the font used and other things in the title
 bar. When 'titlelen' is zero the full path is used. Otherwise,
 values from 1 to 30000 percent can be used.
 'titlelen' is also used for the 'titlestring' option.

<br>

# titleold
### Type
string (default "")
### Scope
global
### Description
If not empty, this option will be used to set the window title when
 exiting. Only if 'title' is enabled.
 This option cannot be set from a modeline or in the sandbox, for
 security reasons.

<br>

# titlestring
### Type
string (default "")
### Scope
global
### Description
When this option is not empty, it will be used for the title of the
 window. This happens only when the 'title' option is on.
 When this option contains printf-style '%' items, they will be
 expanded according to the rules used for 'statusline'.
 This option cannot be set in a modeline when 'modelineexpr' is off.
 Example:
:auto BufEnter * let &titlestring = hostname() .. "/" .. expand("%:p")
:set title titlestring=%<%F%=%l/%L-%P titlelen=70
 The value of 'titlelen' is used to align items in the middle or right
 of the available space.
 Some people prefer to have the file name first:
:set titlestring=%t%(\ %M%)%(\ (%{expand(\"%:~:.:h\")})%)%(\ %a%)
 Note the use of "%{ }" and an expression to get the path of the file,
 without the file name. The "%( %)" constructs are used to add a
 separating space only when needed.
 NOTE: Use of special characters in 'titlestring' may cause the display
 to be garbled (e.g., when it contains a CR or NL character).