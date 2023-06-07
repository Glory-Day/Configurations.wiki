# allowrevins
#### Type
`boolean` (default `off`)
#### Scope
`global`
#### Description
Allow `CTRL-_` in Insert and Command-line mode. This is default off, to avoid that users that accidentally type `CTRL-_` instead of `SHIFT-_` get into reverse Insert mode, and don't know how to get out. See [revins](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-English-R#revins).

<br>

# ambiwidth
#### Type
`string` (default `"single"`)
#### Scope
`global`
#### Description
Tells Vim what to do with characters with East Asian Width Class Ambiguous (such as Euro, Registered Sign, Copyright Sign, Greek letters, Cyrillic letters).
	
There are currently two possible values:
|Value|Effect|
|:---:|:---|
|`"single"`|Use the same width as characters in US-ASCII. This is expected by most users.|
|`"double"`|Use twice the width of ASCII characters.|
	
The value `"double"` cannot be used if [listchars](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-English-L#listchars) or [fillchars](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-English-F#fillchars) contains a character that would be double width. These errors may also be given when calling `setcellwidths()`.

The values are overruled for characters specified with `setcellwidths()`.
	
There are a number of CJK fonts for which the width of glyphs for those characters are solely based on how many octets they take in legacy/traditional CJK encodings. In those encodings, Euro, Registered sign, Greek/Cyrillic letters are represented by two octets, therefore those fonts have `wide` glyphs for them. This is also true of some line drawing characters used to make tables in text file. Therefore, when a CJK font is used for GUI Vim or Vim is running inside a terminal (emulators) that uses a CJK font (or Vim is run inside an xterm invoked with `-cjkwidth` option.), this option should be set to `"double"` to match the width perceived by Vim with the width of glyphs in the font. Perhaps it also has to be set to `"double"` under CJK MS-Windows when the system locale is set to one of CJK locales.

<br>

# autochdir
#### Type
`boolean` (default `off`)
#### Scope
`global`
#### Description
When on, Vim will change the current working directory whenever you open a file, switch buffers, delete a buffer or open/close a window. It will change to the directory containing the file which was opened or selected. When a buffer has no name it also has no directory, thus the current directory won't change when navigating to it.

<br>

# arabic
#### Type
`boolean` (default `off`)
#### Scope
`local to window`
#### Description
This option can be set to start editing Arabic text.
	
Setting this option will :
+ Set the [rightleft](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-English-R#rightleft) option, unless [termbidi](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-English-T#termbidi) is set.
+ Set the [arabicshape](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-English-A#arabicshape) option, unless [termbidi](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-English-T#termbidi) is set.
+ Set the [keymap](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-English-K#keymap) option to [arabic](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-English-A#arabic); in Insert mode `CTRL-^` toggles between typing English and Arabic key mapping.
+ Set the [delcombine](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-English-D#delcombine) option
	
Resetting this option will :
+ Reset the [rightleft](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-English-R#rightleft) option.
+ Disable the use of [keymap](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-English-K#keymap) (without changing its value). Note that [arabicshape](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-English-A#arabicshape) and [delcombine](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-English-D#delcombine) are not reset (it is a global option).

<br>

# arabicshape
#### Type
`boolean` (default `on`)
#### Scope
`global`
#### Description
When on and [termbidi](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-English-T#termbidi) is off, the required visual character corrections that need to take place for displaying the Arabic language take effect. Shaping, in essence, gets enabled.

The term is a broad one which encompasses:
1. The changing/morphing of characters based on their location within a word (initial, medial, final and stand-alone).
2. The enabling of the ability to compose characters
3. The enabling of the required combining of some characters

When disabled the display shows each character's true stand-alone form.

<br>

# autochdir
#### Type
`boolean` (default `off`)
#### Scope
`global`
#### Description
When on, Vim will change the current working directory whenever you open a file, switch buffers, delete a buffer or open/close a window.

It will change to the directory containing the file which was opened or selected. When a buffer has no name it also has no directory, thus the current directory won't change when navigating to it.

<br>

# autoindent
#### Type
`boolean` (default `on`)
#### Scope
`local to buffer`
#### Description
Copy indent from current line when starting a new line (typing `CR` in Insert mode or when using the `o` or `O` command). If you do not type anything on the new line except `BS` or `CTRL-D` and then type `Esc`, `CTRL-O` or `CR`, the indent is deleted again. Moving the cursor to another line has the same effect, unless the `I` flag is included in [cpopions](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-English-C#cpopions).

When [autoindent](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-English-A#autoindent) is `on`, formatting (with the `gq` command or when you reach [textwidth](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-English-T#textwidth) in `Insert-mode`) uses the indentation of the first line.

When [smartindent](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-English-S#smartindent) or [cindent](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-English-C#cindent) is on the indent is changed in a different way.

<br>

# autoread
#### Type
`boolean` (default `on`)
#### Scope
`global` or `local to buffer` (global-local)
#### Description
When a file has been detected to have been changed outside of Vim and it has not been changed inside of Vim, automatically read it again.

When the file has been deleted this is not done, so you have the text from before it was deleted. When it appears again then it is read.

<br>

# autowrite
#### Type
`boolean` (default `off`)
#### Scope
`global`
#### Description
Write the contents of the file, if it has been modified, on each `:next`, `:rewind`, `:last`, `:first`, `:previous`, `:stop`, `:suspend`, `:tag`, `:!`, `:make`, `CTRL-]` and `CTRL-^` command; and when a `:buffer`, `CTRL-O`, `CTRL-I`, `A-Z0-9`, or `A-Z0-9` command takes one to another file.

A buffer is not written if it becomes hidden, e.g. when [bufhidden](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-English-B#bufhidden) is set to `"hide"` and `:next` is used.
	
Note that for some commands the [autowrite](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-English-A#autowrite) option is not used, see [autowriteall](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-English-A#autowriteall) for that.

Some buffers will not be written, specifically when [buftype](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-English-B#buftype) is `"nowrite"`, `"nofile"`, `"terminal"` or `"prompt"`.

<br>

# autowriteall
#### Type
`boolean` (default `off`)
#### Scope
`global`
#### Description
Like [autowrite](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-English-A#autowrite), but also used for commands `:edit`, `:enew`, `:quit`, `:qall`, `:exit`, `:xit`, `:recover` and closing the Vim window. Setting this option also implies that Vim behaves like [autowrite](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-English-A#autowrite) has been set.
