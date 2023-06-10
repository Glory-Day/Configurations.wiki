# icon
### Type
boolean (default off, on when title can be restored)
### Scope
global
### Description
When on, the icon text of the window will be set to the value of 'iconstring' (if it is not empty), or to the name of the file currently being edited. Only the last part of the name is used.<br>
Overridden by the 'iconstring' option.<br>
Only works if the terminal supports setting window icons.

<br>

# iconstring
### Type
string (default "")
### Scope
global
### Description
When this option is not empty, it will be used for the icon text of the window. This happens only when the 'icon' option is on.<br>
Only works if the terminal supports setting window icon text.<br>
When this option contains printf-style '%' items, they will be expanded according to the rules used for 'statusline'. See 'titlestring' for example settings.<br>
This option cannot be set in a modeline when 'modelineexpr' is off.

<br>

# ignorecase
### Type
boolean (default off)
### Scope
global
### Description
Ignore case in search patterns. Also used when searching in the tags file.<br>
Also see 'smartcase' and 'tagcase'.<br>
Can be overruled by using "\c" or "\C" in the pattern, see /ignorecase.

<br>

# imcmdline
### Type
boolean (default off)
### Scope
global
### Description
When set the Input Method is always on when starting to edit a command line, unless entering a search pattern (see 'imsearch' for that).<br>
Setting this option is useful when your input method allows entering<br>
English characters directly, e.g., when it's used to type accented characters with dead keys.

<br>

# imdisable
### Type
boolean (default off, on for some systems (SGI))
### Scope
global
### Description
When set the Input Method is never used. This is useful to disable the IM when it doesn't work properly.<br>
Currently this option is on by default for SGI/IRIX machines. This may change in later releases.

<br>

# iminsert
### Type
number (default 0)
### Scope
local to buffer
### Description
Specifies whether :lmap or an Input Method (IM) is to be used in Insert mode. Valid values:

|Value|Effect|
|:---:|:---|
|0|:lmap is off and IM is off|
|1|:lmap is ON and IM is off|
|2|:lmap is off and IM is ON|
 
 To always reset the option to zero when leaving Insert mode with <Esc> this can be used:

```vim
:inoremap <ESC> <ESC>:set iminsert=0<CR>
```

This makes :lmap and IM turn off automatically when leaving Insert mode.<br>
Note that this option changes when using CTRL-^ in Insert mode i_CTRL-^.<br>
The value is set to 1 when setting 'keymap' to a valid keymap name.<br>
It is also used for the argument of commands like "r" and "f".

<br>

# imsearch
### Type
number (default -1)
### Scope
local to buffer
### Description
Specifies whether :lmap or an Input Method (IM) is to be used when entering a search pattern. Valid values:

|Value|Effect|
|:---:|:---|
|-1|the value of 'iminsert' is used, makes it look like 'iminsert' is also used when typing a search pattern|
|0|:lmap is off and IM is off|
|1|:lmap is ON and IM is off|
|2|:lmap is off and IM is ON|

Note that this option changes when using CTRL-^ in Command-line mode c_CTRL-^.<br>
The value is set to 1 when it is not -1 and setting the 'keymap' option to a valid keymap name.

<br>

# inccommand
### Type
string (default "nosplit")
### Scope
global
### Description
When nonempty, shows the effects of :substitute, :smagic, :snomagic and user commands with the :command-preview flag as you type.

Possible values:

|Value|Effect|
|:---:|:---|
|nosplit|Shows the effects of a command incrementally in the buffer.|
|split|Like "nosplit", but also shows partial off-screen results in a preview window.|

If the preview for built-in commands is too slow (exceeds 'redrawtime') then 'inccommand' is automatically disabled until Command-line-mode is done.

<br>

# include
### Type
string (default "")
### Scope
global or local to buffer global-local
### Description
Pattern to be used to find an include command. It is a search pattern, just like for the "/" command (See pattern). This option is used for the commands "[i", "]I", "[d", etc.<br>
Normally the 'isfname' option is used to recognize the file name that comes after the matched pattern. But if "\zs" appears in the pattern then the text matched from "\zs" to the end, or until "\ze" if it appears, is used as the file name. Use this to include characters that are not in 'isfname', such as a space. You can then use 'includeexpr' to process the matched text.<br>
See option-backslash about including spaces and backslashes.

<br>

# includeexpr
### Type
string (default "")
### Scope
local to buffer
### Description
Expression to be used to transform the string found with the 'include' option to a file name. Mostly useful to change "." to "/" for Java:

```vim
:setlocal includeexpr=substitute(v:fname,'\\.','/','g')
```

The "v:fname" variable will be set to the file name that was detected.<br>
Note the double backslash: the :set command first halves them, then one remains in the value, where "\." matches a dot literally. For simple character replacements tr() avoids the need for escaping:

```vim
:setlocal includeexpr=tr(v:fname,'.','/')
```

Also used for the gf command if an unmodified file name can't be found. Allows doing "gf" on the name after an 'include' statement.<br>
Also used for <cfile>.

If the expression starts with s: or <SID>, then it is replaced with the script ID (local-function). Example:

```vim
setlocal includeexpr=s:MyIncludeExpr(v:fname)
setlocal includeexpr=<SID>SomeIncludeExpr(v:fname)
```

Otherwise, the expression is evaluated in the context of the script where the option was set, thus script-local items are available.

The expression will be evaluated in the sandbox when set from a modeline, see sandbox-option.<br>
This option cannot be set in a modeline when 'modelineexpr' is off.

It is not allowed to change text or jump to another window while evaluating 'includeexpr' textlock.

<br>

# incsearch
### Type
boolean (default on)
### Scope
global
### Description
While typing a search command, show where the pattern, as it was typed so far, matches. The matched string is highlighted. If the pattern is invalid or not found, nothing is shown. The screen will be updated often, this is only useful on fast terminals.<br>
Note that the match will be shown, but the cursor will return to its original position when no match is found and when pressing <Esc>. You still need to finish the search command with <Enter> to move the cursor to the match.<br>
You can use the CTRL-G and CTRL-T keys to move to the next and previous match. c_CTRL-G c_CTRL-T Vim only searches for about half a second. With a complicated pattern and/or a lot of text the match may not be found. This is to avoid that Vim hangs while you are typing the pattern.<br>
The hl-IncSearch highlight group determines the highlighting.<br>
When 'hlsearch' is on, all matched strings are highlighted too while typing a search command. See also: 'hlsearch'.<br>
If you don't want to turn 'hlsearch' on, but want to highlight all matches while searching, you can turn on and off 'hlsearch' with autocmd. 

Example:

```vim
augroup vimrc-incsearch-highlight
 autocmd!
 autocmd CmdlineEnter /,\? :set hlsearch
 autocmd CmdlineLeave /,\? :set nohlsearch
augroup END
```

CTRL-L can be used to add one character from after the current match to the command line. If 'ignorecase' and 'smartcase' are set and the command line has no uppercase characters, the added character is converted to lowercase.<br>
CTRL-R CTRL-W can be used to add the word at the end of the current match, excluding the characters that were already typed.

<br>

# indentexpr
### Type
string (default "")
### Scope
local to buffer
### Description
Expression which is evaluated to obtain the proper indent for a line.<br>
It is used when a new line is created, for the = operator and in Insert mode as specified with the 'indentkeys' option.<br>
When this option is not empty, it overrules the 'cindent' and 'smartindent' indenting. When 'lisp' is set, this option is only used when 'lispoptions' contains "expr:1".<br>
The expression is evaluated with v:lnum set to the line number for which the indent is to be computed. The cursor is also in this line when the expression is evaluated (but it may be moved around).

If the expression starts with s: or <SID>, then it is replaced with the script ID (local-function).

Example:

```vim
set indentexpr=s:MyIndentExpr()
set indentexpr=<SID>SomeIndentExpr()
```

Otherwise, the expression is evaluated in the context of the script where the option was set, thus script-local items are available.

The expression must return the number of spaces worth of indent. It can return "-1" to keep the current indent (this means 'autoindent' is used for the indent).<br>
Functions useful for computing the indent are indent(), cindent() and lispindent().<br>
The evaluation of the expression must not have side effects! It must not change the text, jump to another window, etc. Afterwards the cursor position is always restored, thus the cursor may be moved.<br>
Normally this option would be set to call a function:

```vim
:set indentexpr=GetMyIndent()
```

Error messages will be suppressed, unless the 'debug' option contains "msg".<br>
See indent-expression.

The expression will be evaluated in the sandbox when set from a modeline, see sandbox-option.<br>
This option cannot be set in a modeline when 'modelineexpr' is off.

It is not allowed to change text or jump to another window while evaluating 'indentexpr' textlock.

<br>

# indentkeys
### Type
string (default "0{,0},0),0],:,0#,!^F,o,O,e")
### Scope
local to buffer
### Description
A list of keys that, when typed in Insert mode, cause reindenting of the current line. Only happens if 'indentexpr' isn't empty.<br>
The format is identical to 'cinkeys', see indentkeys-format.<br>
See C-indenting and indent-expression.

<br>

# infercase
### Type
boolean (default off)
### Scope
local to buffer
### Description
When doing keyword completion in insert mode ins-completion, and 'ignorecase' is also on, the case of the match is adjusted depending on the typed text. If the typed text contains a lowercase letter where the match has an upper case letter, the completed part is made lowercase. If the typed text has no lowercase letters and the match has a lowercase letter where the typed text has an uppercase letter, and there is a letter before it, the completed part is made uppercase.<br>
With 'noinfercase' the match is used as-is.

<br>

# isfname
### Type
string (default for Windows: "@,48-57,/,\,.,-,_,+,,,#,$,%,{,},[,],:,@-@,!,~,=" otherwise: "@,48-57,/,.,-,_,+,,,#,$,%,~,=")
### Scope
global
### Description
The characters specified by this option are included in file names and path names. Filenames are used for commands like "gf", "[i" and in the tags file. It is also used for "\f" in a pattern.<br>
Multi-byte characters 256 and above are always included, only the characters up to 255 are specified with this option.<br>
For UTF-8 the characters 0xa0 to 0xff are included as well.<br>
Think twice before adding white space to this option. Although a space may appear inside a file name, the effect will be that Vim doesn't know where a file name starts or ends when doing completion.<br>
It most likely works better without a space in 'isfname'.

Note that on systems using a backslash as path separator, Vim tries to do its best to make it work as you would expect. That is a bit tricky, since Vi originally used the backslash to escape special characters. Vim will not remove a backslash in front of a normal file name character on these systems, but it will on Unix and alikes. The '&' and '^' are not included by default, because these are special for cmd.exe.

The format of this option is a list of parts, separated with commas.<br>
Each part can be a single character number or a range. A range is two character numbers with '-' in between. A character number can be a decimal number between 0 and 255 or the ASCII character itself (does not work for digits).

<table>
<tr>
<td colspan="2"><b>Example</b></td>
</tr>
<tr>
<td>"_,-,128-140,#-43"</td>
<td>(include '_' and '-' and the range 128 to 140 and '#' to 43)</td>
</tr>
</table>
 

If a part starts with '^', the following character number or range will be excluded from the option. The option is interpreted from left to right. Put the excluded character after the range where it is included. To include '^' itself use it as the last character of the option or the end of a range.

<table>
<tr>
<td colspan="2"><b>Example</b></td>
</tr>
<tr>
<td>"^a-z,#,^"</td>
<td>(exclude 'a' to 'z', include '#' and '^')</td>
</tr>
</table>

If the character is '@', all characters where isalpha() returns TRUE are included. Normally these are the characters a to z and A to Z, plus accented characters. To include '@' itself use "@-@".

<table>
<tr>
<td colspan="2"><b>Example</b></td>
</tr>
<tr>
<td>"@,^a-z"</td>
<td>All alphabetic characters, excluding lower case ASCII letters.</td>
</tr>
<tr>
<td>"a-z,A-Z,@-@"</td>
<td>All letters plus the '@' character.</td>
</tr>
</table>

A comma can be included by using it where a character number is expected.

<table>
<tr>
<td colspan="2"><b>Example</b></td>
</tr>
<tr>
<td>"48-57,,,_"</td>
<td>Digits, comma and underscore.</td>
</tr>
</table>

A comma can be excluded by prepending a '^'.

<table>
<tr>
<td colspan="2"><b>Example</b></td>
</tr>
<tr>
<td>" -~,^,,9"</td>
<td>All characters from space to '~', excluding comma, plus <Tab>.</td>
</tr>
</table>

See option-backslash about including spaces and backslashes.

<br>

# isident
### Type
string (default for Windows: "@,48-57,_,128-167,224-235" otherwise: "@,48-57,_,192-255")
### Scope
global
### Description
The characters given by this option are included in identifiers.<br>
Identifiers are used in recognizing environment variables and after a match of the 'define' option. It is also used for "\i" in a pattern. See 'isfname' for a description of the format of this option. For '@' only characters up to 255 are used.

> Careful<br><br>
> If you change this option, it might break expanding environment variables. E.g., when '/' is included and Vim tries to expand "$HOME/.local/state/nvim/shada/main.shada". Maybe you should change 'iskeyword' instead.

<br>

# iskeyword
### Type
string (default: @,48-57,_,192-255)
### Scope
local to buffer
### Description
Keywords are used in searching and recognizing with many commands: "w", "*", "[i", etc. It is also used for "\k" in a pattern. See 'isfname' for a description of the format of this option. For '@' characters above 255 check the "word" character class (any character that is not white space or punctuation).<br>
For C programs you could use "a-z,A-Z,48-57,_,.,-,>".<br>
For a help file it is set to all non-blank printable characters except "*", '"' and '|' (so that CTRL-] on a command finds the help for that command).<br>
When the 'lisp' option is on the '-' character is always included.<br>
This option also influences syntax highlighting, unless the syntax uses :syn-iskeyword.

<br>

# isprint
### Type
string (default: "@,161-255")
### Scope
global
### Description
The characters given by this option are displayed directly on the screen. It is also used for "\p" in a pattern. The characters from space (ASCII 32) to '~' (ASCII 126) are always displayed directly, even when they are not included in 'isprint' or excluded. See 'isfname' for a description of the format of this option.

Non-printable characters are displayed with two characters:

<table>
<tr>
<td align="center">0 - 31</td>
<td align="center">"^@" - "^_"</td>
</tr>
<tr>
<td align="center">32 - 126</td>
<td align="center">always single characters</td>
</tr>
<tr>
<td align="center">127</td>
<td align="center">"^?"</td>
</tr>
<tr>
<td align="center">128 - 159</td>
<td align="center">"~@" - "~_"</td>
</tr>
<tr>
<td align="center">160 - 254</td>
<td align="center">"| " - "|~"</td>
</tr>
<tr>
<td align="center">255</td>
<td align="center">"~?"</td>
</tr>
</table>

Illegal bytes from 128 to 255 (invalid UTF-8) are displayed as <xx>, with the hexadecimal value of the byte.<br>
When 'display' contains "uhex" all unprintable characters are displayed as <xx>.<br>
The SpecialKey highlighting will be used for unprintable characters. hl-SpecialKey

Multi-byte characters 256 and above are always included, only the characters up to 255 are specified with this option. When a character is printable but it is not available in the current font, a replacement character will be shown.<br>
Unprintable and zero-width Unicode characters are displayed as <xxxx>.<br>
There is no option to specify these characters.