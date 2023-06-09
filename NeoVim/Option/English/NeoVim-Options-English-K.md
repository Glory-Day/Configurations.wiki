# keymap
### Type
string (default "")
### Scope
local to buffer

Name of a keyboard mapping. See mbyte-keymap.
 Setting this option to a valid keymap name has the side effect of
 setting 'iminsert' to one, so that the keymap becomes effective.
 'imsearch' is also set to one, unless it was -1
 Only normal file name characters can be used, "/\*?[|<>" are illegal.

<br>

# keymodel
### Type
string (default "")
### Scope
global
### Description
List of comma-separated words, which enable special things that keys
 can do. These values can be used:
 startsel Using a shifted special key starts selection (either
 Select mode or Visual mode, depending on "key" being
 present in 'selectmode').
 stopsel Using a not-shifted special key stops selection.
 Special keys in this context are the cursor keys, <End>, <Home>,
 <PageUp> and <PageDown>.

<br>

# keywordprg
### Type
string (default ":Man", Windows: ":help")
### Scope
global or local to buffer global-local
### Description
Program to use for the K command. Environment variables are
 expanded :set_env. ":help" may be used to access the Vim internal
 help. (Note that previously setting the global option to the empty
 value did this, which is now deprecated.)
 When the first character is ":", the command is invoked as a Vim
 Ex command prefixed with [count].
 When "man" or "man -s" is used, Vim will automatically translate
 a [count] for the "K" command to a section number.
 See option-backslash about including spaces and backslashes.
 Example:
:set keywordprg=man\ -s
:set keywordprg=:Man
 This option cannot be set from a modeline or in the sandbox, for
 security reasons.