# helpfile
### Type
string (default (MS-Windows) "$VIMRUNTIME\doc\help.txt" (others) "$VIMRUNTIME/doc/help.txt")
### Scope
global
### Description
Name of the main help file. All distributed help files should be placed together in one directory. Additionally, all "doc" directories in 'runtimepath' will be used.<br>
Environment variables are expanded :set_env. For example: "$VIMRUNTIME/doc/help.txt". If $VIMRUNTIME is not set, $VIM is also tried. Also see $VIMRUNTIME and option-backslash about including spaces and backslashes.<br>
This option cannot be set from a modeline or in the sandbox, for security reasons.

<br>

# helpheight
### Type
number (default 20)
### Scope
global
### Description
Minimal initial height of the help window when it is opened with the ":help" command. The initial height of the help window is half of the current window, or (when the 'ea' option is on) the same as other windows. When the height is less than 'helpheight', the height is set to 'helpheight'. Set to zero to disable.

<br>

# helplang
### Type
string (default: messages language or empty)
### Scope
global
### Description
Comma-separated list of languages. Vim will use the first language for which the desired help can be found. The English help will always be used as a last resort. You can add "en" to prefer English over another language, but that will only find tags that exist in that language and not in the English help.

Example:

```vim
:set helplang=de,it
```

This will first search German, then Italian and finally English help files.<br>
When using CTRL-] and ":help!" in a non-English help file Vim will try to find the tag in the current language before using this option.<br>
See help-translated.

<br>

# hidden
### Type
boolean (default on)
### Scope
global
### Description
When off a buffer is unloaded (including loss of undo information) when it is abandoned. When on a buffer becomes hidden when it is abandoned. A buffer displayed in another window does not become hidden, of course.

Commands that move through the buffer list sometimes hide a buffer although the 'hidden' option is off when these three are true:
- the buffer is modified
- 'autowrite' is off or writing is not possible
- the '!' flag was used Also see windows.

To hide a specific buffer use the 'bufhidden' option.<br>
'hidden' is set for one command with ":hide {command}" :hide.

<br>

# history
### Type
number (default: 10000)
### Scope
global
### Description
A history of ":" commands, and a history of previous search patterns is remembered. This option decides how many entries may be stored in each of these histories (see cmdline-editing).<br>
The maximum value is 10000.

<br>

# hlsearch
### Type
boolean (default on)
### Scope
global
### Description
When there is a previous search pattern, highlight all its matches.<br>
The hl-Search highlight group determines the highlighting for all matches not under the cursor while the hl-CurSearch highlight group (if defined) determines the highlighting for the match under the cursor. If hl-CurSearch is not defined, then hl-Search is used for both. Note that only the matching text is highlighted, any offsets are not applied.<br>
See also: 'incsearch' and :match.<br>
When you get bored looking at the highlighted matches, you can turn it off with :nohlsearch. This does not change the option value, as soon as you use a search command, the highlighting comes back.<br>
'redrawtime' specifies the maximum time spent on finding matches.<br>
When the search pattern can match an end-of-line, Vim will try to highlight all of the matched text. However, this depends on where the search starts. This will be the first line in the window or the first line below a closed fold. A match in a previous line which is not drawn may not continue in a newly drawn line.<br>
You can specify whether the highlight status is restored on startup with the 'h' flag in 'shada' shada-h.