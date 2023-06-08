# casemap
### Type
`string` (default `"internal,keepascii"`)
### Scope
`global`
### Description
Specifies details about changing the case of letters.

It may contain these words, separated by a comma:

|Value|Effect|
|:---:|:---|
|`"internal"`|Use internal case mapping functions, the current locale does not change the case mapping. When "internal" is omitted, the towupper() and towlower() system library functions are used when available.|
|`"keepascii"`|For the ASCII characters (0x00 to 0x7f) use the US case mapping, the current locale is not effective. This probably only matters for Turkish.|

<br>

# cdhome
### Type
`boolean` (default `off`)
### Scope
`global`
### Description
When on, [:cd](https://neovim.io/doc/user/editing.html#%3Acd), [:tcd](https://neovim.io/doc/user/editing.html#%3Atcd) and [:lcd](https://neovim.io/doc/user/editing.html#%3Alcd) without an argument changes the current working directory to the [$HOME](https://neovim.io/doc/user/options.html#%24HOME) directory like in Unix. When off, those commands just print the current directory name. On Unix this option has no effect.

<br>

# cdpath
### Type
`string` (default `equivalent to $CDPATH` or `",,"`)
### Scope
`global`
### Description
This is a list of directories which will be searched when using the [:cd](https://neovim.io/doc/user/editing.html#%3Acd), [:tcd](https://neovim.io/doc/user/editing.html#%3Atcd) and [:lcd](https://neovim.io/doc/user/editing.html#%3Alcd) commands, provided that the directory being searched for has a relative path, not an absolute part starting with "/", "./" or "../", the [`cdpath`](https://neovim.io/doc/user/options.html#'cdpath') option is not used then.

The ['cdpath'](https://neovim.io/doc/user/options.html#'cdpath') option's value has the same form and semantics as ['path'](https://neovim.io/doc/user/options.html#'path').  Also see [file-searching](https://neovim.io/doc/user/editing.html#file-searching). The default value is taken from $CDPATH, with a "," prepended to look in the current directory first. If the default value taken from $CDPATH is not what you want, include a modified version of the following command in your vimrc file to
 override it:

```vim
:let &cdpath = ',' .. substitute(substitute($CDPATH, '[, ]', '\\\0', 'g'), ':', ',', 'g')
```

This option cannot be set from a [modeline](https://neovim.io/doc/user/options.html#modeline) or in the [sandbox](https://neovim.io/doc/user/eval.html#sandbox), for security reasons. (parts of ['cdpath'](https://neovim.io/doc/user/options.html#'cdpath') can be passed to the shell to expand file names). 'cedit'

<br>

# cedit
### Type
`string` (default `CTRL-F`)
### Scope
`global`
### Description
The key used in Command-line Mode to open the command-line window. Only non-printable keys are allowed. The key can be specified as a single character, but it is difficult to type. The preferred way is to use the <> notation.  Examples:

```vim
:exe "set cedit=\<C-Y>"
:exe "set cedit=\<Esc>"
```

[Nvi](https://neovim.io/doc/user/intro.html#Nvi) also has this option, but it only uses the first character. See [cmdwin](https://neovim.io/doc/user/cmdline.html#cmdwin). 'channel'

<br>

# channel
### Type
`number` (default `0`)
### Scope
`local to buffer`
### Description
[channel](https://neovim.io/doc/user/channel.html#channel) connected to the buffer, or 0 if no channel is connected. In a [:terminal](https://neovim.io/doc/user/various.html#%3Aterminal) buffer this is the terminal channel. Read-only.

<br>

# charconvert
### Type
`string` (default `""`)
### Scope
`global`
### Description
An expression that is used for character encoding conversion.  It is evaluated when a file that is to be read or has been written has a different encoding from what is desired.

['charconvert'](https://neovim.io/doc/user/options.html#'charconvert') is not used when the internal iconv() function is supported and is able to do the conversion.  Using iconv() is preferred, because it is much faster.

['charconvert'](https://neovim.io/doc/user/options.html#'charconvert') is not used when reading stdin [--](https://neovim.io/doc/user/starting.html#--), because there is no file to convert from.  You will have to save the text in a file first.

The expression must return zero, false or an empty string for success, non-zero or true for failure. See [encoding-names](https://neovim.io/doc/user/mbyte.html#encoding-names) for possible encoding names. Additionally, names given in ['fileencodings'](https://neovim.io/doc/user/options.html#'fileencodings') and ['fileencoding'](https://neovim.io/doc/user/options.html#'fileencoding') are used. Conversion between "latin1", "unicode", "ucs-2", "ucs-4" and "utf-8" is done internally by Vim, ['charconvert'](https://neovim.io/doc/user/options.html#'charconvert') is not used for this. Also used for Unicode conversion.

Example:

```vim
set charconvert=CharConvert()
fun CharConvert()
  system("recode "
        \ .. v:charconvert_from .. ".." .. v:charconvert_to
        \ .. " <" .. v:fname_in .. " >" .. v:fname_out)
  return v:shell_error
endfun
```

 The related Vim variables are:

<table>
	<tr>
		<td>v:charconvert_from</td>
		<td>name of the current encoding</td>
	</tr>
	<tr>
		<td>v:charconvert_to</td>
		<td>name of the desired encoding</td>
	</tr>
	<tr>
		<td>v:fname_in</td>
		<td>nameof the input file</td>
	</tr>
	<tr>
		<td>v:fname_out</td>
		<td>name of the output file</td>
	</tr>
</table>

Note that v:fname_in and v:fname_out will never be the same.

This option cannot be set from a [modeline](https://neovim.io/doc/user/options.html#modeline) or in the [sandbox](https://neovim.io/doc/user/eval.html#sandbox), for security reasons.

<br>

# cindent
### Type
`boolean` (default `off`)
### Scope
`local to buffer`
### Description
Enables automatic C program indenting.  See ['cinkeys'](https://neovim.io/doc/user/options.html#'cinkeys') to set the keys that trigger reindenting in insert mode and ['cinoptions'](https://neovim.io/doc/user/options.html#'cinoptions') to set your preferred indent style. If ['indentexpr'](https://neovim.io/doc/user/options.html#'indentexpr') is not empty, it overrules ['cindent'](https://neovim.io/doc/user/options.html#'cindent'). If ['lisp'](https://neovim.io/doc/user/options.html#'lisp') is not on and both ['indentexpr'](https://neovim.io/doc/user/options.html#'indentexpr') and ['equalprg'](https://neovim.io/doc/user/options.html#'equalprg') are empty, the "=" operator indents using this algorithm rather than calling an external program.

See [C-indenting](https://neovim.io/doc/user/indent.html#C-indenting). When you don't like the way ['cindent'](https://neovim.io/doc/user/options.html#'cindent') works, try the ['smartindent'](https://neovim.io/doc/user/options.html#'smartindent') option or ['indentexpr'](https://neovim.io/doc/user/options.html#'indentexpr').

<br>

# cinkeys
### Type
`string` (default `"0{,0},0),0],:,0#,!^F,o,O,e"`)
### Scope
`local to buffer`
### Description
A list of keys that, when typed in Insert mode, cause reindenting of the current line.  Only used if ['cindent'](https://neovim.io/doc/user/options.html#'cindent') is on and ['indentexpr'](https://neovim.io/doc/user/options.html#'indentexpr') is empty.

For the format of this option see [cinkeys-format](https://neovim.io/doc/user/indent.html#cinkeys-format). See [C-indenting](https://neovim.io/doc/user/indent.html#C-indenting).

<br>

# cinoptions
### Type
`string` (default `""`)
### Scope
`local to buffer`
### Description
The ['cinoptions'](https://neovim.io/doc/user/options.html#'cinoptions') affect the way ['cindent'](https://neovim.io/doc/user/options.html#'cindent') reindents lines in a C program.  See [cinoptions-values](https://neovim.io/doc/user/indent.html#cinoptions-values) for the values of this option, and [C-indenting](https://neovim.io/doc/user/indent.html#C-indenting) for info on C indenting in general.

<br>

# cinwords
### Type
`string` (default `"if,else,while,do,for,switch"`)
### Scope
`local to buffer`
### Description
These keywords start an extra indent in the next line when ['smartindent'](https://neovim.io/doc/user/options.html#'smartindent') or ['cindent'](https://neovim.io/doc/user/options.html#'cindent') is set.  For ['cindent'](https://neovim.io/doc/user/options.html#'cindent') this is only done at an appropriate place (inside {}).

Note that ['ignorecase'](https://neovim.io/doc/user/options.html#'ignorecase') isn't used for ['cinwords'](https://neovim.io/doc/user/options.html#'cinwords').  If case doesn't matter, include the keyword both the uppercase and lowercase: "if,If,IF".

<br>

# cinscopedecls
### Type
`string` (default `"public,protected,private"`)
### Scope
`local to buffer`
### Description
Keywords that are interpreted as a C++ scope declaration by [cino-g](https://neovim.io/doc/user/indent.html#cino-g). Useful e.g. for working with the Qt framework that defines additional scope declarations "signals", "public slots" and "private slots":

```vim
set cinscopedecls+=signals,public\ slots,private\ slots
```

<br>

# clipboard
### Type
`string` (default `""`)
### Scope
`global`
### Description
This option is a list of comma-separated names.
These names are recognized:

|Value|Effect|
|:---:|:---|
|unnamed|unnamed When included, Vim will use the clipboard register "*" for all yank, delete, change and put operations which would normally go to the unnamed register.  When a register is explicitly specified, it will always be used regardless of whether "unnamed" is in ['clipboard'](https://neovim.io/doc/user/options.html#'clipboard') or not.  The [clipboard](https://neovim.io/doc/user/provider.html#clipboard) register can always be explicitly accessed using the "* notation.  Also see clipboard.|
|unnamedplus|unnamedplus A variant of the "unnamed" flag which uses the clipboard register "+" ([quoteplus](https://neovim.io/doc/user/provider.html#quoteplus)) instead of register "*" for all yank, delete, change and put operations which would normally go to the unnamed register.  When "unnamed" is also included to the option, yank and delete operations (but not put) will additionally copy the text into register "*". See [clipboard](https://neovim.io/doc/user/provider.html#clipboard).|

<br>

# cmdheight
### Type
`number` (default `1`)
### Scope
`global` or `local to tab page`
### Description
Number of screen lines to use for the command-line.  Helps avoiding [hit-enter](https://neovim.io/doc/user/message.html#hit-enter) prompts.

The value of this option is stored with the tab page, so that each tab page can have a different value.

When ['cmdheight'](https://neovim.io/doc/user/options.html#'cmdheight') is zero, there is no command-line unless it is being used.  The command-line will cover the last line of the screen when shown.

> WARNING<br>
> 
> cmdheight=0 is considered experimental. Expect some unwanted behaviour. Some ['shortmess'](https://neovim.io/doc/user/options.html#'shortmess') flags and similar mechanism might fail to take effect, causing unwanted hit-enter prompts.  Some informative messages, both from Nvim itself and plugins, will not be displayed.

<br>

# cmdwinheight
### Type
`number` (default `7`)
### Scope
`global`
### Description
Number of screen lines to use for the command-line window. [cmdwin](https://neovim.io/doc/user/cmdline.html#cmdwin)

<br>

# colorcolumn
### Type
`string` (default `""`)
### Scope
`local to window`
### Description
['colorcolumn'](https://neovim.io/doc/user/options.html#'colorcolumn') is a comma-separated list of screen columns that are highlighted with ColorColumn [hl-ColorColumn](https://neovim.io/doc/user/syntax.html#hl-ColorColumn).  Useful to align text.  Will make screen redrawing slower.

The screen column can be an absolute number, or a number preceded with '+' or '-', which is added to or subtracted from ['textwidth'](https://neovim.io/doc/user/options.html#'textwidth').

```vim
:set cc=+1  " highlight column after 'textwidth'
:set cc=+1,+2,+3  " highlight three columns after 'textwidth'
:hi ColorColumn ctermbg=lightgrey guibg=lightgrey
```

When ['textwidth'](https://neovim.io/doc/user/options.html#'textwidth') is zero then the items with '-' and '+' are not used.

A maximum of 256 columns are highlighted.

<br>

# columns
### Type
`number` (default `80` or `terminal width`)
### Scope
`global`
### Description
Number of columns of the screen.  Normally this is set by the terminal initialization and does not have to be set by hand.

When Vim is running in the GUI or in a resizable window, setting this option will cause the window size to be changed.  When you only want to use the size for the GUI, put the command in your [ginit.vim](https://neovim.io/doc/user/gui.html#ginit.vim) file.

When you set this option and Vim is unable to change the physical number of columns of the display, the display may be messed up.  For the GUI it is always possible and Vim limits the number of columns to what fits on the screen.  You can use this command to get the widest window possible:

```vim
:set columns=9999
```

Minimum value is 12, maximum value is 10000.

<br>

# comments
### Type
`string` (default `"s1:/*,mb:*,ex:*/,://,b:#,:%,:XCOMM,n:>,fb:-"`)
### Scope
`local to buffer`
### Description
A comma-separated list of strings that can start a comment line.  See [format-comments](https://neovim.io/doc/user/change.html#format-comments).  See [option-backslash](https://neovim.io/doc/user/options.html#option-backslash) about using backslashes to insert a space.

<br>

# commentstring
### Type
`string` (default `""`)
### Scope
`local to buffer`
### Description
A template for a comment.  The "%s" in the value is replaced with the comment text.  For example, C uses "/*%s*/". Currently only used to add markers for folding, see [fold-marker](https://neovim.io/doc/user/fold.html#fold-marker).

<br>

# complete
### Type
`string` (default `".,w,b,u,t"`)
### Scope
`local to buffer`
### Description
This option specifies how keyword completion [ins-completion](https://neovim.io/doc/user/insert.html#ins-completion) works when CTRL-P or CTRL-N are used.  It is also used for whole-line completion [i_CTRL-X_CTRL-L](https://neovim.io/doc/user/insert.html#i_CTRL-X_CTRL-L).  It indicates the type of completion and the places to scan.  It is a comma-separated list of flags:

<table>
	<thead>
		<tr>
			<td align="center"><b>Flag</b></td>
			<td><b>Effect</b></td>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td align="center">.</td>
			<td>
				scan the current buffer (['wrapscan'](https://neovim.io/doc/user/options.html#'wrapscan') is ignored)
			</td>
		</tr>
		<tr>
			<td align="center">w</td>
			<td>
				scan buffers from other windows
			</td>
		</tr>
		<tr>
			<td align="center">b</td>
			<td>
				scan other loaded buffers that are in the buffer list
			</td>
		</tr>
		<tr>
			<td align="center">u</td>
			<td>
				scan the unloaded buffers that are in the buffer list
			</td>
		</tr>
		<tr>
			<td align="center">U</td>
			<td>
				scan the buffers that are not in the buffer list
			</td>
		</tr>
		<tr>
			<td align="center">k</td>
			<td>
				scan the files given with the ['dictionary'](https://neovim.io/doc/user/options.html#'dictionary') option
			</td>
		</tr>
		<tr>
			<td align="center">kspell</td>
			<td>
				use the currently active spell checking [spell](https://neovim.io/doc/user/spell.html#spell)
			</td>
		</tr>
		<tr>
			<td align="center">k{dict}</td>
			<td>
				<p>scan the file {dict}.  Several "k" flags can be given, patterns are valid too.</p>
				<p>For example:</p>
				<pre><code class="language-vim"><span class="hljs-attribute">:set cpt=k/usr/dict/*,k~/spanish<span></code></pre>
			</td>
		</tr>
		<tr>
			<td align="center">s</td>
			<td>
				scan the files given with the ['thesaurus'](https://neovim.io/doc/user/options.html#'thesaurus') option
			</td>
		</tr>
		<tr>
			<td align="center">s{tsr}</td>
			<td>
				scan the file {tsr}.  Several "s" flags can be given, patterns are valid too.
			</td>
		</tr>
		<tr>
			<td align="center">i</td>
			<td>
				scan current and included files
			</td>
		</tr>
		<tr>
			<td align="center">d</td>
			<td>
				scan current and included files for defined name or macro [i_CTRL-X_CTRL-D](https://neovim.io/doc/user/insert.html#i_CTRL-X_CTRL-D)
			</td>
		</tr>
		<tr>
			<td align="center">]</td>
			<td>
				tag completion
			</td>
		</tr>
		<tr>
			<td align="center">t</td>
			<td>
				same as "]"
			</td>
		</tr>
	</tbody>
</table>

Unloaded buffers are not loaded, thus their autocmds [:autocmd](https://neovim.io/doc/user/autocmd.html#%3Aautocmd) are not executed, this may lead to unexpected completions from some files (gzipped files for example).  Unloaded buffers are not scanned for whole-line completion.

As you can see, CTRL-N and CTRL-P can be used to do any ['iskeyword'](https://neovim.io/doc/user/options.html#'iskeyword')-based expansion (e.g., dictionary [i_CTRL-X_CTRL-K](https://neovim.io/doc/user/insert.html#i_CTRL-X_CTRL-K), included patterns [i_CTRL-X_CTRL-I](https://neovim.io/doc/user/insert.html#i_CTRL-X_CTRL-I), tags [i_CTRL-X_CTRL-]](https://neovim.io/doc/user/insert.html#i_CTRL-X_CTRL-%5D) and normal expansions).

<br>

# completefunc
### Type
`string` (default `""`)
### Scope
`local to buffer`
### Description
This option specifies a function to be used for Insert mode completion with CTRL-X CTRL-U. [i_CTRL-X_CTRL-U](https://neovim.io/doc/user/insert.html#i_CTRL-X_CTRL-U)

See [complete-functions](https://neovim.io/doc/user/insert.html#complete-functions) for an explanation of how the function is invoked and what it should return.  The value can be the name of a function, a [lambda](https://neovim.io/doc/user/eval.html#lambda) or a [Funcref](https://neovim.io/doc/user/eval.html#Funcref). See [option-value-function](https://neovim.io/doc/user/options.html#option-value-function) for more information.

This option cannot be set from a [modeline](https://neovim.io/doc/user/options.html#modeline) or in the [sandbox](https://neovim.io/doc/user/eval.html#sandbox), for security reasons.

<br>

# completeslash
### Type
`string` (default `""`)
### Scope
`local to buffer` {only for MS-Windows}
### Description
- When this option is set it overrules ['shellslash'](https://neovim.io/doc/user/options.html#'shellslash') for completion:
- When this option is set to "slash", a forward slash is used for path completion in insert mode. This is useful when editing HTML tag, or Makefile with ['noshellslash'](https://neovim.io/doc/user/options.html#'noshellslash') on MS-Windows.
- When this option is set to "backslash", backslash is used. This is useful when editing a batch file with ['shellslash'](https://neovim.io/doc/user/options.html#'shellslash') set on MS-Windows.
- When this option is empty, same character is used as for ['shellslash'](https://neovim.io/doc/user/options.html#'shellslash'). For Insert mode completion the buffer-local value is used. For command line completion the global value is used.

<br>

# completeopt
### Type
`string` (default `"menu,preview"`)
### Scope
`global`
### Description
A comma-separated list of options for Insert mode completion [ins-completion](https://neovim.io/doc/user/insert.html#ins-completion).

The supported values are:

|Value|Effect|
|:---:|:---|
|`"menu"`|Use a popup menu to show the possible completions.  The menu is only shown when there is more than one match and sufficient colors are available.  [ins-completion-menu](https://neovim.io/doc/user/insert.html#ins-completion-menu)|
|`"menuone"`|Use the popup menu also when there is only one match. Useful when there is additional information about the match, e.g., what file it comes from.|
|`"longest"`|Only insert the longest common text of the matches.  If the menu is displayed you can use CTRL-L to add more characters.  Whether case is ignored depends on the kind of completion.  For buffer text the ['ignorecase'](https://neovim.io/doc/user/options.html#'ignorecase') option is used.|
|`"preview"`|Show extra information about the currently selected completion in the preview window.  Only works in combination with "menu" or "menuone".|
|`"noinsert"`|Do not insert any text for a match until the user selects a match from the menu. Only works in combination with "menu" or "menuone". No effect if "longest" is present.|
|`"noselect"`|Do not select a match in the menu, force the user to select one from the menu. Only works in combination with "menu" or "menuone".|

<br>

# concealcursor
### Type
`string` (default `""`)
### Scope
`local to window`
### Description
Sets the modes in which text in the cursor line can also be concealed.
When the current mode is listed then concealing happens just like in other lines.

|Value|Effect|
|:---:|:---|
|`"n"`|`Normal-mode`|
|`"v"`|`Visual-mode`|
|`"i"`|`Insert-mode`|
|`"c"`|Command line editing, for ['incsearch'](https://neovim.io/doc/user/options.html#'incsearch')|

'v' applies to all lines in the Visual area, not only the cursor.

A useful value is "nc".  This is used in help files.  So long as you are moving around text is concealed, but when starting to insert text or selecting a Visual area the concealed text is displayed, so that you can see what you are doing.

Keep in mind that the cursor position is not always where it's displayed.  E.g., when moving vertically it may change column.

<br>

# conceallevel
### Type
`number` (default `0`)
### Scope
`local to window`
### Description
Determine how text with the "conceal" syntax attribute [:syn-conceal](https://neovim.io/doc/user/syntax.html#%3Asyn-conceal) is shown:

|Value|Effect|
|:---:|:---|
|`0`|Text is shown normally|
|`1`|Each block of concealed text is replaced with one character.  If the syntax item does not have a custom replacement character defined (see [:syn-cchar](https://neovim.io/doc/user/syntax.html#%3Asyn-cchar)) the character defined in ['listchars'](https://neovim.io/doc/user/options.html#'listchars') is used. It is highlighted with the "Conceal" highlight group.|
|`2`|Concealed text is completely hidden unless it has a custom replacement character defined (see [:syn-cchar](https://neovim.io/doc/user/syntax.html#%3Asyn-cchar)).|
|`3`|Concealed text is completely hidden.|

> **Note**<br>
>
> in the cursor line concealed text is not hidden, so that you can edit and copy the text.  This can be changed with the ['concealcursor'](https://neovim.io/doc/user/options.html#'concealcursor') option.

<br>

# confirm
### Type
`boolean` (default `off`)
### Scope
`global`
### Description
When ['confirm'](https://neovim.io/doc/user/options.html#'confirm') is on, certain operations that would normally fail because of unsaved changes to a buffer, e.g. ":q" and ":e", instead raise a dialog asking if you wish to save the current file(s).  You can still use a ! to unconditionally [abandon](https://neovim.io/doc/user/editing.html#abandon) a buffer.

If ['confirm'](https://neovim.io/doc/user/options.html#'confirm') is off you can still activate confirmation for one command only (this is most useful in mappings) with the [:confirm](https://neovim.io/doc/user/editing.html#%3Aconfirm) command.

Also see the [confirm()](https://neovim.io/doc/user/builtin.html#confirm()) function and the 'v' flag in ['guioptions'](https://neovim.io/doc/user/options.html#'guioptions').

<br>

# copyindent
### Type
`boolean` (default `off`)
### Scope
`local to buffer`
### Description
Copy the structure of the existing lines indent when autoindenting a new line.  Normally the new indent is reconstructed by a series of tabs followed by spaces as required (unless ['expandtab'](https://neovim.io/doc/user/options.html#'expandtab') is enabled, in which case only spaces are used).  Enabling this option makes the new line copy whatever characters were used for indenting on the existing line.  ['expandtab'](https://neovim.io/doc/user/options.html#'expandtab') has no effect on these characters, a Tab remains a Tab.  If the new indent is greater than on the existing line, the remaining space is filled in the normal manner.

See ['preserveindent'](https://neovim.io/doc/user/options.html#'preserveindent').

<br>

# cpoptions
### Type
`string` (default `"aABceFs_"`)
### Scope
`global`
### Description
A sequence of single character flags.  When a character is present this indicates Vi-compatible behavior.  This is used for things where
 not being Vi-compatible is mostly or sometimes preferred. ['cpoptions'](https://neovim.io/doc/user/options.html#'cpoptions') stands for "compatible-options".

Commas can be added for readability.

To avoid problems with flags that are added in the future, use the "+=" and "-=" feature of ":set" [add-option-flags](https://neovim.io/doc/user/options.html#add-option-flags).

<table>
	<thead>
		<tr>
			<td align="center">Value</td>
			<td>Effect</td>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td align="center">a</td>
			<td>
				When included, a ":read" command with a file name argument will set the alternate file name for the current window.
			</td>
		</tr>
		<tr>
			<td align="center">A</td>
			<td>
				When included, a ":write" command with a file name argument will set the alternate file name for the current window.
			</td>
		</tr>
		<tr>
			<td align="center">b</td>
			<td>
				<p>"\|" in a ":map" command is recognized as the end of the map command.  The '\' is included in the mapping, the text after the '|' is interpreted as the next command. Use a CTRL-V instead of a backslash to include the '|' in the mapping. Applies to all mapping, abbreviation, menu and autocmd commands.</p>
				<p>See also <a href="https://neovim.io/doc/user/map.html#map_bar">map_bar</a>.</p>
			</td>
		</tr>
		<tr>
			<td align="center">B</td>
			<td>
				<p>A backslash has no special meaning in mappings, abbreviations, user commands and the "to" part of the menu commands. Remove this flag to be able to use a backslash like a CTRL-V.</p>
				<p>For example, the command ":map X \<Esc>" results in X being mapped to:</p>
				<ul>
					<li>
						'B' included : "\^["  (^[ is a real <Esc>)
					</li>
					<li>
						'B' excluded : "<Esc>"  (5 characters)
					</li>
				</ul>
			</td>
		</tr>
		<tr>
			<td align="center">c</td>
			<td>
				<p>Searching continues at the end of any match at the cursor position, but not further than the start of the next line.  When not present searching continues one character from the cursor position.</p>
				<p>With 'c' "abababababab" only gets three matches when repeating "/abab", without 'c' there are five matches.</p>
			</td>
		</tr>
		<tr>
			<td align="center">C</td>
			<td>
				<p>Do not concatenate sourced lines that start with a backslash.</p>
				<p>See [line-continuation](https://neovim.io/doc/user/repeat.html#line-continuation).</p>
			</td>
		</tr>
		<tr>
			<td align="center">d</td>
			<td>
				Using "./" in the ['tags'](https://neovim.io/doc/user/options.html#'tags') option doesn't mean to use the tags file relative to the current file, but the tags file in the current directory.
			</td>
		</tr>
		<tr>
			<td align="center">D</td>
			<td>
				Can't use CTRL-K to ente[r](https://neovim.io/doc/user/change.html#r) a digraph a[f](https://neovim.io/doc/user/motion.html#f)[t](https://neovim.io/doc/user/motion.html#t)er `Normal-mode` commands with a character argument, like r, f and t.
			</td>
		</tr>
		<tr>
			<td align="center">e</td>
			<td>
				When executing a register with ":@r", always add a <CR> to the last line, also when the register is not linewise.  If this flag is not present, the register is not linewise and the last line does not end in a <CR>, then the last line is put on the command-line and can be edited before hitting <CR>.
			</td>
		</tr>
		<tr>
			<td align="center">E</td>
			<td>
				It is an error when using "y", "d", "c", "g~", "gu" or "gU" on an Empty region.  The operators only work when at least one character is to be operated on.  Example: This makes "y0" fail in the first column.
			</td>
		</tr>
		<tr>
			<td align="center">f</td>
			<td>
				When included, a ":read" command with a file name argument will set the file name for the current buffer, if the current buffer doesn't have a file name yet.
			</td>
		</tr>
		<tr>
			<td align="center">F</td>
			<td>
				<p>When included, a ":write" command with a file name argument will set the file name for the current buffer, if the current buffer doesn't have a file name yet.</p>
				<p>Also see [cpo-P](https://neovim.io/doc/user/options.html#cpo-P).</p>
			</td>
		</tr>
		<tr>
			<td align="center">i</td>
			<td>
				When included, interrupting the reading of a file will leave it modified.
			</td>
		</tr>
		<tr>
			<td align="center">I</td>
			<td>
				When moving the cursor up or down just after inserting indent for ['autoindent'](https://neovim.io/doc/user/options.html#'autoindent'), do not delete the indent.
			</td>
		</tr>
		<tr>
			<td align="center">J</td>
			<td>
				A [sentence](https://neovim.io/doc/user/motion.html#sentence) has to be followed by two spaces after the '.', '!' or '?'.  A <Tab> is not recognized as white space.
			</td>
		</tr>
		<tr>
			<td align="center">K</td>
			<td>
				Don't wait for a key code to complete when it is halfway through a mapping.  This breaks mapping <F1><F1> when only part of the second <F1> has been read.  It enables cancelling the mapping by typing <F1><Esc>.
			</td>
		</tr>
		<tr>
			<td align="center">l</td>
			<td>
				Backslash in a [] range in a search pattern is taken literally, only "\]", "\^", "\-" and "\\" are special. See [/[]](https://neovim.io/doc/user/pattern.html#%2F%5B%5D)
				<ul>
					<li>'l' included: "/[ \t]"  finds <Space>, '\' and 't'</li>
					<li>'l' excluded: "/[ \t]"  finds <Space> and <Tab></li>
				</ul>
			</td>
		</tr>
		<tr>
			<td align="center">L</td>
			<td>
				When the ['list'](https://neovim.io/doc/user/options.html#'list') option is set, ['wrapmargin'](https://neovim.io/doc/user/options.html#'wrapmargin'), ['textwidth'](https://neovim.io/doc/user/options.html#'textwidth'), ['softtabstop'](https://neovim.io/doc/user/options.html#'softtabstop') and Virtual Replace mode (see [gR](https://neovim.io/doc/user/change.html#gR)) count a <Tab> as two characters, instead of the normal behavior of a <Tab>.
			</td>
		</tr>
		<tr>
			<td align="center">m</td>
			<td>
				When included, a showmatch will always wait half a second.  When not included, a showmatch will wait half a second or until a character is typed.  ['showmatch'](https://neovim.io/doc/user/options.html#'showmatch')
			</td>
		</tr>
		<tr>
			<td align="center">M</td>
			<td>
				When excluded, "%" matching will take backslashes into account.  Thus in "( \( )" and "\( ( \)" the outer parenthesis match.  When included "%" ignores backslashes, which is Vi compatible.
			</td>
		</tr>
		<tr>
			<td align="center">n</td>
			<td>
				When included, the column used for ['number'](https://neovim.io/doc/user/options.html#'number') and ['relativenumber'](https://neovim.io/doc/user/options.html#'relativenumber') will also be used for text of wrapped lines.
			</td>
		</tr>
		<tr>
			<td align="center">o</td>
			<td>
				Line offset to search command is not remembered for next search.
			</td>
		</tr>
		<tr>
			<td align="center">O</td>
			<td>
				Don't complain if a file is being overwritten, even when it didn't exist when editing it.  This is a protection against a file unexpectedly created by someone else.  Vi didn't complain about this.
			</td>
		</tr>
		<tr>
			<td align="center">p</td>
			<td>
				Vi compatible Lisp indenting.  When not present, a slightly better algorithm is used.
			</td>
		</tr>
		<tr>
			<td align="center">P</td>
			<td>
				When included, a ":write" command that appends to a file will set the file name for the current buffer, if the current buffer doesn't have a file name yet and the 'F' flag is also included [cpo-F](https://neovim.io/doc/user/options.html#cpo-F).
			</td>
		</tr>
		<tr>
			<td align="center">q</td>
			<td>
				When joining multiple lines leave the cursor at the position where it would be when joining two lines.
			</td>
		</tr>
		<tr>
			<td align="center">r</td>
			<td>
				Redo ("." command) uses "/" to repeat a search command, instead of the actually used search string.
			</td>
		</tr>
		<tr>
			<td align="center">R</td>
			<td>
				Remove marks from filtered lines.  Without this flag marks are kept like [:keepmarks](https://neovim.io/doc/user/motion.html#%3Akeepmarks) was used.
			</td>
		</tr>
		<tr>
			<td align="center">s</td>
			<td>
				Set buffer options when entering the buffer for the first time.  This is like it is in Vim version 3.0. And it is the default.  If not present the options are set when the buffer is created.
			</td>
		</tr>
		<tr>
			<td align="center">S</td>
			<td >
				<p>Set buffer options always when entering a buffer (except ['readonly'](https://neovim.io/doc/user/options.html#'readonly'), ['fileformat'](https://neovim.io/doc/user/options.html#'fileformat'), ['filetype'](https://neovim.io/doc/user/options.html#'filetype') and ['syntax'](https://neovim.io/doc/user/options.html#'syntax')).  This is the (most) Vi compatible setting. The options are set to the values in the current buffer.  When you change an option and go to another buffer, the value is copied.  Effectively makes the buffer options global to all buffers.</p>
				<table>
					<tr>
						<td align="center">'s'</td>
						<td align="center">'S'</td>
						<td>copy buffer options</td>
					</tr>
					<tr>
						<td align="center">no</td>
						<td align="center">no</td>
						<td>when buffer created</td>
					</tr>
						<td align="center">yes</td>
						<td align="center">no</td>
						<td>when buffer first entered (default)</td>
					</tr>
					<tr>
						<td align="center">X</td>
						<td align="center">yes</td>
						<td>each time when buffer entered (vi comp.)</td>
					</tr>
				</table>
			</td>
		</tr>
		<tr>
			<td align="center">t</td>
			<td>
				Search pattern for the tag command is remembered for "n" command.  Otherwise Vim only puts the pattern in the history for search pattern, but doesn't change the last used search pattern.
			</td>
		</tr>
		<tr>
			<td align="center">u</td>
			<td>
				Undo is Vi compatible.  See [undo-two-ways](https://neovim.io/doc/user/undo.html#undo-two-ways).
			</td>
		</tr>
		<tr>
			<td align="center">v</td>
			<td>
				Backspaced characters remain visible on the screen in Insert mode.  Without this flag the characters are erased from the screen right away.  With this flag the screen newly typed text overwrites backspaced characters.
			</td>
		</tr>
		<tr>
			<td align="center">W</td>
			<td>
				Don't overwrite a readonly file.  When omitted, ":w!" overwrites a readonly file, if possible.
			</td>
		</tr>
		<tr>
			<td align="center">x</td>
			<td>
				<Esc> on the command-line executes the command-line. The default in Vim is to abandon the command-line, because <Esc> normally aborts a command.  [c_<Esc>](https://neovim.io/doc/user/cmdline.html#c_%3CEsc%3E)
			</td>
		</tr>
		<tr>
			<td align="center">X</td>
			<td>
				When using a count with "R" the replaced text is deleted only once.  Also when repeating "R" with "." and a count.
			</td>
		</tr>
		<tr>
			<td align="center">y</td>
			<td>
				A yank command can be redone with ".".  Think twice if you really want to use this, it may break some plugins, since most people expect "." to only repeat a change.
			</td>
		</tr>
		<tr>
			<td align="center">Z</td>
			<td>
				When using "w!" while the ['readonly'](https://neovim.io/doc/user/options.html#'readonly') option is set, don't reset ['readonly'](https://neovim.io/doc/user/options.html#'readonly').
			</td>
		</tr>
		<tr>
			<td align="center">!</td>
			<td>
				When redoing a filter command, use the last used external command, whatever it was.  Otherwise the last used -filter- command is used.
			</td>
		</tr>
		<tr>
			<td align="center">$</td>
			<td>
				<p>When making a change to one line, don't redisplay the line, but put a '$' at the end of the changed text.</p>
				<p>The changed text will be overwritten when you type the new text.  The line is redisplayed if you type any command that moves the cursor from the insertion point.</p>
			</td>
		</tr>
		<tr>
			<td align="center">%</td>
			<td>
				<p>Vi-compatible matching is done for the "%" command. Does not recognize "#if", "#endif", etc.</p>
				<p>Does not recognize "/*" and "*/".</p>
				<p>Parens inside single and double quotes are also counted, causing a string that contains a paren to disturb the matching.  For example, in a line like <code>if (strcmp("foo(", s))</code> the first paren does not match the last one.  When this flag is not included, parens inside single and double quotes are treated specially.  When matching a paren outside of quotes, everything inside quotes is ignored.  When matching a paren inside quotes, it will find the matching one (if there is one).  This works very well for C programs. This flag is also used for other features, such as C-indenting.</p>
			</td>
		</tr>
		<tr>
			<td align="center">+</td>
			<td>
				When included, a ":write file" command will reset the ['modified'](https://neovim.io/doc/user/options.html#'modified') flag of the buffer, even though the buffer itself may still be different from its file.
			</td>
		</tr>
		<tr>
			<td align="center">></td>
			<td>
				When appending to a register, put a line break before the appended text.
			</td>
		</tr>
		<tr>
			<td align="center">;</td>
			<td>
				When using [,](https://neovim.io/doc/user/motion.html#%2C) or [;](https://neovim.io/doc/user/motion.html#%3B) [t](https://neovim.io/doc/user/motion.html#t)o repeat the last t search and the cursor is right in front of the searched character, the cursor won't move. When not included, the cursor would skip over it and jump to the following occurrence.
			</td>
		</tr>
		<tr>
			<td align="center">_</td>
			<td>
				When using [cw](https://neovim.io/doc/user/change.html#cw) on a word, do not include the whitespace following the word in the motion.
			</td>
		</tr>
	</tbody>
</table>

<br>

# cursorbind
### Type
`boolean` (default `off`)
### Scope
`local to window`
### Description
When this option is set, as the cursor in the current window moves other cursorbound windows (windows that also have this option set) move their cursors to the corresponding line and column.  This option is useful for viewing the differences between two versions of a file (see ['diff'](https://neovim.io/doc/user/options.html#'diff')); in diff mode, inserted and deleted lines (though not characters within a line) are taken into account.

<br>

# cursorcolumn
### Type
`boolean` (default `off`)
### Scope
`local to window`
### Description
Highlight the screen column of the cursor with CursorColumn [hl-CursorColumn](https://neovim.io/doc/user/syntax.html#hl-CursorColumn).  Useful to align text.  Will make screen redrawing slower.

If you only want the highlighting in the current window you can use these autocommands:

```vim
au WinLeave * set nocursorline nocursorcolumn
au WinEnter * set cursorline cursorcolumn
```

<br>

# cursorline
### Type
`boolean` (default `off`)
### Scope
`local to window`
### Description
Highlight the text line of the cursor with CursorLine [hl-CursorLine](https://neovim.io/doc/user/syntax.html#hl-CursorLine). Useful to easily spot the cursor. Will make screen redrawing slower. When Visual mode is active the highlighting isn't used to make it easier to see the selected text.

<br>

# cursorlineopt
### Type
`string` (default `"number,line"`)
### Scope
`local to window`
### Description
Comma-separated list of settings for how ['cursorline'](https://neovim.io/doc/user/options.html#'cursorline') is displayed.
Valid values:

|Value|Effect|
|:---:|:---|
|`"line"`|Highlight the text line of the cursor with CursorLine [hl-CursorLine](https://neovim.io/doc/user/syntax.html#hl-CursorLine).|
|`"screenline"`|Highlight only the screen line of the cursor with CursorLine [hl-CursorLine](https://neovim.io/doc/user/syntax.html#hl-CursorLine).|
|`"number"`|Highlight the line number of the cursor with CursorLineNr [hl-CursorLineNr](https://neovim.io/doc/user/syntax.html#hl-CursorLineNr).|

Special value:
|Value|Effect|
|:---:|:---|
|`"both"`|Alias for the values `"line,number"`.|
|`"line"`|and `"screenline"` cannot be used together.|