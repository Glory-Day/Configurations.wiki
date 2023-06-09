# gdefault
### Type
boolean (default off)
### Scope
global
### Description
When on, the ":substitute" flag 'g' is default on. This means that
 all matches in a line are substituted instead of one. When a 'g' flag
 is given to a ":substitute" command, this will toggle the substitution
 of all or one match. See complex-change.
 command 'gdefault' on 'gdefault' off
 :s///  subst. all  subst. one
 :s///g  subst. one  subst. all
 :s///gg  subst. all  subst. one
 DEPRECATED: Setting this option may break plugins that are not aware
 of this option. Also, many users get confused that adding the /g flag
 has the opposite effect of that it normally does.

<br>

# grepformat
### Type
string (default "%f:%l:%m,%f:%l%m,%f %l%m")
### Scope
global
### Description
Format to recognize for the ":grep" command output.
 This is a scanf-like string that uses the same format as the
 'errorformat' option: see errorformat.

<br>

# grepprg
### Type
string (default "grep -n ",
 Unix: "grep -n $* /dev/null")
### Scope
global or local to buffer global-local
### Description
Program to use for the :grep command. This option may contain '%'
 and '#' characters, which are expanded like when used in a command-
 line. The placeholder "$*" is allowed to specify where the arguments
 will be included. Environment variables are expanded :set_env. See
 option-backslash about including spaces and backslashes.
 When your "grep" accepts the "-H" argument, use this to make ":grep"
 also work well with a single file:
:set grepprg=grep\ -nH
 Special value: When 'grepprg' is set to "internal" the :grep command
 works like :vimgrep, :lgrep like :lvimgrep, :grepadd like
 :vimgrepadd and :lgrepadd like :lvimgrepadd.
 See also the section :make_makeprg, since most of the comments there
 apply equally to 'grepprg'.
 This option cannot be set from a modeline or in the sandbox, for
 security reasons.
 'guicursor' 'gcr' E545 E546 E548 E549
'guicursor' 'gcr' string (default "n-v-c-sm:block,i-ci-ve:ver25,r-cr-o:hor20")
 global
 Configures the cursor style for each mode. Works in the GUI and many
 terminals. See tui-cursor-shape.
 To disable cursor-styling, reset the option:
:set guicursor=
 To enable mode shapes, "Cursor" highlight, and blinking:
:set guicursor=n-v-c:block,i-ci-ve:ver25,r-cr:hor20,o:hor50
 \,a:blinkwait700-blinkoff400-blinkon250-Cursor/lCursor
 \,sm:block-blinkwait175-blinkoff150-blinkon175
 The option is a comma-separated list of parts. Each part consists of a
 mode-list and an argument-list:
 mode-list:argument-list,mode-list:argument-list,..
 The mode-list is a dash separated list of these modes:
 n Normal mode
 v Visual mode
 ve Visual mode with 'selection' "exclusive" (same as 'v',
 if not specified)
 o Operator-pending mode
 i Insert mode
 r Replace mode
 c Command-line Normal (append) mode
 ci Command-line Insert mode
 cr Command-line Replace mode
 sm showmatch in Insert mode
 a all modes
 The argument-list is a dash separated list of these arguments:
 hor{N} horizontal bar, {N} percent of the character height
 ver{N} vertical bar, {N} percent of the character width
 block block cursor, fills the whole character
Only one of the above three should be present.
Default is "block" for each mode. blinkwait{N} cursor-blinkingblinkon{N} blinkoff{N} blink times for cursor: blinkwait is the delay before the cursor starts blinking, blinkon is the time that the cursor is shown and blinkoff is the time that the cursor is not shown. Times are in msec. When one of the numbers is zero, there is no blinking. E.g.:
:set guicursor=n:blinkon0
Default is "blinkon0" for each mode. {group-name} Highlight group that decides the color and font of the cursor. In the TUI:
inverse/reverse and no group-name are interpreted as "host-terminal default cursor colors" which typically means "inverted bg and fg colors".
ctermfg and guifg are ignored. {group-name}/{group-name} Two highlight group names, the first is used when no language mappings are used, the other when they are. language-mapping
 Examples of parts:
 n-c-v:block-nCursor In Normal, Command-line and Visual mode, use a
 block cursor with colors from the "nCursor"
 highlight group
 n-v-c-sm:block,i-ci-ve:ver25-Cursor,r-cr-o:hor20
 In Normal et al. modes, use a block cursor
 with the default colors defined by the host
 terminal. In Insert-likes modes, use
 a vertical bar cursor with colors from
 "Cursor" highlight group. In Replace-likes
 modes, use a underline cursor with
 default colors.
 i-ci:ver30-iCursor-blinkwait300-blinkon200-blinkoff150
 In Insert and Command-line Insert mode, use a
 30% vertical bar cursor with colors from the
 "iCursor" highlight group. Blink a bit
 faster.
 The 'a' mode is different. It will set the given argument-list for
 all modes. It does not reset anything to defaults. This can be used
 to do a common setting for all modes. For example, to switch off
 blinking: "a:blinkon0"
 Examples of cursor highlighting:
:highlight Cursor gui=reverse guifg=NONE guibg=NONE
:highlight Cursor gui=NONE guifg=bg guibg=fg

<br>

# guifont
### Type
string (default "")
### Scope
global
### Description
This is a list of fonts which will be used for the GUI version of Vim.
 In its simplest form the value is just one font name. When
 the font cannot be found you will get an error message. To try other
 font names a list can be specified, font names separated with commas.
 The first valid font is used.
 Spaces after a comma are ignored. To include a comma in a font name
 precede it with a backslash. Setting an option requires an extra
 backslash before a space and a backslash. See also
 option-backslash. For example:
:set guifont=Screen15,\ 7x13,font\\,with\\,commas
 will make Vim try to use the font "Screen15" first, and if it fails it
 will try to use "7x13" and then "font,with,commas" instead.
 If none of the fonts can be loaded, Vim will keep the current setting.
 If an empty font list is given, Vim will try using other resource
 settings (for X, it will use the Vim.font resource), and finally it
 will try some builtin default which should always be there ("7x13" in
 the case of X). The font names given should be "normal" fonts. Vim
 will try to find the related bold and italic fonts.
 For Win32 and Mac OS:
:set guifont=*
 will bring up a font requester, where you can pick the font you want.
 The font name depends on the GUI used.
 For Mac OSX you can use something like this:
:set guifont=Monaco:h10
 E236
 Note that the fonts must be mono-spaced (all characters have the same
 width).
 To preview a font on X11, you might be able to use the "xfontsel"
 program. The "xlsfonts" program gives a list of all available fonts.
 For the Win32 GUI E244 E245
takes these options in the font name: hXX - height is XX (points, can be floating-point) wXX - width is XX (points, can be floating-point) b - bold i - italic u - underline s - strikeout cXX - character set XX. Valid charsets are: ANSI, ARABIC, BALTIC, CHINESEBIG5, DEFAULT, EASTEUROPE, GB2312, GREEK, HANGEUL, HEBREW, JOHAB, MAC, OEM, RUSSIAN, SHIFTJIS, SYMBOL, THAI, TURKISH, VIETNAMESE ANSI and BALTIC. Normally you would use "cDEFAULT".
  Use a ':' to separate the options.
A '_' can be used in the place of a space, so you don't need to use backslashes to escape the spaces.
Examples:
:set guifont=courier_new:h12:w5:b:cRUSSIAN
:set guifont=Andale_Mono:h7.5:w4.5

<br>

# guifontwide
### Type
string (default "")
### Scope
global
### Description
Comma-separated list of fonts to be used for double-width characters.
 The first font that can be loaded is used.
 Note: The size of these fonts must be exactly twice as wide as the one
 specified with 'guifont' and the same height.
 When 'guifont' has a valid font and 'guifontwide' is empty Vim will
 attempt to set 'guifontwide' to a matching double-width font.

<br>

# guioptions
### Type
string (default "egmrLT"  (MS-Windows))
### Scope
global
### Description
This option only has an effect in the GUI version of Vim. It is a
 sequence of letters which describes what components and options of the
 GUI should be used.
 To avoid problems with flags that are added in the future, use the
 "+=" and "-=" feature of ":set" add-option-flags.
 Valid letters are as follows:
 guioptions_a 'go-a'
  'a' Autoselect: If present, then whenever VISUAL mode is started,
 or the Visual area extended, Vim tries to become the owner of
 the windowing system's global selection. This means that the
 Visually highlighted text is available for pasting into other
 applications as well as into Vim itself. When the Visual mode
 ends, possibly due to an operation on the text, or when an
 application wants to paste the selection, the highlighted text
 is automatically yanked into the "* selection register.
 Thus the selection is still available for pasting into other
 applications after the VISUAL mode has ended.
  If not present, then Vim won't become the owner of the
 windowing system's global selection unless explicitly told to
 by a yank or delete operation for the "* register.
 The same applies to the modeless selection.
 'go-P'
  'P' Like autoselect but using the "+ register instead of the "*
 register.
 'go-A'
  'A' Autoselect for the modeless selection. Like 'a', but only
 applies to the modeless selection.
  'guioptions'  autoselect Visual autoselect modeless
 "" - -
 "a" yes yes
 "A" - yes
 "aA" yes yes
 'go-c'
  'c' Use console dialogs instead of popup dialogs for simple
 choices.
 'go-d'
  'd' Use dark theme variant if available.
 'go-e'
  'e' Add tab pages when indicated with 'showtabline'.
 'guitablabel' can be used to change the text in the labels.
 When 'e' is missing a non-GUI tab pages line may be used.
 The GUI tabs are only supported on some systems, currently
 Mac OS/X and MS-Windows.
 'go-i'
  'i' Use a Vim icon.
 'go-m'
  'm' Menu bar is present.
 'go-M'
  'M' The system menu "$VIMRUNTIME/menu.vim" is not sourced. Note
 that this flag must be added in the vimrc file, before
 switching on syntax or filetype recognition (when the gvimrc
 file is sourced the system menu has already been loaded; the
 :syntax on and :filetype on commands load the menu too).
 'go-g'
  'g' Grey menu items: Make menu items that are not active grey. If
 'g' is not included inactive menu items are not shown at all.
 'go-T'
  'T' Include Toolbar. Currently only in Win32 GUI.
 'go-r'
  'r' Right-hand scrollbar is always present.
 'go-R'
  'R' Right-hand scrollbar is present when there is a vertically
 split window.
 'go-l'
  'l' Left-hand scrollbar is always present.
 'go-L'
  'L' Left-hand scrollbar is present when there is a vertically
 split window.
 'go-b'
  'b' Bottom (horizontal) scrollbar is present. Its size depends on
 the longest visible line, or on the cursor line if the 'h'
 flag is included. gui-horiz-scroll
 'go-h'
  'h' Limit horizontal scrollbar size to the length of the cursor
 line. Reduces computations. gui-horiz-scroll
 And yes, you may even have scrollbars on the left AND the right if
 you really want to :-). See gui-scrollbars for more information.
 'go-v'
  'v' Use a vertical button layout for dialogs. When not included,
 a horizontal layout is preferred, but when it doesn't fit a
 vertical layout is used anyway. Not supported in GTK 3.
 'go-p'
  'p' Use Pointer callbacks for X11 GUI. This is required for some
 window managers. If the cursor is not blinking or hollow at
 the right moment, try adding this flag. This must be done
 before starting the GUI. Set it in your gvimrc. Adding or
 removing it after the GUI has started has no effect.
 'go-k'
  'k' Keep the GUI window size when adding/removing a scrollbar, or
 toolbar, tabline, etc. Instead, the behavior is similar to
 when the window is maximized and will adjust 'lines' and
 'columns' to fit to the window. Without the 'k' flag Vim will
 try to keep 'lines' and 'columns' the same when adding and
 removing GUI components.

<br>

# guitablabel
### Type
string (default empty)
### Scope
global
### Description
When non-empty describes the text to use in a label of the GUI tab
 pages line. When empty and when the result is empty Vim will use a
 default label. See setting-guitablabel for more info.
 The format of this option is like that of 'statusline'.
 'guitabtooltip' is used for the tooltip, see below.
 The expression will be evaluated in the sandbox when set from a
 modeline, see sandbox-option.
 This option cannot be set in a modeline when 'modelineexpr' is off.
 Only used when the GUI tab pages line is displayed. 'e' must be
 present in 'guioptions'. For the non-GUI tab pages line 'tabline' is
 used.

<br>

# guitabtooltip
### Type
string (default empty)
### Scope
global
### Description
When non-empty describes the text to use in a tooltip for the GUI tab
 pages line. When empty Vim will use a default tooltip.
 This option is otherwise just like 'guitablabel' above.
 You can include a line break. Simplest method is to use :let:
:let &guitabtooltip = "line one\nline two"