# gdefault
### Type
boolean (default off)
### Scope
global
### Description
When on, the ":substitute" flag 'g' is default on. This means that all matches in a line are substituted instead of one. When a 'g' flag is given to a ":substitute" command, this will toggle the substitution of all or one match. See complex-change.

|Command|'gdefault' on|'gdefault' off|
|:---:|:---:|:---:|
|:s///|subst. all|subst. one|
|:s///g|subst. one|subst. all|
|:s///gg|subst. all|subst. one|

> **DEPRECATED**<br><br>
> Setting this option may break plugins that are not aware of this option. Also, many users get confused that adding the /g flag has the opposite effect of that it normally does.

<br>

# grepformat
### Type
string (default "%f:%l:%m,%f:%l%m,%f %l%m")
### Scope
global
### Description
Format to recognize for the ":grep" command output.<br>
This is a scanf-like string that uses the same format as the 'errorformat' option: see errorformat.

<br>

# grepprg
### Type
string (default "grep -n ", Unix: "grep -n $* /dev/null")
### Scope
global or local to buffer global-local
### Description
Program to use for the :grep command. This option may contain '%' and '#' characters, which are expanded like when used in a command- line. The placeholder "$*" is allowed to specify where the arguments will be included. Environment variables are expanded :set_env. See option-backslash about including spaces and backslashes.<br>
When your "grep" accepts the "-H" argument, use this to make ":grep" also work well with a single file:

```vim
:set grepprg=grep\ -nH
```

Special value: When 'grepprg' is set to "internal" the :grep command works like :vimgrep, :lgrep like :lvimgrep, :grepadd like :vimgrepadd and :lgrepadd like :lvimgrepadd.<br>
See also the section :make_makeprg, since most of the comments there apply equally to 'grepprg'.<br>
This option cannot be set from a modeline or in the sandbox, for security reasons.

<br>

# guicursor
### Type
string (default "n-v-c-sm:block,i-ci-ve:ver25,r-cr-o:hor20")
### Scope
global
### Description
Configures the cursor style for each mode. Works in the GUI and many terminals. See tui-cursor-shape.<br>
To disable cursor-styling, reset the option:

```vim
:set guicursor=
```

To enable mode shapes, "Cursor" highlight, and blinking:

```vim
:set guicursor=n-v-c:block,i-ci-ve:ver25,r-cr:hor20,o:hor50
  \,a:blinkwait700-blinkoff400-blinkon250-Cursor/lCursor
  \,sm:block-blinkwait175-blinkoff150-blinkon175
```

The option is a comma-separated list of parts. Each part consists of a mode-list and an argument-list: mode-list:argument-list,mode-list:argument-list,..<br>
The mode-list is a dash separated list of these modes:
 
|Value|Mode|
|:---:|:---|
|n|Normal mode|
|v|Visual mode|
|ve|Visual mode with 'selection' "exclusive" (same as 'v', if not specified)|
|o|Operator-pending mode|
|i|Insert mode|
|r|Replace mode|
|c|Command-line Normal (append) mode|
|ci|Command-line Insert mode|
|cr|Command-line Replace mode|
|sm|showmatch in Insert mode|
|a|all modes|

The argument-list is a dash separated list of these arguments:
 hor{N} horizontal bar, {N} percent of the character height
 ver{N} vertical bar, {N} percent of the character width
 block block cursor, fills the whole character

- Only one of the above three should be present.
- Default is "block" for each mode. blinkwait{N} cursor-blinkingblinkon{N} blinkoff{N} blink times for cursor: blinkwait is the delay before the cursor starts blinking, blinkon is the time that the cursor is shown and blinkoff is the time that the cursor is not shown. Times are in msec. When one of the numbers is zero, there is no blinking. E.g.:
  
  ```vim
  :set guicursor=n:blinkon0
  ```

- Default is "blinkon0" for each mode. {group-name} Highlight group that decides the color and font of the cursor. In the TUI:
  - inverse/reverse and no group-name are interpreted as "host-terminal default cursor colors" which typically means "inverted bg and fg colors".
- ctermfg and guifg are ignored. {group-name}/{group-name} Two highlight group names, the first is used when no language mappings are used, the other when they are. language-mapping
 
Examples of parts:

|Example|Effect|
|:---:|:---|
|n-c-v:block-nCursor|In Normal, Command-line and Visual mode, use a block cursor with colors from the "nCursor" highlight group|
|n-v-c-sm:block,i-ci-ve:ver25-Cursor,r-cr-o:hor20|In Normal et al. modes, use a block cursor with the default colors defined by the host terminal. In Insert-likes modes, use a vertical bar cursor with colors from "Cursor" highlight group. In Replace-likes modes, use a underline cursor with default colors.|
|i-ci:ver30-iCursor-blinkwait300-blinkon200-blinkoff150|In Insert and Command-line Insert mode, use a 30% vertical bar cursor with colors from the "iCursor" highlight group. Blink a bit faster.|

The 'a' mode is different. It will set the given argument-list for all modes. It does not reset anything to defaults. This can be used to do a common setting for all modes. For example, to switch off blinking: "a:blinkon0"

Examples of cursor highlighting:

```vim
:highlight Cursor gui=reverse guifg=NONE guibg=NONE
:highlight Cursor gui=NONE guifg=bg guibg=fg
```

<br>

# guifont
### Type
string (default "")
### Scope
global
### Description
This is a list of fonts which will be used for the GUI version of Vim. In its simplest form the value is just one font name. When the font cannot be found you will get an error message. To try other font names a list can be specified, font names separated with commas.<br>
The first valid font is used.

Spaces after a comma are ignored. To include a comma in a font name precede it with a backslash. Setting an option requires an extra backslash before a space and a backslash. See also option-backslash. For example:

```vim
:set guifont=Screen15,\ 7x13,font\\,with\\,commas
```

will make Vim try to use the font "Screen15" first, and if it fails it will try to use "7x13" and then "font,with,commas" instead.

If none of the fonts can be loaded, Vim will keep the current setting.
If an empty font list is given, Vim will try using other resource settings (for X, it will use the Vim.font resource), and finally it will try some builtin default which should always be there ("7x13" in the case of X). The font names given should be "normal" fonts. Vim will try to find the related bold and italic fonts.

For Win32 and Mac OS:

```vim
:set guifont=*
```

will bring up a font requester, where you can pick the font you want.

The font name depends on the GUI used.

For Mac OSX you can use something like this:

```vim
:set guifont=Monaco:h10
```

Note that the fonts must be mono-spaced (all characters have the same width).

To preview a font on X11, you might be able to use the "xfontsel" program. The "xlsfonts" program gives a list of all available fonts.

For the Win32 GUI
- takes these options in the font name: hXX - height is XX (points, can be floating-point) wXX - width is XX (points, can be floating-point) b - bold i - italic u - underline s - strikeout cXX - character set XX. Valid charsets are: ANSI, ARABIC, BALTIC, CHINESEBIG5, DEFAULT, EASTEUROPE, GB2312, GREEK, HANGEUL, HEBREW, JOHAB, MAC, OEM, RUSSIAN, SHIFTJIS, SYMBOL, THAI, TURKISH, VIETNAMESE ANSI and BALTIC. Normally you would use "cDEFAULT".
  
  Use a ':' to separate the options.

- A '_' can be used in the place of a space, so you don't need to use backslashes to escape the spaces.
- Examples:

```vim
:set guifont=courier_new:h12:w5:b:cRUSSIAN
:set guifont=Andale_Mono:h7.5:w4.5
```

<br>

# guifontwide
### Type
string (default "")
### Scope
global
### Description
Comma-separated list of fonts to be used for double-width characters.<br>
The first font that can be loaded is used.

> **Note**<br><br>
> The size of these fonts must be exactly twice as wide as the one specified with 'guifont' and the same height.

When 'guifont' has a valid font and 'guifontwide' is empty Vim will attempt to set 'guifontwide' to a matching double-width font.

<br>

# guioptions
### Type
string (default "egmrLT"  (MS-Windows))
### Scope
global
### Description
This option only has an effect in the GUI version of Vim. It is a sequence of letters which describes what components and options of the GUI should be used.<br>
To avoid problems with flags that are added in the future, use the "+=" and "-=" feature of ":set" add-option-flags.

Valid letters are as follows:

<table>
<tr>
<td align="center"><b>Value</b></td>
<td><b>Effect</b></td>
</tr>
<tr>
<td align="center">'a'</td>
<td>
<p>Autoselect: If present, then whenever VISUAL mode is started, or the Visual area extended, Vim tries to become the owner of the windowing system's global selection. This means that the Visually highlighted text is available for pasting into other applications as well as into Vim itself. When the Visual mode ends, possibly due to an operation on the text, or when an application wants to paste the selection, the highlighted text is automatically yanked into the "* selection register.<br>Thus the selection is still available for pasting into other applications after the VISUAL mode has ended.<br>If not present, then Vim won't become the owner of the windowing system's global selection unless explicitly told to by a yank or delete operation for the "* register.<br>The same applies to the modeless selection.</p>
</td>
</tr>
<tr>
<td align="center">'P'</td>
<td>
<p>Like autoselect but using the "+ register instead of the "* register.</p>
</td>
</tr>
<tr>
<td align="center">'A'</td>
<td>
<p>Autoselect for the modeless selection. Like 'a', but only applies to the modeless selection.</p>
<table>
<tr>
<td align="center"><b>'guioptions'</b></td>
<td align="center"><b>autoselect Visual</b></td>
<td align="center"><b>autoselect modeless</b></td>
</tr>
<tr>
<td align="center">""</td>
<td align="center">-</td>
<td align="center">-</td>
</tr>
<tr>
<td align="center">"a"</td>
<td align="center">yes</td>
<td align="center">yes</td>
</tr>
<tr>
<td align="center">"A"</td>
<td align="center">-</td>
<td align="center">yes</td>
</tr>
<tr>
<td align="center">"aA"</td>
<td align="center">yes</td>
<td align="center">yes</td>
</tr>
</table>
</td>
</tr>
<tr>
<td align="center">'c'</td>
<td>
<p>Use console dialogs instead of popup dialogs for simple choices.</p>
</td>
</tr>
<tr>
<td align="center">'d'</td>
<td>
<p>Use dark theme variant if available.</p>
</td>
</tr>
<tr>
<td align="center">'e'</td>
<td>
<p>Add tab pages when indicated with 'showtabline'.<br>'guitablabel' can be used to change the text in the labels.<br>When 'e' is missing a non-GUI tab pages line may be used.<br>The GUI tabs are only supported on some systems, currently<br>Mac OS/X and MS-Windows.</p>
</td>
</tr>
<tr>
<td align="center">'i'</td>
<td>
<p>Use a Vim icon.</p>
</td>
</tr>
<tr>
<td align="center">'m'</td>
<td>
<p>Menu bar is present.</p>
</td>
</tr>
<tr>
<td align="center">'M'</td>
<td>
<p>The system menu "$VIMRUNTIME/menu.vim" is not sourced. Note that this flag must be added in the vimrc file, before switching on syntax or filetype recognition (when the gvimrc file is sourced the system menu has already been loaded; the :syntax on and :filetype on commands load the menu too).</p>
</td>
</tr>
<tr>
<td align="center">'g'</td>
<td>
<p>Grey menu items: Make menu items that are not active grey. If 'g' is not included inactive menu items are not shown at all.</p>
</td>
</tr>
<tr>
<td align="center">'T'</td>
<td>
<p>Include Toolbar. Currently only in Win32 GUI.</p>
</td>
</tr>
<tr>
<td align="center">'r'</td>
<td>
<p>Right-hand scrollbar is always present.</p>
</td>
</tr>
<tr>
<td align="center">'R'</td>
<td>
<p>Right-hand scrollbar is present when there is a vertically split window.</p>
</td>
</tr>
<tr>
<td align="center">'l'</td>
<td>
<p>Left-hand scrollbar is always present.</p>
</td>
</tr>
<tr>
<td align="center">'L'</td>
<td>
<p>Left-hand scrollbar is present when there is a vertically split window.</p>
</td>
</tr>
<tr>
<td align="center">'b'</td>
<td>
<p>Bottom (horizontal) scrollbar is present. Its size depends on the longest visible line, or on the cursor line if the 'h' flag is included. gui-horiz-scroll</p>
</td>
</tr>
<tr>
<td align="center">'h'</td>
<td>
<p>Limit horizontal scrollbar size to the length of the cursor line. Reduces computations. gui-horiz-scroll</p>
<p>And yes, you may even have scrollbars on the left AND the right if you really want to. See gui-scrollbars for more information.</p>
</td>
</tr>
<tr>
<td align="center">'v'</td>
<td>
<p>Use a vertical button layout for dialogs. When not included, a horizontal layout is preferred, but when it doesn't fit a vertical layout is used anyway. Not supported in GTK 3.</p>
</td>
</tr>
<tr>
<td align="center">'p'</td>
<td>
<p>Use Pointer callbacks for X11 GUI. This is required for some window managers. If the cursor is not blinking or hollow at the right moment, try adding this flag. This must be done before starting the GUI. Set it in your gvimrc. Adding or removing it after the GUI has started has no effect.</p>
</td>
</tr>
<tr>
<td align="center">'k'</td>
<td>
<p>Keep the GUI window size when adding/removing a scrollbar, or toolbar, tabline, etc. Instead, the behavior is similar to when the window is maximized and will adjust 'lines' and 'columns' to fit to the window. Without the 'k' flag Vim will try to keep 'lines' and 'columns' the same when adding and removing GUI components.</p>
</td>
</tr>
</table>

<br>

# guitablabel
### Type
string (default empty)
### Scope
global
### Description
When non-empty describes the text to use in a label of the GUI tab pages line. When empty and when the result is empty Vim will use a default label. See setting-guitablabel for more info.

The format of this option is like that of 'statusline'.<br>
'guitabtooltip' is used for the tooltip, see below.<br>
The expression will be evaluated in the sandbox when set from a modeline, see sandbox-option.<br>
This option cannot be set in a modeline when 'modelineexpr' is off.

Only used when the GUI tab pages line is displayed. 'e' must be present in 'guioptions'. For the non-GUI tab pages line 'tabline' is used.

<br>

# guitabtooltip
### Type
string (default empty)
### Scope
global
### Description
When non-empty describes the text to use in a tooltip for the GUI tab pages line. When empty Vim will use a default tooltip.<br>
This option is otherwise just like 'guitablabel' above.<br>
You can include a line break. Simplest method is to use :let:

```vim
:let &guitabtooltip = "line one\nline two"
```