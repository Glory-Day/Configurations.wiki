# langmap
### Type
string (default "")
### Scope
global
### Description
This option allows switching your keyboard into a special language mode. When you are typing text in Insert mode the characters are inserted directly. When in Normal mode the 'langmap' option takes care of translating these special characters to the original meaning of the key. This means you don't have to change the keyboard mode to be able to execute Normal mode commands.<br>
This is the opposite of the 'keymap' option, where characters are mapped in Insert mode.<br>
Also consider setting 'langremap' to off, to prevent 'langmap' from applying to characters resulting from a mapping.<br>
This option cannot be set from a modeline or in the sandbox, for security reasons.

Example (for Greek, in UTF-8):

```vim
:set langmap=ΑA,ΒB,ΨC,ΔD,ΕE,ΦF,ΓG,ΗH,ΙI,ΞJ,ΚK,ΛL,ΜM,ΝN,ΟO,ΠP,QQ,ΡR,ΣS,ΤT,ΘU,ΩV,WW,ΧX,ΥY,ΖZ,αa,βb,ψc,δd,εe,φf,γg,ηh,ιi,ξj,κk,λl,μm,νn,οo,πp,qq,ρr,σs,τt,θu,ωv,ςw,χx,υy,ζz
```

Example (exchanges meaning of z and y for commands):

```vim
:set langmap=zy,yz,ZY,YZ
```

The 'langmap' option is a list of parts, separated with commas. Each part can be in one of two forms:
 1. A list of pairs. Each pair is a "from" character immediately followed by the "to" character. Examples: "aA", "aAbBcC".
 2. A list of "from" characters, a semi-colon and a list of "to" characters. Example: "abc;ABC"

Example: "aA,fgh;FGH,cCdDeE"

Special characters need to be preceded with a backslash. These are ";", ',', '"', '|' and backslash itself.

This will allow you to activate vim actions without having to switch back and forth between the languages. Your language characters will be understood as normal vim English characters (according to the langmap mappings) in the following cases:
- Normal/Visual mode (commands, buffer/register names, user mappings)
- Insert/Replace Mode: Register names after CTRL-R
- Insert/Replace Mode: Mappings

Characters entered in Command-line mode will NOT be affected by this option.  Note that this option can be changed at any time allowing to switch between mappings for different languages/encodings.<br>
Use a mapping to avoid having to type it each time!

<br>

# langmenu
### Type
string (default "")
### Scope
global
### Description
Language to use for menu translation. Tells which file is loaded from the "lang" directory in 'runtimepath':

```vim
"lang/menu_" .. &langmenu .. ".vim"
```

(without the spaces). For example, to always use the Dutch menus, no matter what $LANG is set to:

```vim
:set langmenu=nl_NL.ISO_8859-1
```

When 'langmenu' is empty, v:lang is used.<br>
Only normal file name characters can be used, "/\*?[|<>" are illegal.<br>
If your $LANG is set to a non-English language but you do want to use the English menus:

```vim
:set langmenu=none
```

This option must be set before loading menus, switching on filetype detection or syntax highlighting. Once the menus are defined setting this option has no effect. But you could do this:

```vim
:source $VIMRUNTIME/delmenu.vim
:set langmenu=de_DE.ISO_8859-1
:source $VIMRUNTIME/menu.vim
```

> <b>Warning</b><br><br>
> This deletes all menus that you defined yourself!

<br>

# langremap
### Type
boolean (default off)
### Scope
global
### Description
When off, setting 'langmap' does not apply to characters resulting from a mapping. If setting 'langmap' disables some of your mappings, make sure this option is off.

<br>

# laststatus
### Type
number (default 2)
### Scope
global
### Description
The value of this option influences when the last window will have a status line:

|Value|Effect|
|:---:|:---|
|0|never|
|1|only if there are at least two windows|
|2|always|
|3|always and ONLY the last window|

The screen looks nicer with a status line if you have several windows, but it takes another screen line. status-line

<br>

# lazyredraw
### Type
boolean (default off)
### Scope
global
### Description
When this option is set, the screen will not be redrawn while executing macros, registers and other commands that have not been typed. Also, updating the window title is postponed. To force an update use :redraw.<br>
This may occasionally cause display errors. It is only meant to be set temporarily when performing an operation where redrawing may cause flickering or cause a slow down.

<br>

# linebreak
### Type
boolean (default off)
### Scope
local to window
### Description
If on, Vim will wrap long lines at a character in 'breakat' rather than at the last character that fits on the screen. Unlike 'wrapmargin' and 'textwidth', this does not insert <EOL>s in the file, it only affects the way the file is displayed, not its contents.<br>
If 'breakindent' is set, line is visually indented. Then, the value of 'showbreak' is used to put in front of wrapped lines. This option is not used when the 'wrap' option is off.<br>
Note that <Tab> characters after an <EOL> are mostly not displayed with the right amount of white space.

<br>

# lines
### Type
number (default 24 or terminal height)
### Scope
global
### Description
Number of lines of the Vim window.<br>
Normally you don't need to set this. It is done automatically by the terminal initialization code.<br>
When Vim is running in the GUI or in a resizable window, setting this option will cause the window size to be changed. When you only want to use the size for the GUI, put the command in your gvimrc file.<br>
Vim limits the number of lines to what fits on the screen.

You can use this command to get the tallest window possible:

```vim
:set lines=999
```

Minimum value is 2, maximum value is 1000.

<br>

# linespace
### Type
number (default 0)
### Scope
global {only in the GUI}
### Description
Number of pixel lines inserted between characters. Useful if the font uses the full character cell height, making lines touch each other.<br>
When non-zero there is room for underlining.<br>
With some fonts there can be too much room between lines (to have space for ascents and descents). Then it makes sense to set 'linespace' to a negative value. This may cause display problems though!

<br>

# lisp
### Type
boolean (default off)
### Scope
local to buffer
### Description
Lisp mode: When <Enter> is typed in insert mode set the indent for the next line to Lisp standards (well, sort of). Also happens with "cc" or "S". 'autoindent' must also be on for this to work. The 'p' flag in 'cpoptions' changes the method of indenting: Vi compatible or better. Also see 'lispwords'.<br>
The '-' character is included in keyword characters. Redefines the "=" operator to use this same indentation algorithm rather than calling an external program if 'equalprg' is empty.

<br>

# lispoptions
### Type
string (default "")
### Scope
local to buffer
### Description
Comma-separated list of items that influence the Lisp indenting when enabled with the 'lisp' option. Currently only one item is supported:
 
|Value|Effect|
|:---:|:---|
|expr:1|use 'indentexpr' for Lisp indenting when it is set|
|expr:0|do not use 'indentexpr' for Lisp indenting (default)|
 
Note that when using 'indentexpr' the = operator indents all the lines, otherwise the first line is not indented (Vi-compatible).

<br>

# lispwords
### Type
string (default is very long)
### Scope
global or local to buffer global-local
### Description
Comma-separated list of words that influence the Lisp indenting when enabled with the 'lisp' option.

<br>

# list
### Type
boolean (default off)
### Scope
local to window
### Description
List mode: By default, show tabs as ">", trailing spaces as "-", and non-breakable space characters as "+". Useful to see the difference between tabs and spaces and for trailing blanks. Further changed by the 'listchars' option.

The cursor is displayed at the start of the space a Tab character occupies, not at the end as usual in Normal mode. To get this cursor position while displaying Tabs with spaces, use:

```vim
:set list lcs=tab:\ \
```

Note that list mode will also affect formatting (set with 'textwidth' or 'wrapmargin') when 'cpoptions' includes 'L'. See 'listchars' for changing the way tabs are displayed.

<br>

# listchars
### Type
string (default: "tab:> ,trail:-,nbsp:+")
### Scope
global or local to window global-local
### Description
Strings to use in 'list' mode and for the :list command. It is a comma-separated list of string settings.

<table>
<tr>
<td align="center"><b>Value</b></td>
<td><b>Effect</b></td>
</tr>
<tr>
<td align="center">eol:c</td>
<td>
<p>Character to show at the end of each line. When omitted, there is no extra character at the end of the line.</p>
</td>
</tr>
<tr>
<td align="center">tab:xy[z]</td>
<td>
<p>Two or three characters to be used to show a tab.<br>The third character is optional.</p>
</td>
</tr>
<tr>
<td align="center">tab:xy</td>
<td>
<p>The 'x' is always used, then 'y' as many times as will fit. Thus "tab:>-" displays:</p>

```
>
>-
>--
etc.
```

</td>
</tr>
<tr>
<td align="center">tab:xyz</td>
<td>
<p>The 'z' is always used, then 'x' is prepended, and then 'y' is used as many times as will fit. Thus "tab:<->" displays:</p>

```
>
<>
<->
<-->
etc.
```

<p>When "tab:" is omitted, a tab is shown as ^I.</p>
</td>
</tr>
<tr>
<td align="center">space:c</td>
<td>
<p>Character to show for a space. When omitted, spaces are left blank.</p>
</td>
</tr>
<tr>
<td align="center">multispace:c...</td>
<td>
<p>One or more characters to use cyclically to show for multiple consecutive spaces. Overrides the "space" setting, except for single spaces. When omitted, the "space" setting is used. For example, <code>:set listchars=multispace:---+</code> shows ten consecutive spaces as:</p>

```
---+---+--
```

</td>
</tr>
<tr>
<td align="center">lead:c</td>
<td>
<p>Character to show for leading spaces. When omitted, leading spaces are blank. Overrides the "space" and "multispace" settings for leading spaces. You can combine it with "tab:", for example:</p>

```vim
:set listchars+=tab:>-,lead:.
```

</td>
</tr>
<tr>
<td align="center">leadmultispace:c...</td>
<td>
<p>Like the lcs-multispace value, but for leading spaces only. Also overrides lcs-lead for leading multiple spaces.<br>
<code>:set listchars=leadmultispace:---+</code> shows ten consecutive leading spaces as:</p>

```
---+---+--XXX
```

<p>Where "XXX" denotes the first non-blank characters in the line.</p>
</td>
</tr>
<tr>
<td align="center">trail:c</td>
<td>
<p>Character to show for trailing spaces. When omitted, trailing spaces are blank. Overrides the "space" and "multispace" settings for trailing spaces.</p>
</td>
</tr>
<tr>
<td align="center">extends:c</td>
<td>
<p>Character to show in the last column, when 'wrap' is off and the line continues beyond the right of the screen.</p>
</td>
</tr>
<tr>
<td align="center">precedes:c</td>
<td>
<p>Character to show in the first visible column of the physical line, when there is text preceding the character visible in the first column.</p>
</td>
</tr>
<tr>
<td align="center">conceal:c</td>
<td>
<p>Character to show in place of concealed text, when 'conceallevel' is set to 1. A space when omitted.</p>
</td>
</tr>
<tr>
<td align="center">nbsp:c</td>
<td>
<p>Character to show for a non-breakable space character (0xA0 (160 decimal) and U+202F). Left blank when omitted.</p>
</td>
</tr>
</table>

The characters ':' and ',' should not be used. UTF-8 characters can be used. All characters must be single width.

Each character can be specified as hex:

```vim
set listchars=eol:\\x24
set listchars=eol:\\u21b5
set listchars=eol:\\U000021b5
```

Note that a double backslash is used. The number of hex characters must be exactly 2 for \\x, 4 for \\u and 8 for \\U.

Examples:

```vim
:set lcs=tab:>-,trail:-
:set lcs=tab:>-,eol:<,nbsp:%
:set lcs=extends:>,precedes:<
```

hl-NonText highlighting will be used for "eol", "extends" and "precedes". hl-Whitespace for "nbsp", "space", "tab", "multispace", "lead" and "trail".

<br>

# loadplugins
### Type
boolean (default on)
### Scope
global
### Description
When on the plugin scripts are loaded when starting up load-plugins.<br>
This option can be reset in your vimrc file to disable the loading of plugins.<br>
Note that using the "-u NONE" and "--noplugin" command line arguments reset this option. -u --noplugin