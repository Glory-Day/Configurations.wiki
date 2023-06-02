# Indention Options
### smartindent
#### Type
boolean (default off)
#### Describe
Do smart autoindenting when starting a new line. Works for C-like programs, but can also be used for other languages.

<br>

### showtabline
#### Type
`number` (default 1)
#### Describe
The value of this option specifies when the line with tab page labels will be displayed.
- **0** : Never.
- **1** : Only if there are at least two tab pages.
- **2** : Always.

<br>

### tabstop
#### Type
`number` (default 8)
#### Describe
Number of spaces that a `Tab` in the file counts for.

<br><br>

# Search Options
### hlsearch
#### Type
`boolean` (default on)
#### Describe
When there is a previous search pattern, highlight all its matches.

<br>

### ignorecase
#### Type
boolean (default off)
#### Describe
Ignore case in search patterns. Also used when searching in the tags file.

<br>

### incsearch
#### Type
`boolean` (default on)
#### Describe
While typing a search command, show where the pattern, as it was typed so far, matches. The matched string is highlighted.

<br>

### smartcase
#### Type
`boolean` (default off)
#### Describe
Override the `ignorecase` option if the search pattern contains upper case characters. Only used when the search pattern is typed and `ignorecase` option is on.

<br><br>

# Performance Options
### completeopt
#### Type
`string` (default "menu,preview")
#### Describe
A comma-separated list of options for Insert mode completion ins-completion.
- **menu**<br>
Use a popup menu to show the possible completions. The menu is only shown when there is more than one match and sufficient colors are available.
- **menuone**<br>
Use the popup menu also when there is only one match. Useful when there is additional information about the match, e.g., what file it comes from.
- **longest**<br>
Only insert the longest common text of the matches.  If the menu is displayed you can use `CTRL-L` to add more characters.  Whether case is ignored depends on the kind of completion.  For buffer text the `ignorecase` option is used.
- **preview**<br>
Show extra information about the currently selected completion in the preview window. Only works in combination with `menu` or `menuone`.
- **noinsert**<br>
Do not insert any text for a match until the user selects a match from the menu. Only works in combination with `menu` or `menuone`. No effect if `longest` is present.
- **noselect**<br>
Do not select a match in the menu, force the user to select one from the menu. Only works in combination with `menu` or `menuone`.

<br>

### lazyredraw
#### Type
`boolean` (default off)
#### Describe
When this option is set, the screen will not be redrawn while executing macros, registers and other commands that have not been typed.

<br><br>

# Text Options
### clipboard
#### Type
`string` (default "")
#### Describe
This option is a list of comma-separated names.
- **unnamed**<br>
When included, Vim will use the clipboard register `*` for all yank, delete, change and put operations which would normally go to the unnamed register.
- **unnamedplus**<br>
A variant of the `unnamed` flag which uses the clipboard register `+` (quoteplus) instead of register `*` for all yank, delete, change and put operations which would normally go to the unnamed register.

<br>

### encoding
#### Type
`string` (default "UTF-8")
#### Describe
Use an encoding that supports unicode.

<br><br>

# User Interface Options
### cmdheight
#### Type
`number` (default 1)
#### Describe
Number of screen lines to use for the command-line.