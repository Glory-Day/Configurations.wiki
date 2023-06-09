# scroll
### Type
number (default: half the window height)
### Scope
local to window
### Description
Number of lines to scroll with CTRL-U and CTRL-D commands. Will be
 set to half the number of lines in the window when the window size
 changes. This may happen when enabling the status-line or
 'tabline' option after setting the 'scroll' option.
 If you give a count to the CTRL-U or CTRL-D command it will
 be used as the new value for 'scroll'. Reset to half the window
 height with ":set scroll=0".

<br>

# scrollback
### Type
number (default: 10000)
### Scope
local to buffer
### Description
Maximum number of lines kept beyond the visible screen. Lines at the
 top are deleted if new lines exceed this limit.
 Minimum is 1, maximum is 100000.
 Only in terminal buffers.
 Note: Lines that are not visible and kept in scrollback are not
 reflown when the terminal buffer is resized horizontally.

<br>

# scrollbind
### Type
boolean (default off)
### Scope
local to window
### Description
See also scroll-binding. When this option is set, the current
 window scrolls as other scrollbind windows (windows that also have
 this option set) scroll. This option is useful for viewing the
 differences between two versions of a file, see 'diff'.
 See 'scrollopt' for options that determine how this option should be
 interpreted.
 This option is mostly reset when splitting a window to edit another
 file. This means that ":split | edit file" results in two windows
 with scroll-binding, but ":split file" does not.

<br>

# scrolljump
### Type
number (default 1)
### Scope
global
### Description
Minimal number of lines to scroll when the cursor gets off the
 screen (e.g., with "j"). Not used for scroll commands (e.g., CTRL-E,
 CTRL-D). Useful if your terminal scrolls very slowly.
 When set to a negative number from -1 to -100 this is used as the
 percentage of the window height. Thus -50 scrolls half the window
 height.

<br>

# scrolloff
### Type
number (default 0)
### Scope
global or local to window global-local
### Description
Minimal number of screen lines to keep above and below the cursor.
 This will make some context visible around where you are working. If
 you set it to a very large value (999) the cursor line will always be
 in the middle of the window (except at the start or end of the file or
 when long lines wrap).
 After using the local value, go back the global value with one of
 these two:
setlocal scrolloff<
setlocal scrolloff=-1
 For scrolling horizontally see 'sidescrolloff'.
 'scrollopt' 'sbo'
'scrollopt' 'sbo' string (default "ver,jump")
 global
 This is a comma-separated list of words that specifies how
 'scrollbind' windows should behave. 'sbo' stands for ScrollBind
 Options.
 The following words are available:
  ver Bind vertical scrolling for 'scrollbind' windows
  hor Bind horizontal scrolling for 'scrollbind' windows
  jump Applies to the offset between two windows for vertical
 scrolling. This offset is the difference in the first
 displayed line of the bound windows. When moving
 around in a window, another 'scrollbind' window may
 reach a position before the start or after the end of
 the buffer. The offset is not changed though, when
 moving back the 'scrollbind' window will try to scroll
 to the desired position when possible.
 When now making that window the current one, two
 things can be done with the relative offset:
 1. When "jump" is not included, the relative offset is
 adjusted for the scroll position in the new current
 window. When going back to the other window, the
 new relative offset will be used.
 1. When "jump" is included, the other windows are
 scrolled to keep the same relative offset. When
 going back to the other window, it still uses the
 same relative offset.
 Also see scroll-binding.
 When 'diff' mode is active there always is vertical scroll binding,
 even when "ver" isn't there.

<br>

# sections
### Type
string (default "SHNHH HUnhsh")
### Scope
global
### Description
Specifies the nroff macros that separate sections. These are pairs of
 two letters (See object-motions). The default makes a section start
 at the nroff macros ".SH", ".NH", ".H", ".HU", ".nh" and ".sh".

<br>

# selection
### Type
string (default "inclusive")
### Scope
global
### Description
This option defines the behavior of the selection. It is only used
 in Visual and Select mode.
 Possible values:
 value past line  inclusive
 old no yes
 inclusive yes yes
 exclusive yes no
 "past line" means that the cursor is allowed to be positioned one
 character past the line.
 "inclusive" means that the last character of the selection is included
 in an operation. For example, when "x" is used to delete the
 selection.
 When "old" is used and 'virtualedit' allows the cursor to move past
 the end of line the line break still isn't included.
 Note that when "exclusive" is used and selecting from the end
 backwards, you cannot include the last character of a line, when
 starting in Normal mode and 'virtualedit' empty.

<br>

# selectmode
### Type
string (default "")
### Scope
global
### Description
This is a comma-separated list of words, which specifies when to start
 Select mode instead of Visual mode, when a selection is started.
 Possible values:
 mouse when using the mouse
 key when using shifted special keys
 cmd when using "v", "V" or CTRL-V
 See Select-mode.

<br>

# sessionoptions
### Type
string (default: "blank,buffers,curdir,folds,
  help,tabpages,winsize,terminal")
### Scope
global
### Description
Changes the effect of the :mksession command. It is a comma-
 separated list of words. Each word enables saving and restoring
 something:
 word save and restore
 blank empty windows
 buffers hidden and unloaded buffers, not just those in windows
 curdir the current directory
 folds manually created folds, opened/closed folds and local
 fold options
 globals global variables that start with an uppercase letter
 and contain at least one lowercase letter. Only
 String and Number types are stored.
 help the help window
 localoptions options and mappings local to a window or buffer (not
 global values for local options)
 options all options and mappings (also global values for local
 options)
 skiprtp exclude 'runtimepath' and 'packpath' from the options
 resize size of the Vim window: 'lines' and 'columns'
 sesdir the directory in which the session file is located
 will become the current directory (useful with
 projects accessed over a network from different
 systems)
 tabpages all tab pages; without this only the current tab page
 is restored, so that you can make a session for each
 tab page separately
 terminal include terminal windows where the command can be
 restored
 winpos position of the whole Vim window
 winsize window sizes
 slash deprecated Always enabled. Uses "/" in filenames.
 unix deprecated Always enabled. Uses "\n" line endings.
 Don't include both "curdir" and "sesdir". When neither is included
 filenames are stored as absolute paths.
 If you leave out "options" many things won't work well after restoring
 the session.

<br>

# shada
### Type
string (default for
 Win32: !,'100,<50,s10,h,rA:,rB:
 others: !,'100,<50,s10,h)
### Scope
global
### Description
When non-empty, the shada file is read upon startup and written
 when exiting Vim (see shada-file). The string should be a comma-
 separated list of parameters, each consisting of a single character
 identifying the particular parameter, followed by a number or string
 which specifies the value of that parameter. If a particular
 character is left out, then the default value is used for that
 parameter. The following is a list of the identifying characters and
 the effect of their value.
 CHAR VALUE
 shada-!
 ! When included, save and restore global variables that start
 with an uppercase letter, and don't contain a lowercase
 letter. Thus "KEEPTHIS and "K_L_M" are stored, but "KeepThis"
 and "_K_L_M" are not. Nested List and Dict items may not be
 read back correctly, you end up with an empty item.
 shada-quote
 " Maximum number of lines saved for each register. Old name of
 the '<' item, with the disadvantage that you need to put a
 backslash before the ", otherwise it will be recognized as the
 start of a comment!
 shada-%
 % When included, save and restore the buffer list. If Vim is
 started with a file name argument, the buffer list is not
 restored. If Vim is started without a file name argument, the
 buffer list is restored from the shada file. Quickfix
 ('buftype'), unlisted ('buflisted'), unnamed and buffers on
 removable media (shada-r) are not saved.
 When followed by a number, the number specifies the maximum
 number of buffers that are stored. Without a number all
 buffers are stored.
 shada-'
 ' Maximum number of previously edited files for which the marks
 are remembered. This parameter must always be included when
 'shada' is non-empty.
 Including this item also means that the jumplist and the
 changelist are stored in the shada file.
 shada-/
 / Maximum number of items in the search pattern history to be
 saved. If non-zero, then the previous search and substitute
 patterns are also saved. When not included, the value of
 'history' is used.
 shada-:
 : Maximum number of items in the command-line history to be
 saved. When not included, the value of 'history' is used.
 shada-<
 < Maximum number of lines saved for each register. If zero then
 registers are not saved. When not included, all lines are
 saved. '"' is the old name for this item.
 Also see the 's' item below: limit specified in KiB.
 shada-@
 @ Maximum number of items in the input-line history to be
 saved. When not included, the value of 'history' is used.
 shada-c
 c Dummy option, kept for compatibility reasons. Has no actual
 effect: ShaDa always uses UTF-8 and 'encoding' value is fixed
 to UTF-8 as well.
 shada-f
 f Whether file marks need to be stored. If zero, file marks ('0
 to '9, 'A to 'Z) are not stored. When not present or when
 non-zero, they are all stored. '0 is used for the current
 cursor position (when exiting or when doing :wshada).
 shada-h
 h Disable the effect of 'hlsearch' when loading the shada
 file. When not included, it depends on whether ":nohlsearch"
 has been used since the last search command.
 shada-n
 n Name of the shada file. The name must immediately follow
 the 'n'. Must be at the end of the option! If the
 'shadafile' option is set, that file name overrides the one
 given here with 'shada'. Environment variables are
 expanded when opening the file, not when setting the option.
 shada-r
 r Removable media. The argument is a string (up to the next
 ','). This parameter can be given several times. Each
 specifies the start of a path for which no marks will be
 stored. This is to avoid removable media. For Windows you
 could use "ra:,rb:". You can also use it for temp files,
 e.g., for Unix: "r/tmp". Case is ignored.
 shada-s
 s Maximum size of an item contents in KiB. If zero then nothing
 is saved. Unlike Vim this applies to all items, except for
 the buffer list and header. Full item size is off by three
 unsigned integers: with s10 maximum item size may be 1 byte
 (type: 7-bit integer) + 9 bytes (timestamp: up to 64-bit
 integer) + 3 bytes (item size: up to 16-bit integer because
 2^8 < 10240 < 2^16) + 10240 bytes (requested maximum item
 contents size) = 10253 bytes.
 Example:
:set shada='50,<1000,s100,:0,n~/nvim/shada
 '50 Marks will be remembered for the last 50 files you
 edited.
 <1000 Contents of registers (up to 1000 lines each) will be
 remembered.
 s100 Items with contents occupying more then 100 KiB are
 skipped.
 :0 Command-line history will not be saved.
 n~/nvim/shada The name of the file to use is "~/nvim/shada".
 no / Since '/' is not specified, the default will be used,
 that is, save all of the search history, and also the
 previous search and substitute patterns.
 no % The buffer list will not be saved nor read back.
 no h 'hlsearch' highlighting will be restored.
 When setting 'shada' from an empty value you can use :rshada to
 load the contents of the file, this is not done automatically.
 This option cannot be set from a modeline or in the sandbox, for
 security reasons.

<br>

# shadafile
### Type
string (default: "")
### Scope
global
### Description
 When non-empty, overrides the file name used for shada (viminfo).
 When equal to "NONE" no shada file will be read or written.
 This option can be set with the -i command line flag. The --clean
 command line flag sets it to "NONE".
 This option cannot be set from a modeline or in the sandbox, for
 security reasons.

<br>

# shell
### Type
string (default $SHELL or "sh", Win32: "cmd.exe")
### Scope
global
### Description
Name of the shell to use for ! and :! commands. When changing the
 value also check these options: 'shellpipe', 'shellslash'
 'shellredir', 'shellquote', 'shellxquote' and 'shellcmdflag'.
 It is allowed to give an argument to the command, e.g. "csh -f".
 See option-backslash about including spaces and backslashes.
 Environment variables are expanded :set_env.
 If the name of the shell contains a space, you need to enclose it in
 quotes. Example with quotes:
:set shell=\"c:\program\ files\unix\sh.exe\"\ -f
 Note the backslash before each quote (to avoid starting a comment) and
 each space (to avoid ending the option value), so better use :let-&
 like this:
:let &shell='"C:\Program Files\unix\sh.exe" -f'
 Also note that the "-f" is not inside the quotes, because it is not
 part of the command name.
 shell-unquoting
 Rules regarding quotes:
 1. Option is split on space and tab characters that are not inside
 quotes: "abc def" runs shell named "abc" with additional argument
 "def", '"abc def"' runs shell named "abc def" with no additional
 arguments (here and below: additional means “additional to
 'shellcmdflag'”).
 1. Quotes in option may be present in any position and any number:
 '"abc"', '"a"bc', 'a"b"c', 'ab"c"' and '"a"b"c"' are all equivalent
 to just "abc".
 1. Inside quotes backslash preceding backslash means one backslash.
 Backslash preceding quote means one quote. Backslash preceding
 anything else means backslash and next character literally:
 '"a\\b"' is the same as "a\b", '"a\\"b"' runs shell named literally
 'a"b', '"a\b"' is the same as "a\b" again.
 1. Outside of quotes backslash always means itself, it cannot be used
 to escape quote: 'a\"b"' is the same as "a\b".
 Note that such processing is done after :set did its own round of
 unescaping, so to keep yourself sane use :let-& like shown above.
 shell-powershell
 To use PowerShell:
let &shell = executable('pwsh') ? 'pwsh' : 'powershell'
let &shellcmdflag = '-NoLogo -ExecutionPolicy RemoteSigned -Command [Console]::InputEncoding=[Console]::OutputEncoding=[System.Text.UTF8Encoding]::new();$PSDefaultParameterValues[''Out-File:Encoding'']=''utf8'';Remove-Alias -Force -ErrorAction SilentlyContinue tee;'
let &shellredir = '2>&1 | %%{ "$_" } | Out-File %s; exit $LastExitCode'
let &shellpipe = '2>&1 | %%{ "$_" } | tee %s; exit $LastExitCode'
set shellquote= shellxquote=
 This option cannot be set from a modeline or in the sandbox, for
 security reasons.

<br>

# shellcmdflag
### Type
string (default: "-c"; Windows: "/s /c")
### Scope
global
### Description
Flag passed to the shell to execute "!" and ":!" commands; e.g.,
 bash.exe -c ls or cmd.exe /s /c "dir". For MS-Windows, the
 default is set according to the value of 'shell', to reduce the need
 to set this option by the user.
 On Unix it can have more than one flag. Each white space separated
 part is passed as an argument to the shell command.
 See option-backslash about including spaces and backslashes.
 See shell-unquoting which talks about separating this option into
 multiple arguments.
 This option cannot be set from a modeline or in the sandbox, for
 security reasons.

<br>

# shellpipe
### Type
string (default ">", "| tee", "|& tee" or "2>&1| tee")
### Scope
global
### Description
String to be used to put the output of the ":make" command in the
 error file. See also :make_makeprg. See option-backslash about
 including spaces and backslashes.
 The name of the temporary file can be represented by "%s" if necessary
 (the file name is appended automatically if no %s appears in the value
 of this option).
 For MS-Windows the default is "2>&1| tee". The stdout and stderr are
 saved in a file and echoed to the screen.
 For Unix the default is "| tee". The stdout of the compiler is saved
 in a file and echoed to the screen. If the 'shell' option is "csh" or
 "tcsh" after initializations, the default becomes "|& tee". If the
 'shell' option is "sh", "ksh", "mksh", "pdksh", "zsh", "zsh-beta",
 "bash", "fish", "ash" or "dash" the default becomes "2>&1| tee". This
 means that stderr is also included. Before using the 'shell' option a
 path is removed, thus "/bin/sh" uses "sh".
 The initialization of this option is done after reading the vimrc
 and the other initializations, so that when the 'shell' option is set
 there, the 'shellpipe' option changes automatically, unless it was
 explicitly set before.
 When 'shellpipe' is set to an empty string, no redirection of the
 ":make" output will be done. This is useful if you use a 'makeprg'
 that writes to 'makeef' by itself. If you want no piping, but do
 want to include the 'makeef', set 'shellpipe' to a single space.
 Don't forget to precede the space with a backslash: ":set sp=\ ".
 In the future pipes may be used for filtering and this option will
 become obsolete (at least for Unix).
 This option cannot be set from a modeline or in the sandbox, for
 security reasons.

<br>

# shellquote
### Type
string (default: ""; Windows, when 'shell'
 contains "sh" somewhere: "\"")
### Scope
global
### Description
Quoting character(s), put around the command passed to the shell, for
 the "!" and ":!" commands. The redirection is kept outside of the
 quoting. See 'shellxquote' to include the redirection. It's
 probably not useful to set both options.
 This is an empty string by default. Only known to be useful for
 third-party shells on Windows systems, such as the MKS Korn Shell
 or bash, where it should be "\"". The default is adjusted according
 the value of 'shell', to reduce the need to set this option by the
 user.
 This option cannot be set from a modeline or in the sandbox, for
 security reasons.

<br>

# shellredir
### Type
string (default ">", ">&" or ">%s 2>&1")
### Scope
global
### Description
String to be used to put the output of a filter command in a temporary
 file. See also :!. See option-backslash about including spaces
 and backslashes.
 The name of the temporary file can be represented by "%s" if necessary
 (the file name is appended automatically if no %s appears in the value
 of this option).
 The default is ">". For Unix, if the 'shell' option is "csh" or
 "tcsh" during initializations, the default becomes ">&". If the
 'shell' option is "sh", "ksh", "mksh", "pdksh", "zsh", "zsh-beta",
 "bash" or "fish", the default becomes ">%s 2>&1". This means that
 stderr is also included. For Win32, the Unix checks are done and
 additionally "cmd" is checked for, which makes the default ">%s 2>&1".
 Also, the same names with ".exe" appended are checked for.
 The initialization of this option is done after reading the vimrc
 and the other initializations, so that when the 'shell' option is set
 there, the 'shellredir' option changes automatically unless it was
 explicitly set before.
 In the future pipes may be used for filtering and this option will
 become obsolete (at least for Unix).
 This option cannot be set from a modeline or in the sandbox, for
 security reasons.

<br>

# shellslash
### Type
boolean (default off)
### Scope
global
 {only for MS-Windows}
### Description
When set, a forward slash is used when expanding file names. This is
 useful when a Unix-like shell is used instead of cmd.exe. Backward
 slashes can still be typed, but they are changed to forward slashes by
 Vim.
 Note that setting or resetting this option has no effect for some
 existing file names, thus this option needs to be set before opening
 any file for best results. This might change in the future.
 'shellslash' only works when a backslash can be used as a path
 separator. To test if this is so use:
if exists('+shellslash')
 Also see 'completeslash'.

<br>

# shelltemp
### Type
boolean (default on)
### Scope
global
### Description
When on, use temp files for shell commands. When off use a pipe.
 When using a pipe is not possible temp files are used anyway.
 The advantage of using a pipe is that nobody can read the temp file
 and the 'shell' command does not need to support redirection.
 The advantage of using a temp file is that the file type and encoding
 can be detected.
 The FilterReadPre, FilterReadPost and FilterWritePre,
 FilterWritePost autocommands event are not triggered when
 'shelltemp' is off.
 system() does not respect this option, it always uses pipes.

<br>

# shellxescape
### Type
string (default: "")
### Scope
global
### Description
When 'shellxquote' is set to "(" then the characters listed in this
 option will be escaped with a '^' character. This makes it possible
 to execute most external commands with cmd.exe.

<br>

# shellxquote
### Type
string (default: "", Windows: "\"")
### Scope
global
### Description
Quoting character(s), put around the command passed to the shell, for
 the "!" and ":!" commands. Includes the redirection. See
 'shellquote' to exclude the redirection. It's probably not useful
 to set both options.
 When the value is '(' then ')' is appended. When the value is '"('
 then ')"' is appended.
 When the value is '(' then also see 'shellxescape'.
 This option cannot be set from a modeline or in the sandbox, for
 security reasons.

<br>

# shiftround
### Type
boolean (default off)
### Scope
global
### Description
Round indent to multiple of 'shiftwidth'. Applies to > and <
 commands. CTRL-T and CTRL-D in Insert mode always round the indent to
 a multiple of 'shiftwidth' (this is Vi compatible).

<br>

# shiftwidth
### Type
number (default 8)
### Scope
local to buffer
### Description
Number of spaces to use for each step of (auto)indent. Used for
 'cindent', >>, <<, etc.
 When zero the 'ts' value will be used. Use the shiftwidth()
 function to get the effective shiftwidth value.

<br>

# shortmess
### Type
string (default "filnxtToOCF")
### Scope
global
### Description
This option helps to avoid all the hit-enter prompts caused by file
 messages, for example with CTRL-G, and to avoid some other messages.
 It is a list of flags:
 flag meaning when present
 f use "(3 of 5)" instead of "(file 3 of 5)" shm-f
 i use "[noeol]" instead of "[Incomplete last line]" shm-i
 l use "999L, 888B" instead of "999 lines, 888 bytes" shm-l
 m use "[+]" instead of "[Modified]" shm-m
 n use "[New]" instead of "[New File]" shm-n
 r use "[RO]" instead of "[readonly]" shm-r
 w use "[w]" instead of "written" for file write message shm-w
 and "[a]" instead of "appended" for ':w >> file' command
 x use "[dos]" instead of "[dos format]", "[unix]" shm-x
 instead of "[unix format]" and "[mac]" instead of "[mac
 format]"
 a all of the above abbreviations shm-a
 o overwrite message for writing a file with subsequent shm-o
 message for reading a file (useful for ":wn" or when
 'autowrite' on)
 O message for reading a file overwrites any previous shm-O
 message; also for quickfix message (e.g., ":cn")
 s don't give "search hit BOTTOM, continuing at TOP" or shm-s
 "search hit TOP, continuing at BOTTOM" messages; when using
 the search count do not show "W" after the count message (see
 S below)
 t truncate file message at the start if it is too long shm-t
 to fit on the command-line, "<" will appear in the left most
 column; ignored in Ex mode
 T truncate other messages in the middle if they are too shm-T
 long to fit on the command line; "..." will appear in the
 middle; ignored in Ex mode
 W don't give "written" or "[w]" when writing a file shm-W
 A don't give the "ATTENTION" message when an existing shm-A
 swap file is found
 I don't give the intro message when starting Vim, shm-I
 see :intro
 c don't give ins-completion-menu messages; for shm-c
 example, "-- XXX completion (YYY)", "match 1 of 2", "The only
 match", "Pattern not found", "Back at original", etc.
 C don't give messages while scanning for ins-completion shm-C
 items, for instance "scanning tags"
 q use "recording" instead of "recording @a" shm-q
 F don't give the file info when editing a file, like shm-F
 :silent was used for the command
 S do not show search count message when searching, e.g. shm-S
 "[1/5]"
 This gives you the opportunity to avoid that a change between buffers
 requires you to hit <Enter>, but still gives as useful a message as
 possible for the space available. To get the whole message that you
 would have got with 'shm' empty, use ":file!"
 Useful values:
  shm= No abbreviation of message.
  shm=a Abbreviation, but no loss of information.
  shm=at Abbreviation, and truncate message when necessary.

<br>

# showbreak
### Type
string (default "")
### Scope
global or local to window global-local
### Description
String to put at the start of lines that have been wrapped. Useful
 values are "> " or "+++ ":
:set showbreak=>\
 Note the backslash to escape the trailing space. It's easier like
 this:
:let &showbreak = '+++ '
 Only printable single-cell characters are allowed, excluding <Tab> and
 comma (in a future version the comma might be used to separate the
 part that is shown at the end and at the start of a line).
 The hl-NonText highlight group determines the highlighting.
 Note that tabs after the showbreak will be displayed differently.
 If you want the 'showbreak' to appear in between line numbers, add the
 "n" flag to 'cpoptions'.
 A window-local value overrules a global value. If the global value is
 set and you want no value in the current window use NONE:
:setlocal showbreak=NONE

<br>

# showcmd
### Type
boolean (default: on)
### Scope
global
### Description
Show (partial) command in the last line of the screen. Set this
 option off if your terminal is slow.
 In Visual mode the size of the selected area is shown:
When selecting characters within a line, the number of characters. If the number of bytes is different it is also displayed: "2-6" means two characters and six bytes.
When selecting more than one line, the number of lines.
When selecting a block, the size in screen characters: {lines}x{columns}. This information can be displayed in an alternative location using the 'showcmdloc' option, useful when 'cmdheight' is 0.

<br>

# showcmdloc
### Type
string (default "last")
### Scope
global
### Description
This option can be used to display the (partially) entered command in
 another location. Possible values are:
 last Last line of the screen (default).
 statusline Status line of the current window.
 tabline First line of the screen if 'showtabline' is enabled.
 Setting this option to "statusline" or "tabline" means that these will
 be redrawn whenever the command changes, which can be on every key
 pressed.
 The %S 'statusline' item can be used in 'statusline' or 'tabline' to
 place the text. Without a custom 'statusline' or 'tabline' it will be
 displayed in a convenient location.

<br>

# showfulltag
### Type
boolean (default off)
### Scope
global
### Description
When completing a word in insert mode (see ins-completion) from the
 tags file, show both the tag name and a tidied-up form of the search
 pattern (if there is one) as possible matches. Thus, if you have
 matched a C function, you can see a template for what arguments are
 required (coding style permitting).
 Note that this doesn't work well together with having "longest" in
 'completeopt', because the completion from the search pattern may not
 match the typed text.

<br>

# showmatch
### Type
boolean (default off)
### Scope
global
### Description
When a bracket is inserted, briefly jump to the matching one. The
 jump is only done if the match can be seen on the screen. The time to
 show the match can be set with 'matchtime'.
 A Beep is given if there is no match (no matter if the match can be
 seen or not).
 When the 'm' flag is not included in 'cpoptions', typing a character
 will immediately move the cursor back to where it belongs.
 See the "sm" field in 'guicursor' for setting the cursor shape and
 blinking when showing the match.
 The 'matchpairs' option can be used to specify the characters to show
 matches for. 'rightleft' and 'revins' are used to look for opposite
 matches.
 Also see the matchparen plugin for highlighting the match when moving
 around pi_paren.txt.
 Note: Use of the short form is rated PG.

<br>

# showmode
### Type
boolean (default: on)
### Scope
global
### Description
If in Insert, Replace or Visual mode put a message on the last line.
 The hl-ModeMsg highlight group determines the highlighting.
 The option has no effect when 'cmdheight' is zero.

<br>

# showtabline
### Type
number (default 1)
### Scope
global
### Description
The value of this option specifies when the line with tab page labels
 will be displayed:
 0: never
 1: only if there are at least two tab pages
 2: always
 This is both for the GUI and non-GUI implementation of the tab pages
 line.
 See tab-page for more information about tab pages.

<br>

# sidescroll
### Type
number (default 1)
### Scope
global
### Description
The minimal number of columns to scroll horizontally. Used only when
 the 'wrap' option is off and the cursor is moved off of the screen.
 When it is zero the cursor will be put in the middle of the screen.
 When using a slow terminal set it to a large number or 0. Not used
 for "zh" and "zl" commands.

<br>

# sidescrolloff
### Type
number (default 0)
### Scope
global or local to window global-local
### Description
The minimal number of screen columns to keep to the left and to the
 right of the cursor if 'nowrap' is set. Setting this option to a
 value greater than 0 while having 'sidescroll' also at a non-zero
 value makes some context visible in the line you are scrolling in
 horizontally (except at beginning of the line). Setting this option
 to a large value (like 999) has the effect of keeping the cursor
 horizontally centered in the window, as long as one does not come too
 close to the beginning of the line.
 After using the local value, go back the global value with one of
 these two:
setlocal sidescrolloff<
setlocal sidescrolloff=-1
 Example: Try this together with 'sidescroll' and 'listchars' as
 in the following example to never allow the cursor to move
 onto the "extends" character:
:set nowrap sidescroll=1 listchars=extends:>,precedes:<
:set sidescrolloff=1

<br>

# signcolumn
### Type
string (default "auto")
### Scope
local to window
### Description
When and how to draw the signcolumn. Valid values are:
 "auto" only when there is a sign to display
 "auto:[1-9]" resize to accommodate multiple signs up to the
  given number (maximum 9), e.g. "auto:4"
 "auto:[1-8]-[2-9]"
  resize to accommodate multiple signs up to the
 given maximum number (maximum 9) while keeping
 at least the given minimum (maximum 8) fixed
 space. The minimum number should always be less
 than the maximum number, e.g. "auto:2-5"
 "no" never
 "yes" always
 "yes:[1-9]" always, with fixed space for signs up to the given
  number (maximum 9), e.g. "yes:3"
 "number" display signs in the 'number' column. If the number
 column is not present, then behaves like "auto".
 Note regarding "orphaned signs": with signcolumn numbers higher than
 1, deleting lines will also remove the associated signs automatically,
 in contrast to the default Vim behavior of keeping and grouping them.
 This is done in order for the signcolumn appearance not appear weird
 during line deletion.

<br>

# smartcase
### Type
boolean (default off)
### Scope
global
### Description
Override the 'ignorecase' option if the search pattern contains upper
 case characters. Only used when the search pattern is typed and
 'ignorecase' option is on. Used for the commands "/", "?", "n", "N",
 ":g" and ":s". Not used for "*", "#", "gd", tag search, etc. After
 "*" and "#" you can make 'smartcase' used by doing a "/" command,
 recalling the search pattern from history and hitting <Enter>.

<br>

# smartindent
### Type
boolean (default off)
### Scope
local to buffer
### Description
Do smart autoindenting when starting a new line. Works for C-like
 programs, but can also be used for other languages. 'cindent' does
 something like this, works better in most cases, but is more strict,
 see C-indenting. When 'cindent' is on or 'indentexpr' is set,
 setting 'si' has no effect. 'indentexpr' is a more advanced
 alternative.
 Normally 'autoindent' should also be on when using 'smartindent'.
 An indent is automatically inserted:
After a line ending in "{".
After a line starting with a keyword from 'cinwords'.
Before a line starting with "}" (only with the "O" command). When typing '}' as the first character in a new line, that line is given the same indent as the matching "{". When typing '#' as the first character in a new line, the indent for that line is removed, the '#' is put in the first column. The indent is restored for the next line. If you don't want this, use this mapping: ":inoremap # X^H#", where ^H is entered with CTRL-V CTRL-H. When using the ">>" command, lines starting with '#' are not shifted right.

<br>

# smarttab
### Type
boolean (default on)
### Scope
global
### Description
When on, a <Tab> in front of a line inserts blanks according to
 'shiftwidth'. 'tabstop' or 'softtabstop' is used in other places. A
 <BS> will delete a 'shiftwidth' worth of space at the start of the
 line.
 When off, a <Tab> always inserts blanks according to 'tabstop' or
 'softtabstop'. 'shiftwidth' is only used for shifting text left or
 right shift-left-right.
 What gets inserted (a <Tab> or spaces) depends on the 'expandtab'
 option. Also see ins-expandtab. When 'expandtab' is not set, the
 number of spaces is minimized by using <Tab>s.

<br>

# smoothscroll
### Type
boolean (default off)
### Scope
local to window
### Description
Scrolling works with screen lines. When 'wrap' is set and the first
 line in the window wraps part of it may not be visible, as if it is
 above the window. "<<<" is displayed at the start of the first line,
 highlighted with hl-NonText.
 NOTE: only partly implemented, currently works with CTRL-E, CTRL-Y
 and scrolling with the mouse.

<br>

# softtabstop
### Type
number (default 0)
### Scope
local to buffer
### Description
Number of spaces that a <Tab> counts for while performing editing
 operations, like inserting a <Tab> or using <BS>. It "feels" like
 <Tab>s are being inserted, while in fact a mix of spaces and <Tab>s is
 used. This is useful to keep the 'ts' setting at its standard value
 of 8, while being able to edit like it is set to 'sts'. However,
 commands like "x" still work on the actual characters.
 When 'sts' is zero, this feature is off.
 When 'sts' is negative, the value of 'shiftwidth' is used.
 See also ins-expandtab. When 'expandtab' is not set, the number of
 spaces is minimized by using <Tab>s.
 The 'L' flag in 'cpoptions' changes how tabs are used when 'list' is
 set.
 The value of 'softtabstop' will be ignored if 'varsofttabstop' is set
 to anything other than an empty string.

<br>

# spell
### Type
boolean (default off)
### Scope
local to window
### Description
When on spell checking will be done. See spell.
 The languages are specified with 'spelllang'.

<br>

# spellcapcheck
### Type
string (default "[.?!]\_[\])'" \t]\+")
### Scope
local to buffer
### Description
Pattern to locate the end of a sentence. The following word will be
 checked to start with a capital letter. If not then it is highlighted
 with SpellCap hl-SpellCap (unless the word is also badly spelled).
 When this check is not wanted make this option empty.
 Only used when 'spell' is set.
 Be careful with special characters, see option-backslash about
 including spaces and backslashes.
 To set this option automatically depending on the language, see
 set-spc-auto.

<br>

# spellfile
### Type
string (default empty)
### Scope
local to buffer
### Description
Name of the word list file where words are added for the zg and zw
 commands. It must end in ".{encoding}.add". You need to include the
 path, otherwise the file is placed in the current directory.
 The path may include characters from 'isfname', space, comma and '@'.
 E765
 It may also be a comma-separated list of names. A count before the
 zg and zw commands can be used to access each. This allows using
 a personal word list file and a project word list file.
 When a word is added while this option is empty Vim will set it for
 you: Using the first directory in 'runtimepath' that is writable. If
 there is no "spell" directory yet it will be created. For the file
 name the first language name that appears in 'spelllang' is used,
 ignoring the region.
 The resulting ".spl" file will be used for spell checking, it does not
 have to appear in 'spelllang'.
 Normally one file is used for all regions, but you can add the region
 name if you want to. However, it will then only be used when
 'spellfile' is set to it, for entries in 'spelllang' only files
 without region name will be found.
 This option cannot be set from a modeline or in the sandbox, for
 security reasons.

<br>

# spelllang
### Type
string (default "en")
### Scope
local to buffer
### Description
A comma-separated list of word list names. When the 'spell' option is
 on spellchecking will be done for these languages. Example:
set spelllang=en_us,nl,medical
 This means US English, Dutch and medical words are recognized. Words
 that are not recognized will be highlighted.
 The word list name must consist of alphanumeric characters, a dash or
 an underscore. It should not include a comma or dot. Using a dash is
 recommended to separate the two letter language name from a
 specification. Thus "en-rare" is used for rare English words.
 A region name must come last and have the form "_xx", where "xx" is
 the two-letter, lower case region name. You can use more than one
 region by listing them: "en_us,en_ca" supports both US and Canadian
 English, but not words specific for Australia, New Zealand or Great
 Britain. (Note: currently en_au and en_nz dictionaries are older than
 en_ca, en_gb and en_us).
 If the name "cjk" is included East Asian characters are excluded from
 spell checking. This is useful when editing text that also has Asian
 words.
 Note that the "medical" dictionary does not exist, it is just an
 example of a longer name.
 E757
 As a special case the name of a .spl file can be given as-is. The
 first "_xx" in the name is removed and used as the region name
 (_xx is an underscore, two letters and followed by a non-letter).
 This is mainly for testing purposes. You must make sure the correct
 encoding is used, Vim doesn't check it.
 How the related spell files are found is explained here: spell-load.
 If the spellfile.vim plugin is active and you use a language name
 for which Vim cannot find the .spl file in 'runtimepath' the plugin
 will ask you if you want to download the file.
 After this option has been set successfully, Vim will source the files
 "spell/LANG.vim" in 'runtimepath'. "LANG" is the value of 'spelllang'
 up to the first character that is not an ASCII letter or number and
 not a dash. Also see set-spc-auto.

<br>

# spelloptions
### Type
string (default "")
### Scope
local to buffer
### Description
A comma-separated list of options for spell checking:
 camel When a word is CamelCased, assume "Cased" is a
 separate word: every upper-case character in a word
 that comes after a lower case character indicates the
 start of a new word.
 noplainbuffer Only spellcheck a buffer when 'syntax' is enabled,
 or when extmarks are set within the buffer. Only
 designated regions of the buffer are spellchecked in
 this case.

<br>

# spellsuggest
### Type
string (default "best")
### Scope
global
### Description
Methods used for spelling suggestions. Both for the z= command and
 the spellsuggest() function. This is a comma-separated list of
 items:
 best Internal method that works best for English. Finds
 changes like "fast" and uses a bit of sound-a-like
 scoring to improve the ordering.
 double Internal method that uses two methods and mixes the
 results. The first method is "fast", the other method
 computes how much the suggestion sounds like the bad
 word. That only works when the language specifies
 sound folding. Can be slow and doesn't always give
 better results.
 fast Internal method that only checks for simple changes:
 character inserts/deletes/swaps. Works well for
 simple typing mistakes.
 {number} The maximum number of suggestions listed for z=.
 Not used for spellsuggest(). The number of
 suggestions is never more than the value of 'lines'
 minus two.
 timeout:{millisec} Limit the time searching for suggestions to
 {millisec} milli seconds. Applies to the following
 methods. When omitted the limit is 5000. When
 negative there is no limit.
 file:{filename} Read file {filename}, which must have two columns,
 separated by a slash. The first column contains the
 bad word, the second column the suggested good word.
 Example:
 theribal/terrible
 Use this for common mistakes that do not appear at the
 top of the suggestion list with the internal methods.
 Lines without a slash are ignored, use this for
 comments.
 The word in the second column must be correct,
 otherwise it will not be used. Add the word to an
 ".add" file if it is currently flagged as a spelling
 mistake.
 The file is used for all languages.
 expr:{expr} Evaluate expression {expr}. Use a function to avoid
 trouble with spaces. v:val holds the badly spelled
 word. The expression must evaluate to a List of
 Lists, each with a suggestion and a score.
 Example:
 [['the', 33], ['that', 44]]
 Set 'verbose' and use z= to see the scores that the
 internal methods use. A lower score is better.
 This may invoke spellsuggest() if you temporarily
 set 'spellsuggest' to exclude the "expr:" part.
 Errors are silently ignored, unless you set the
 'verbose' option to a non-zero value.
 Only one of "best", "double" or "fast" may be used. The others may
 appear several times in any order. Example:
:set sps=file:~/.config/nvim/sugg,best,expr:MySuggest()
 This option cannot be set from a modeline or in the sandbox, for
 security reasons.

<br>

# splitbelow
### Type
boolean (default off)
### Scope
global
### Description
When on, splitting a window will put the new window below the current
 one. :split

<br>

# splitkeep
### Type
string (default "cursor")
### Scope
global
### Description
The value of this option determines the scroll behavior when opening,
 closing or resizing horizontal splits.
 Possible values are:
 cursor Keep the same relative cursor position.
 screen Keep the text on the same screen line.
 topline Keep the topline the same.
 For the "screen" and "topline" values, the cursor position will be
 changed when necessary. In this case, the jumplist will be populated
 with the previous cursor position. For "screen", the text cannot always
 be kept on the same screen line when 'wrap' is enabled.

<br>

# splitright
### Type
boolean (default off)
### Scope
global
### Description
When on, splitting a window will put the new window right of the
 current one. :vsplit

<br>

# startofline
### Type
boolean (default off)
### Scope
global
### Description
When "on" the commands listed below move the cursor to the first
 non-blank of the line. When off the cursor is kept in the same column
 (if possible). This applies to the commands:
CTRL-D, CTRL-U, CTRL-B, CTRL-F, "G", "H", "M", "L", "gg"
"d", "<<" and ">>" with a linewise operator
"%" with a count
buffer changing commands (CTRL-^, :bnext, :bNext, etc.)
Ex commands that only have a line number, e.g., ":25" or ":+". In case of buffer changing commands the cursor is placed at the column where it was the last time the buffer was edited.

<br>

# statuscolumn
### Type
string (default: empty)
### Scope
local to window
### Description
EXPERIMENTAL
 When non-empty, this option determines the content of the area to the
 side of a window, normally containing the fold, sign and number columns.
 The format of this option is like that of 'statusline'.
 Some of the items from the 'statusline' format are different for
 'statuscolumn':
 %l line number of currently drawn line
 %r relative line number of currently drawn line
 %s sign column for currently drawn line
 %C fold column for currently drawn line
 NOTE: To draw the sign and fold columns, their items must be included in
 'statuscolumn'. Even when they are not included, the status column width
 will adapt to the 'signcolumn' and 'foldcolumn' width.
 The v:lnum variable holds the line number to be drawn.
 The v:relnum variable holds the relative line number to be drawn.
 The v:virtnum variable is negative when drawing virtual lines, zero
 when drawing the actual buffer line, and positive when
 drawing the wrapped part of a buffer line.
 NOTE: The %@ click execute function item is supported as well but the
 specified function will be the same for each row in the same column.
 It cannot be switched out through a dynamic 'statuscolumn' format, the
 handler should be written with this in mind.
 Examples:
" Relative number with bar separator and click handlers:
:set statuscolumn=%@SignCb@%s%=%T%@NumCb@%r│%T
" Right aligned relative cursor line number:
:let &stc='%=%{v:relnum?v:relnum:v:lnum} '
" Line numbers in hexadecimal for non wrapped part of lines:
:let &stc='%=%{v:virtnum>0?"":printf("%x",v:lnum)} '
" Human readable line numbers with thousands separator:
:let &stc='%{substitute(v:lnum,"\\d\\zs\\ze\\'
  . '%(\\d\\d\\d\\)\\+$",",","g")}'
" Both relative and absolute line numbers with different
" highlighting for odd and even relative numbers:
:let &stc='%#NonText#%{&nu?v:lnum:""}' .
 '%=%{&rnu&&(v:lnum%2)?"\ ".v:relnum:""}' .
 '%#LineNr#%{&rnu&&!(v:lnum%2)?"\ ".v:relnum:""}'
 WARNING: this expression is evaluated for each screen line so defining
 an expensive expression can negatively affect render performance.

<br>

# statusline
### Type
string (default empty)
### Scope
global or local to window global-local
### Description
When non-empty, this option determines the content of the status line.
 Also see status-line.
 The option consists of printf style '%' items interspersed with
 normal text. Each status line item is of the form:
 %-0{minwid}.{maxwid}{item}
 All fields except the {item} are optional. A single percent sign can
 be given as "%%".
 When the option starts with "%!" then it is used as an expression,
 evaluated and the result is used as the option value. Example:
:set statusline=%!MyStatusLine()
 The g:statusline_winid variable will be set to the window-ID of the
 window that the status line belongs to.
 The result can contain %{} items that will be evaluated too.
 Note that the "%!" expression is evaluated in the context of the
 current window and buffer, while %{} items are evaluated in the
 context of the window that the statusline belongs to.
 When there is error while evaluating the option then it will be made
 empty to avoid further errors. Otherwise screen updating would loop.
 When the result contains unprintable characters the result is
 unpredictable.
 Note that the only effect of 'ruler' when this option is set (and
 'laststatus' is 2 or 3) is controlling the output of CTRL-G.
 field  meaning
 -  Left justify the item. The default is right justified
  when minwid is larger than the length of the item.
 0  Leading zeroes in numeric items. Overridden by "-".
 minwid  Minimum width of the item, padding as set by "-" & "0".
  Value must be 50 or less.
 maxwid  Maximum width of the item. Truncation occurs with a "<"
  on the left for text items. Numeric items will be
  shifted down to maxwid-2 digits followed by ">"number
  where number is the amount of missing digits, much like
  an exponential notation.
 item  A one letter code as described below.
 Following is a description of the possible statusline items. The
 second character in "item" is the type:
 N for number
 S for string
 F for flags as described below
not applicable
 item meaning
 f S Path to the file in the buffer, as typed or relative to current
 directory.
 F S Full path to the file in the buffer.
 t S File name (tail) of file in the buffer.
 m F Modified flag, text is "[+]"; "[-]" if 'modifiable' is off.
 M F Modified flag, text is ",+" or ",-".
 r F Readonly flag, text is "[RO]".
 R F Readonly flag, text is ",RO".
 h F Help buffer flag, text is "[help]".
 H F Help buffer flag, text is ",HLP".
 w F Preview window flag, text is "[Preview]".
 W F Preview window flag, text is ",PRV".
 y F Type of file in the buffer, e.g., "[vim]". See 'filetype'.
 Y F Type of file in the buffer, e.g., ",VIM". See 'filetype'.
 q S "[Quickfix List]", "[Location List]" or empty.
 k S Value of "b:keymap_name" or 'keymap' when :lmap mappings are
 being used: "<keymap>"
 n N Buffer number.
 b N Value of character under cursor.
 B N As above, in hexadecimal.
 o N Byte number in file of byte under cursor, first byte is 1.
 Mnemonic: Offset from start of file (with one added)
 O N As above, in hexadecimal.
 l N Line number.
 L N Number of lines in buffer.
 c N Column number (byte index).
 v N Virtual column number (screen column).
 V N Virtual column number as -{num}. Not displayed if equal to 'c'.
 p N Percentage through file in lines as in CTRL-G.
 P S Percentage through file of displayed window. This is like the
 percentage described for 'ruler'. Always 3 in length, unless
 translated.
 S S 'showcmd' content, see 'showcmdloc'.
 a S Argument list status as in default title. ({current} of {max})
 Empty if the argument file count is zero or one.
 { NF Evaluate expression between "%{" and "}" and substitute result.
 Note that there is no "%" before the closing "}". The
 expression cannot contain a "}" character, call a function to
 work around that. See stl-%{ below.
 {% - This is almost same as "{" except the result of the expression is
 re-evaluated as a statusline format string. Thus if the
 return value of expr contains "%" items they will get expanded.
 The expression can contain the "}" character, the end of
 expression is denoted by "%}".
 For example:
func! Stl_filename() abort
 return "%t"
endfunc
 stl=%{Stl_filename()} results in "%t"
 stl=%{%Stl_filename()%} results in "Name of current file"
 %} - End of "{%" expression
 ( - Start of item group. Can be used for setting the width and
 alignment of a section. Must be followed by %) somewhere.
 ) - End of item group. No width fields allowed.
 T N For 'tabline': start of tab page N label. Use %T or %X to end
 the label. Clicking this label with left mouse button switches
 to the specified tab page.
 X N For 'tabline': start of close tab N label. Use %X or %T to end
 the label, e.g.: %3Xclose%X. Use %999X for a "close current
 tab" label. Clicking this label with left mouse button closes
 specified tab page.
 @ N Start of execute function label. Use %X or %T to
 end the label, e.g.: %10@SwitchBuffer@foo.c%X. Clicking this
 label runs specified function: in the example when clicking once
 using left mouse button on "foo.c" "SwitchBuffer(10, 1, 'l',
 ' ')" expression will be run. Function receives the
 following arguments in order:
 1. minwid field value or zero if no N was specified
 2. number of mouse clicks to detect multiple clicks
 3. mouse button used: "l", "r" or "m" for left, right or middle
 button respectively; one should not rely on third argument
 being only "l", "r" or "m": any other non-empty string value
 that contains only ASCII lower case letters may be expected
 for other mouse buttons
 1. modifiers pressed: string which contains "s" if shift
 modifier was pressed, "c" for control, "a" for alt and "m"
 for meta; currently if modifier is not pressed string
 contains space instead, but one should not rely on presence
 of spaces or specific order of modifiers: use stridx() to
 test whether some modifier is present; string is guaranteed
 to contain only ASCII letters and spaces, one letter per
 modifier; "?" modifier may also be present, but its presence
 is a bug that denotes that new mouse button recognition was
 added without modifying code that reacts on mouse clicks on
 this label.
 Use getmousepos().winid in the specified function to get the
 corresponding window id of the clicked item.
 < - Where to truncate line if too long. Default is at the start.
 No width fields allowed.
 = - Separation point between alignment sections. Each section will
 be separated by an equal number of spaces. With one %= what
 comes after it will be right-aligned. With two %= there is a
 middle part, with white space left and right of it.
 No width fields allowed.
 # - Set highlight group. The name must follow and then a # again.
 Thus use %#HLname# for highlight group HLname. The same
 highlighting is used, also for the statusline of non-current
 windows.
- Set highlight group to User{N}, where {N} is taken from the minwid field, e.g. %1*. Restore normal highlight with %* or %0*. The difference between User{N} and StatusLine will be applied to StatusLineNC for the statusline of non-current windows. The number N must be between 1 and 9. See hl-User1..9
 When displaying a flag, Vim removes the leading comma, if any, when
 that flag comes right after plaintext. This will make a nice display
 when flags are used like in the examples below.
 When all items in a group becomes an empty string (i.e. flags that are
 not set) and a minwid is not set for the group, the whole group will
 become empty. This will make a group like the following disappear
 completely from the statusline when none of the flags are set.
:set statusline=...%(\ [%M%R%H]%)...
 Beware that an expression is evaluated each and every time the status
 line is displayed.
 stl-%{ g:actual_curbuf g:actual_curwin
 While evaluating %{} the current buffer and current window will be set
 temporarily to that of the window (and buffer) whose statusline is
 currently being drawn. The expression will evaluate in this context.
 The variable "g:actual_curbuf" is set to the bufnr() number of the
 real current buffer and "g:actual_curwin" to the window-ID of the
 real current window. These values are strings.
 The 'statusline' option will be evaluated in the sandbox if set from
 a modeline, see sandbox-option.
 This option cannot be set in a modeline when 'modelineexpr' is off.
 It is not allowed to change text or jump to another window while
 evaluating 'statusline' textlock.
 If the statusline is not updated when you want it (e.g., after setting
 a variable that's used in an expression), you can force an update by
 using :redrawstatus.
 A result of all digits is regarded a number for display purposes.
 Otherwise the result is taken as flag text and applied to the rules
 described above.
 Watch out for errors in expressions. They may render Vim unusable!
 If you are stuck, hold down ':' or 'Q' to get a prompt, then quit and
 edit your vimrc or whatever with "vim --clean" to get it right.
 Examples:
 Emulate standard status line with 'ruler' set
:set statusline=%<%f\ %h%m%r%=%-14.(%l,%c%V%)\ %P
 Similar, but add ASCII value of char under the cursor (like "ga")
:set statusline=%<%f%h%m%r%=%b\ 0x%B\ \ %l,%c%V\ %P
 Display byte count and byte value, modified flag in red.
:set statusline=%<%f%=\ [%1*%M%*%n%R%H]\ %-19(%3l,%02c%03V%)%O'%02b'
:hi User1 term=inverse,bold cterm=inverse,bold ctermfg=red
 Display a ,GZ flag if a compressed file is loaded
:set statusline=...%r%{VarExists('b:gzflag','\ [GZ]')}%h...
 In the :autocmd's:
:let b:gzflag = 1
 And:
:unlet b:gzflag
 And define this function:
:function VarExists(var, val)
: if exists(a:var) | return a:val | else | return '' | endif
:endfunction

<br>

# suffixes
### Type
string (default ".bak,~,.o,.h,.info,.swp,.obj")
### Scope
global
### Description
Files with these suffixes get a lower priority when multiple files
 match a wildcard. See suffixes. Commas can be used to separate the
 suffixes. Spaces after the comma are ignored. A dot is also seen as
 the start of a suffix. To avoid a dot or comma being recognized as a
 separator, precede it with a backslash (see option-backslash about
 including spaces and backslashes).
 See 'wildignore' for completely ignoring files.
 The use of :set+= and :set-= is preferred when adding or removing
 suffixes from the list. This avoids problems when a future version
 uses another default.

<br>

# suffixesadd
### Type
string (default "")
### Scope
local to buffer
### Description
Comma-separated list of suffixes, which are used when searching for a
 file for the "gf", "[I", etc. commands. Example:
:set suffixesadd=.java

<br>

# swapfile
### Type
boolean (default on)
### Scope
local to buffer
### Description
Use a swapfile for the buffer. This option can be reset when a
 swapfile is not wanted for a specific buffer. For example, with
 confidential information that even root must not be able to access.
 Careful: All text will be in memory:
Don't use this for big files.
Recovery will be impossible! A swapfile will only be present when 'updatecount' is non-zero and 'swapfile' is set. When 'swapfile' is reset, the swap file for the current buffer is immediately deleted. When 'swapfile' is set, and 'updatecount' is non-zero, a swap file is immediately created. Also see swap-file. If you want to open a new buffer without creating a swap file for it, use the :noswapfile modifier. See 'directory' for where the swap file is created.
 This option is used together with 'bufhidden' and 'buftype' to
 specify special kinds of buffers. See special-buffers.

<br>

# switchbuf
### Type
string (default "uselast")
### Scope
global
### Description
This option controls the behavior when switching between buffers.
 This option is checked, when
jumping to errors with the quickfix commands (:cc, :cn, :cp, etc.)
jumping to a tag using the :stag command.
opening a file using the CTRL-W_f or CTRL-W_F command.
jumping to a buffer using a buffer split command (e.g. :sbuffer, :sbnext, or :sbrewind). Possible values (comma-separated list): useopen If included, jump to the first open window in the current tab page that contains the specified buffer (if there is one). Otherwise: Do not examine other windows. usetab Like "useopen", but also consider windows in other tab pages. split If included, split the current window before loading a buffer for a quickfix command that display errors. Otherwise: do not split, use current window (when used in the quickfix window: the previously used window or split if there is no other window). vsplit Just like "split" but split vertically. newtab Like "split", but open a new tab page. Overrules "split" when both are present. uselast If included, jump to the previously used window when jumping to errors with quickfix commands.

<br>

# synmaxcol
### Type
number (default 3000)
### Scope
local to buffer
### Description
Maximum column in which to search for syntax items. In long lines the
 text after this column is not highlighted and following lines may not
 be highlighted correctly, because the syntax state is cleared.
 This helps to avoid very slow redrawing for an XML file that is one
 long line.
 Set to zero to remove the limit.

<br>

# syntax
### Type
string (default empty)
### Scope
local to buffer
### Description
When this option is set, the syntax with this name is loaded, unless
 syntax highlighting has been switched off with ":syntax off".
 Otherwise this option does not always reflect the current syntax (the
 b:current_syntax variable does).
 This option is most useful in a modeline, for a file which syntax is
 not automatically recognized. Example, in an IDL file:
/* vim: set syntax=idl : */
 When a dot appears in the value then this separates two filetype
 names. Example:
/* vim: set syntax=c.doxygen : */
 This will use the "c" syntax first, then the "doxygen" syntax.
 Note that the second one must be prepared to be loaded as an addition,
 otherwise it will be skipped. More than one dot may appear.
 To switch off syntax highlighting for the current file, use:
:set syntax=OFF
 To switch syntax highlighting on according to the current value of the
 'filetype' option:
:set syntax=ON
 What actually happens when setting the 'syntax' option is that the
 Syntax autocommand event is triggered with the value as argument.
 This option is not copied to another buffer, independent of the 's' or
 'S' flag in 'cpoptions'.
 Only normal file name characters can be used, "/\*?[|<>" are illegal.