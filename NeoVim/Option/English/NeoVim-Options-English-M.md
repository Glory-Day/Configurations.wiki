# magic
### Type
boolean (default on)
### Scope
global
### Description
Changes the special characters that can be used in search patterns.<br>
See pattern.

> WARNING<br><br>
> Switching this option off most likely breaks plugins! That is because many patterns assume it's on and will fail when it's off.

Only switch it off when working with old Vi scripts. In any other situation write patterns that work when 'magic' is on. Include "\M" when you want to /\M.

<br>

# makeef
### Type
string (default: "")
### Scope
global
### Description
Name of the errorfile for the :make command (see :make_makeprg) and the :grep command.<br>
When it is empty, an internally generated temp file will be used.<br>
When "##" is included, it is replaced by a number to make the name unique. This makes sure that the ":make" command doesn't overwrite an existing file.<br>
NOT used for the ":cf" command. See 'errorfile' for that.<br>
Environment variables are expanded :set_env.<br>
See option-backslash about including spaces and backslashes.<br>
This option cannot be set from a modeline or in the sandbox, for security reasons.

<br>

# makeencoding
### Type
string (default "")
### Scope
global or local to buffer global-local
### Description
Encoding used for reading the output of external commands. When empty, encoding is not converted.<br>
This is used for :make, :lmake, :grep, :lgrep, :grepadd, :lgrepadd, :cfile, :cgetfile, :caddfile, :lfile, :lgetfile, and :laddfile.

This would be mostly useful when you use MS-Windows. If iconv is enabled, setting 'makeencoding' to "char" has the same effect as setting to the system locale encoding.

Example:

```vim
:set makeencoding=char " system locale is used
```

<br>

# makeprg
### Type
string (default "make")
### Scope
global or local to buffer global-local
### Description
Program to use for the ":make" command. See :make_makeprg.<br>
This option may contain '%' and '#' characters (see :_% and :_#), which are expanded to the current and alternate file name. Use ::S to escape file names in case they contain special characters.<br>
Environment variables are expanded :set_env. See option-backslash about including spaces and backslashes.<br>
Note that a '|' must be escaped twice: once for ":set" and once for the interpretation of a command. When you use a filter called "myfilter" do it like this:

```vim
:set makeprg=gmake\ \\\|\ myfilter
```

The placeholder "$*" can be given (even multiple times) to specify where the arguments will be included, for example:

```vim
:set makeprg=latex\ \\\\nonstopmode\ \\\\input\\{$*}
```

This option cannot be set from a modeline or in the sandbox, for security reasons.

<br>

# matchpairs
### Type
string (default "(:),{:},[:]")
### Scope
local to buffer
### Description
Characters that form pairs. The % command jumps from one to the other.<br>
Only character pairs are allowed that are different, thus you cannot jump between two double quotes.<br>
The characters must be separated by a colon.<br>
The pairs must be separated by a comma. Example for including '<' and '>' (for HTML):

```vim
:set mps+=<:>
```

A more exotic example, to jump between the '=' and ';' in an assignment, useful for languages like C and Java:

```vim
:au FileType c,cpp,java set mps+==:;
```

For a more advanced way of using "%", see the matchit.vim plugin in the $VIMRUNTIME/plugin directory. add-local-help

<br>

# matchtime
### Type
number (default 5)
### Scope
global
### Description
Tenths of a second to show the matching paren, when 'showmatch' is set. Note that this is not in milliseconds, like other options that set a time. This is to be compatible with Nvi.

<br>

# maxfuncdepth
### Type
number (default 100)
### Scope
global
### Description
Maximum depth of function calls for user functions. This normally catches endless recursion. When using a recursive function with more depth, set 'maxfuncdepth' to a bigger number. But this will use more memory, there is the danger of failing when memory is exhausted.<br>
Increasing this limit above 200 also changes the maximum for Ex command recursion.<br>
See also :function.

<br>

# maxmapdepth
### Type
number (default 1000)
### Scope
global
### Description
Maximum number of times a mapping is done without resulting in a character to be used. This normally catches endless mappings, like ":map x y" with ":map y x". It still does not catch ":map g wg", because the 'w' is used before the next mapping is done. See also key-mapping.

<br>

# maxmempattern
### Type
number (default 1000)
### Scope
global
### Description
Maximum amount of memory (in Kbyte) to use for pattern matching.<br>
The maximum value is about 2000000. Use this to work without a limit.

When Vim runs into the limit it gives an error message and mostly behaves like CTRL-C was typed.<br>
Running into the limit often means that the pattern is very inefficient or too complex. This may already happen with the pattern "\(.\)*" on a very long line. ".*" works much better.<br>
Might also happen on redraw, when syntax rules try to match a complex text structure.<br>
Vim may run out of memory before hitting the 'maxmempattern' limit, in which case you get an "Out of memory" error instead.

<br>

# menuitems
### Type
number (default 25)
### Scope
global
### Description
Maximum number of items to use in a menu. Used for menus that are generated from a list of items, e.g., the Buffers menu. Changing this option has no direct effect, the menu must be refreshed first.

<br>

# mkspellmem
### Type
string (default "460000,2000,500")
### Scope
global
### Description
Parameters for :mkspell. This tunes when to start compressing the word tree. Compression can be slow when there are many words, but it's needed to avoid running out of memory. The amount of memory used per word depends very much on how similar the words are, that's why this tuning is complicated.

There are three numbers, separated by commas: {start},{inc},{added}

For most languages the uncompressed word tree fits in memory. {start} gives the amount of memory in Kbyte that can be used before any compression is done. It should be a bit smaller than the amount of memory that is available to Vim.

When going over the {start} limit the {inc} number specifies the amount of memory in Kbyte that can be allocated before another compression is done. A low number means compression is done after less words are added, which is slow. A high number means more memory will be allocated.

After doing compression, {added} times 1024 words can be added before the {inc} limit is ignored and compression is done when any extra amount of memory is needed. A low number means there is a smaller chance of hitting the {inc} limit, less memory is used but it's slower.

The languages for which these numbers are important are Italian and Hungarian. The default works for when you have about 512 Mbyte. If you have 1 Gbyte you could use:

```vim
:set mkspellmem=900000,3000,800
```

If you have less than 512 Mbyte :mkspell may fail for some languages, no matter what you set 'mkspellmem' to.

This option cannot be set from a modeline or in the sandbox.

<br>

# modeline
### Type
boolean (default: on (off for root))
### Scope
local to buffer
### Description
If 'modeline' is on 'modelines' gives the number of lines that is checked for set commands. If 'modeline' is off or 'modelines' is zero no lines are checked. See modeline.

<br>

# modelineexpr
### Type
boolean (default: off)
### Scope
global
### Description
When on allow some options that are an expression to be set in the modeline. Check the option for whether it is affected by 'modelineexpr'. Also see modeline.<br>
This option cannot be set from a modeline or in the sandbox, for security reasons.

<br>

# modelines
### Type
number (default 5)
### Scope
global
### Description
If 'modeline' is on 'modelines' gives the number of lines that is checked for set commands. If 'modeline' is off or 'modelines' is zero no lines are checked. See modeline.

<br>

# modifiable
### Type
boolean (default on)
### Scope
local to buffer
### Description
When off the buffer contents cannot be changed. The 'fileformat' and 'fileencoding' options also can't be changed.<br>
Can be reset on startup with the -M command line argument.

<br>

# modified
### Type
boolean (default off)
### Scope
local to buffer
### Description
When on, the buffer is considered to be modified. This option is set when:
1. A change was made to the text since it was last written. Using the undo command to go back to the original text will reset the option. But undoing changes that were made before writing the buffer will set the option again, since the text is different from when it was written.
2. 'fileformat' or 'fileencoding' is different from its original value. The original value is set when the buffer is read or written. A ":set nomodified" command also resets the original values to the current values and the 'modified' option will be reset.<br>Similarly for 'eol' and 'bomb'.

This option is not set when a change is made to the buffer as the result of a BufNewFile, BufRead/BufReadPost, BufWritePost, FileAppendPost or VimLeave autocommand event. See gzip-example for an explanation.<br>
When 'buftype' is "nowrite" or "nofile" this option may be set, but will be ignored.<br>
Note that the text may actually be the same, e.g. 'modified' is set when using "rA" on an "A".

<br>

# more
### Type
boolean (default: on)
### Scope
global
### Description
When on, listings pause when the whole screen is filled. You will get the more-prompt. When this option is off there are no pauses, the listing continues until finished.

<br>

# mouse
### Type
string (default "nvi")
### Scope
global
### Description
Enables mouse support. For example, to enable the mouse in Normal mode and Visual mode:

```vim
:set mouse=nv
```

To temporarily disable mouse support, hold the shift key while using the mouse.

Mouse support can be enabled for different modes:

<table>
<tr>
<td align="center">n</td>
<td align="center">Normal mode</td>
</tr>
<tr>
<td align="center">v</td>
<td align="center">Visual mode</td>
</tr>
<tr>
<td align="center">i</td>
<td align="center">Insert mode</td>
</tr>
<tr>
<td align="center">c</td>
<td align="center">Command-line mode</td>
</tr>
<tr>
<td align="center">h</td>
<td align="center">all previous modes when editing a help file</td>
</tr>
<tr>
<td align="center">a</td>
<td align="center">all previous modes</td>
</tr>
<tr>
<td align="center">r</td>
<td align="center">for hit-enter and more-prompt prompt</td>
</tr>
</table>

Left-click anywhere in a text buffer to place the cursor there. This works with operators too, e.g. type d then left-click to delete text from the current cursor position to the position where you clicked.

Drag the status-line or vertical separator of a window to resize it.

If enabled for "v" (Visual mode) then double-click selects word-wise, triple-click makes it line-wise, and quadruple-click makes it rectangular block-wise.

For scrolling with a mouse wheel see scroll-mouse-wheel.

> Note<br><br>
> When enabling the mouse in a terminal, copy/paste will use the "* register if possible. See also 'clipboard'.

Related options:

<table>
<tr>
<td align="center">'mousefocus'</td>
<td>window focus follows mouse pointer</td>
</tr>
<tr>
<td align="center">'mousemodel'</td>
<td>what mouse button does which action</td>
</tr>
<tr>
<td align="center">'mousehide'</td>
<td>hide mouse pointer while typing text</td>
</tr>
<tr>
<td align="center">'selectmode'</td>
<td>whether to start Select mode or Visual mode</td>
</tr>
</table>

<br>

# mousefocus
### Type
boolean (default off)
### Scope
global
### Description
The window that the mouse pointer is on is automatically activated.<br>
When changing the window layout or window focus in another way, the mouse pointer is moved to the window with keyboard focus. Off is the default because it makes using the pull down menus a little goofy, as a pointer transit may activate a window unintentionally.

<br>

# mousehide
### Type
boolean (default on)
### Scope
global
 {only works in the GUI}
### Description
When on, the mouse pointer is hidden when characters are typed.<br>
The mouse pointer is restored when the mouse is moved.

<br>

# mousemodel
### Type
string (default "popup_setpos")
### Scope
global
### Description
Sets the model to use for the mouse. The name mostly specifies what the right mouse button is used for:

 extend Right mouse button extends a selection. This works
 like in an xterm.
 popup Right mouse button pops up a menu. The shifted left
 mouse button extends a selection. This works like
 with Microsoft Windows.
 popup_setpos Like "popup", but the cursor will be moved to the
 position where the mouse was clicked, and thus the
 selected operation will act upon the clicked object.
 If clicking inside a selection, that selection will
 be acted upon, i.e. no cursor move. This implies of
 course, that right clicking outside a selection will
 end Visual mode.

Overview of what button does what for each model:
mouse extend popup(_setpos)
 left click place cursor place cursor
 left drag start selection start selection
 shift-left search word extend selection
 right click extend selection popup menu (place cursor)
 right drag extend selection -
 middle click paste paste

In the "popup" model the right mouse button produces a pop-up menu.
Nvim creates a default popup-menu but you can redefine it.

Note that you can further refine the meaning of buttons with mappings.
See mouse-overview. But mappings are NOT used for modeless selection.

Example:
:map <S-LeftMouse> <RightMouse>
:map <S-LeftDrag> <RightDrag>
:map <S-LeftRelease> <RightRelease>
:map <2-S-LeftMouse> <2-RightMouse>
:map <2-S-LeftDrag> <2-RightDrag>
:map <2-S-LeftRelease> <2-RightRelease>
:map <3-S-LeftMouse> <3-RightMouse>
:map <3-S-LeftDrag> <3-RightDrag>
:map <3-S-LeftRelease> <3-RightRelease>
:map <4-S-LeftMouse> <4-RightMouse>
:map <4-S-LeftDrag> <4-RightDrag>
:map <4-S-LeftRelease> <4-RightRelease>
 Mouse commands requiring the CTRL modifier can be simulated by typing
 the "g" key before using the mouse:
 "g<LeftMouse>" is "<C-LeftMouse> (jump to tag under mouse click)
 "g<RightMouse>" is "<C-RightMouse> ("CTRL-T")

<br>

# mousemoveevent
### Type
boolean (default off)
### Scope
global
### Description
When on, mouse move events are delivered to the input queue and are available for mapping. The default, off, avoids the mouse movement overhead except when needed.

> Warning<br><br>Setting this option can make pending mappings to be aborted when the mouse is moved.

<br>

# mousescroll
### Type
string (default "ver:3,hor:6")
### Scope
global
### Description
This option controls the number of lines / columns to scroll by when
 scrolling with a mouse. The option is a comma separated list of parts.
 Each part consists of a direction and a count as follows:
 direction:count,direction:count
 Direction is one of either "hor" or "ver". "hor" controls horizontal
 scrolling and "ver" controls vertical scrolling. Count sets the amount
 to scroll by for the given direction, it should be a non negative
 integer. Each direction should be set at most once. If a direction
 is omitted, a default value is used (6 for horizontal scrolling and 3
 for vertical scrolling). You can disable mouse scrolling by using
 a count of 0.
 Example:
:set mousescroll=ver:5,hor:2
 Will make Nvim scroll 5 lines at a time when scrolling vertically, and
 scroll 2 columns at a time when scrolling horizontally.

<br>

# mouseshape
### Type
string (default "i:beam,r:beam,s:updown,sd:cross,
 m:no,ml:up-arrow,v:rightup-arrow")
### Scope
global
### Description
This option tells Vim what the mouse pointer should look like in
 different modes. The option is a comma-separated list of parts, much
 like used for 'guicursor'. Each part consist of a mode/location-list
 and an argument-list:
 mode-list:shape,mode-list:shape,..
 The mode-list is a dash separated list of these modes/locations:
 In a normal window:
 n Normal mode
 v Visual mode
 ve Visual mode with 'selection' "exclusive" (same as 'v',
 if not specified)
 o Operator-pending mode
 i Insert mode
 r Replace mode
 Others:
 c appending to the command-line
 ci inserting in the command-line
 cr replacing in the command-line
 m at the 'Hit ENTER' or 'More' prompts
 ml idem, but cursor in the last line
 e any mode, pointer below last window
 s any mode, pointer on a status line
 sd any mode, while dragging a status line
 vs any mode, pointer on a vertical separator line
 vd any mode, while dragging a vertical separator line
 a everywhere
 The shape is one of the following:
 avail name looks like
 w x arrow Normal mouse pointer
 w x blank no pointer at all (use with care!)
 w x beam I-beam
 w x updown up-down sizing arrows
 w x leftright left-right sizing arrows
 w x busy The system's usual busy pointer
 w x no The system's usual "no input" pointer
 x udsizing indicates up-down resizing
 x lrsizing indicates left-right resizing
 x crosshair like a big thin +
 x hand1 black hand
 x hand2 white hand
 x pencil what you write with
 x question big ?
 x rightup-arrow arrow pointing right-up
 w x up-arrow arrow pointing up
 x <number> any X11 pointer number (see X11/cursorfont.h)
 The "avail" column contains a 'w' if the shape is available for Win32,
 x for X11.
 Any modes not specified or shapes not available use the normal mouse
 pointer.
 Example:
:set mouseshape=s:udsizing,m:no
 will make the mouse turn to a sizing arrow over the status lines and
 indicate no input when the hit-enter prompt is displayed (since
 clicking the mouse has no effect in this state.)

<br>

# mousetime
### Type
number (default 500)
### Scope
global
### Description
Defines the maximum time in msec between two mouse clicks for the
 second click to be recognized as a multi click.