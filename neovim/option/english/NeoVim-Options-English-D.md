# debug
### Type
string (default "")
### Scope
global
### Description
These values can be used: msg Error messages that would otherwise be omitted will be given anyway. throw Error messages that would otherwise be omitted will be given anyway and also throw an exception and set [v:errmsg](https://neovim.io/doc/user/eval.html#v%3Aerrmsg). beep A message will be given when otherwise only a beep would be produced.

The values can be combined, separated by a comma. "msg" and "throw" are useful for debugging ['foldexpr'](https://neovim.io/doc/user/options.html#'foldexpr'), ['formatexpr'](https://neovim.io/doc/user/options.html#'formatexpr') or ['indentexpr'](https://neovim.io/doc/user/options.html#'indentexpr').

<br>

# define
### Type
string (default "")
### Scope
global or local to buffer [global-local](https://neovim.io/doc/user/options.html#global-local)
### Description
Pattern to be used to find a macro definition. It is a search pattern, just like for the "/" command. This option is used for the commands like "[i" and "[d" [include-search](https://neovim.io/doc/user/tagsrch.html#include-search). The ['isident'](https://neovim.io/doc/user/options.html#'isident') option is used to recognize the defined name after the match: {match with 'define'}{non-ID chars}{defined name}{non-ID char}

See [option-backslash](https://neovim.io/doc/user/options.html#option-backslash) about inserting backslashes to include a space or backslash.

For C++ this value would be useful, to include const type declarations:

```vim
^\(#\s*define\|[a-z]*\s*const\s*[a-z]*\)
```

You can also use "\ze" just before the name and continue the pattern to check what is following. E.g. for Javascript, if a function is defined with func_name = function(args):

```vim
^\s*\ze\i\+\s*=\s*function(
```

If the function is defined with func_name : function() {...:

```vim
^\s*\ze\i\+\s*[:]\s*(*function\s*(
```

When using the ":set" command, you need to double the backslashes!
To avoid that use :let with a single quote string:

```vim
let &l:define = '^\s*\ze\k\+\s*=\s*function('
```

<br>

# delcombine
### Type
boolean (default off)
### Scope
global
### Description
If editing Unicode and this option is set, backspace and Normal mode "x" delete each combining character on its own. When it is off (the default) the character along with its combining characters are deleted.

> Note<br><br>
> When ['delcombine'](https://neovim.io/doc/user/options.html#'delcombine') is set "xx" may work differently from "2x"!
 
This is useful for Arabic, Hebrew and many other languages where one may have combining characters overtop of base characters, and want to remove only the combining ones.

<br>

# dictionary
### Type
string (default "")
### Scope
global or local to buffer [global-local](https://neovim.io/doc/user/options.html#global-local)
### Description
List of file names, separated by commas, that are used to lookup words for keyword completion commands [i_CTRL-X_CTRL-K](https://neovim.io/doc/user/insert.html#i_CTRL-X_CTRL-K). Each file should contain a list of words. This can be one word per line, or several words per line, separated by non-keyword characters (white space is preferred). Maximum line length is 510 bytes.

When this option is empty or an entry "spell" is present, and spell checking is enabled, words in the word lists for the currently active ['spelllang'](https://neovim.io/doc/user/options.html#'spelllang') are used. See [spell](https://neovim.io/doc/user/spell.html#spell).

To include a comma in a file name precede it with a backslash. Spaces after a comma are ignored, otherwise spaces are included in the file name. See [option-backslash](https://neovim.io/doc/user/options.html#option-backslash) about using backslashes.

This has nothing to do with the [Dictionary](https://neovim.io/doc/user/eval.html#Dictionary) variable type.

Where to find a list of words?
- BSD/macOS include the "/usr/share/dict/words" file.
- Try "apt install spell" to get the "/usr/share/dict/words" file on apt-managed systems (Debian/Ubuntu). The use of [:set+=](https://neovim.io/doc/user/options.html#%3Aset%2B%3D) and [:set-=](https://neovim.io/doc/user/options.html#%3Aset-%3D) is preferred when adding or removing directories from the list. This avoids problems when a future version uses another default. Backticks cannot be used in this option for security reasons.

<br>

# diff
### Type
boolean (default off)
### Scope
local to window
### Description
Join the current window in the group of windows that shows differences between files. See [diff-mode](https://neovim.io/doc/user/diff.html#diff-mode).

<br>

# diffexpr
### Type
string (default "")
### Scope
global
### Description
Expression which is evaluated to obtain a diff file (either ed-style or unified-style) from two versions of a file. See [diff-diffexpr](https://neovim.io/doc/user/diff.html#diff-diffexpr).

This option cannot be set from a [modeline](https://neovim.io/doc/user/options.html#modeline) or in the [sandbox](https://neovim.io/doc/user/eval.html#sandbox), for security reasons.

<br>

# diffopt
### Type
string (default "internal,filler,closeoff")
### Scope
global
### Description
Option settings for diff mode. It can consist of the following items.

All are optional. Items must be separated by a comma.

<table>
<tr>
<td align="center"><b>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Value&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td>
<td><b>Effect</b></td>
</tr>
<tr>
<td align="center">filler</td>
<td>
<p>Show filler lines, to keep the text synchronized with a window that has inserted lines at the same position. Mostly useful when windows are side-by-side and ['scrollbind'](https://neovim.io/doc/user/options.html#'scrollbind') is set.</p>
</td>
</tr>
<tr>
<td align="center">context:{n}</td>
<td>
<p>Use a context of {n} lines between a change and a fold that contains unchanged lines. When omitted a context of six lines is used.</p>
<p>When using zero the context is actually one, since folds require a line in between, also for a deleted line.</p>
<p>See [fold-diff](https://neovim.io/doc/user/fold.html#fold-diff).</p>
</td>
</tr>
<tr>
<td align="center">iblank</td>
<td>
<p>Ignore changes where lines are all blank. Adds the "-B" flag to the "diff" command if ['diffexpr'](https://neovim.io/doc/user/options.html#'diffexpr') is empty. Check the documentation of the "diff" command for what this does exactly.</p>
<blockquote>NOTE<br><br>The diff windows will get out of sync, because no differences between blank lines are taken into account.</blockquote>
</td>
</tr>
<tr>
<td align="center">icase</td>
<td>
<p>Ignore changes in case of text. "a" and "A" are considered the same. Adds the "-i" flag to the "diff" command if ['diffexpr'](https://neovim.io/doc/user/options.html#'diffexpr') is empty.</p>
</td>
</tr>
<tr>
<td align="center">iwhite</td>
<td>
<p>Ignore changes in amount of white space. Adds the "-b" flag to the "diff" command if ['diffexpr'](https://neovim.io/doc/user/options.html#'diffexpr') is empty. Check the documentation of the "diff" command for what this does exactly. It should ignore adding trailing white space, but not leading white space.</p>
</td>
</tr>
<tr>
<td align="center">iwhiteall</td>
<td>
<p>Ignore all white space changes. Adds the "-w" flag to the "diff" command if ['diffexpr'](https://neovim.io/doc/user/options.html#'diffexpr') is empty. Check the documentation of the "diff" command for what this does exactly.</p>
</td>
</tr>
<tr>
<td align="center">iwhiteeol</td>
<td>
<p>Ignore white space changes at end of line.</p>
<p>Adds the "-Z" flag to the "diff" command if ['diffexpr'](https://neovim.io/doc/user/options.html#'diffexpr') is empty. Check the documentation of the "diff" command for what this does exactly.</p>
</td>
</tr>
<tr>
<td align="center">horizontal</td>
<td>
<p>Start diff mode with horizontal splits (unless explicitly specified otherwise).</p>
</td>
</tr>
<tr>
<td align="center">vertical</td>
<td>
<p>Start diff mode with vertical splits (unless explicitly specified otherwise).</p>
</td>
</tr>
<tr>
<td align="center">closeoff</td>
<td>
<p>When a window is closed where ['diff'](https://neovim.io/doc/user/options.html#'diff') is set and there is only one window remaining in the same tab page with ['diff'](https://neovim.io/doc/user/options.html#'diff') set, execute :diffoff in that window. This undoes a :diffsplit command.</p>
</td>
</tr>
<tr>
<td align="center">hiddenoff</td>
<td>
<p>Do not use diff mode for a buffer when it becomes hidden.</p>
</td>
</tr>
<tr>
<td align="center">foldcolumn:{n}</td>
<td>
<p>Set the ['foldcolumn'](https://neovim.io/doc/user/options.html#'foldcolumn') option to {n} when starting diff mode. Without this 2 is used.</p>
</td>
</tr>
<tr>
<td align="center">followwrap</td>
<td>
<p>Follow the ['wrap'](https://neovim.io/doc/user/options.html#'wrap') option and leave as it is.</p>
</td>
</tr>
<tr>
<td align="center">internal</td>
<td>
<p>Use the internal diff library. This is ignored when ['diffexpr'](https://neovim.io/doc/user/options.html#'diffexpr') is set.</p>
<p>When running out of memory when writing a buffer this item will be ignored for diffs involving that buffer. Set the ['verbose'](https://neovim.io/doc/user/options.html#'verbose') option to see when this happens.</p>
</td>
</tr>
<tr>
<td align="center">indent-heuristic</td>
<td>
<p>Use the indent heuristic for the internal diff library.</p>
</td>
</tr>
<tr>
<td align="center">linematch:{n}</td>
<td>
<p>Enable a second stage diff on each generated hunk in order to align lines. When the total number of lines in a hunk exceeds {n}, the second stage diff will not be performed as very large hunks can cause noticeable lag. A recommended setting is "linematch:60", as this will enable alignment for a 2 buffer diff with hunks of up to 30 lines each, or a 3 buffer diff with hunks of up to 20 lines each.</p>
</td>
</tr>
<tr>
<td align="center">algorithm:{text}</td>
<td>
<p>Use the specified diff algorithm with the internal diff engine. Currently supported algorithms are:</p>
<table>
<tr>
<td align="center"><b>Value</b></td>
<td><b>Effect</b></td>
</tr>
<tr>
<td align="center">myers</td>
<td>
<p>the default algorithm</p>
</td>
</tr>
<tr>
<td align="center">minimal</td>
<td>
<p>spend extra time to generate the smallest possible diff</p>
</td>
</tr>
<tr>
<td align="center">patience</td>
<td>
<p>patience diff algorithm</p>
</td>
</tr>
<tr>
<td align="center">histogram</td>
<td>
<p>histogram diff algorithm</p>
</td>
</tr>
</table> 
</td>
</tr>
</table> 

Examples:

```vim
:set diffopt=internal,filler,context:4
:set diffopt=
:set diffopt=internal,filler,foldcolumn:3
:set diffopt-=internal " do NOT use the internal diff parser
```

<br>

# digraph
### Type
boolean (default off)
### Scope
global
### Description
Enable the entering of digraphs in Insert mode with {char1} <BS> {char2}. See [digraphs](https://neovim.io/doc/user/digraph.html#digraphs).

<br>

# directory
### Type
string (default "$XDG_STATE_HOME/nvim/swap//")
### Scope
global
### Description
List of directory names for the swap file, separated with commas.

Possible items:
- The swap file will be created in the first directory where this is possible. If it is not possible in any directory, but last directory listed in the option does not exist, it is created.
- Empty means that no swap file will be used (recovery is impossible!) and no [E303](https://neovim.io/doc/user/message.html#E303) error will be given.
A directory "." means to put the swap file in the same directory as the edited file. On Unix, a dot is prepended to the file name, so it doesn't show in a directory listing. On MS-Windows the "hidden" attribute is set and a dot prepended if possible.
- A directory starting with "./" (or ".\" for MS-Windows) means to put the swap file relative to where the edited file is. The leading "." is replaced with the path name of the edited file.
- For Unix and Win32, if a directory ends in two path separators "//", the swap file name will be built from the complete path to the file with all path separators replaced by percent '%' signs (including the colon following the drive letter on Win32). This will ensure file name uniqueness in the preserve directory. On Win32, it is also possible to end with "\\". However, When a separating comma is following, you must use "//", since "\\" will include the comma in the file name. Therefore it is recommended to use '//', instead of '\\'.
- Spaces after the comma are ignored, other spaces are considered part of the directory name. To have a space at the start of a directory name, precede it with a backslash.
- To include a comma in a directory name precede it with a backslash.
- A directory name may end in an ':' or '/'.
- Environment variables are expanded [:set_env](https://neovim.io/doc/user/options.html#%3Aset_env).
- Careful with '\' characters, type one before a space, type two to get one in the option (see [option-backslash](https://neovim.io/doc/user/options.html#option-backslash)), for example:
  
  ```vim
  :set dir=c:\\tmp,\ dir\\,with\\,commas,\\\ dir\ with\ spaces
  ```

- For backwards compatibility with Vim version 3.0 a '>' at the start of the option is removed. Using "." first in the list is recommended. This means that editing the same file twice will result in a warning. Using "/tmp" on Unix is discouraged: When the system crashes you lose the swap file. "/var/tmp" is often not cleared when rebooting, thus is a better choice than "/tmp". But others on the computer may be able to see the files, and it can contain a lot of files, your swap files get lost in the crowd. That is why a "tmp" directory in your home directory is tried first. The use of [:set+=](https://neovim.io/doc/user/options.html#%3Aset%2B%3D) and [:set-=](https://neovim.io/doc/user/options.html#%3Aset-%3D) is preferred when adding or removing directories from the list. This avoids problems when a future version uses another default. This option cannot be set from a [modeline](https://neovim.io/doc/user/options.html#modeline) or in the [sandbox](https://neovim.io/doc/user/eval.html#sandbox), for security reasons.

<br>

# display
### Type
string (default "lastline")
### Scope
global
### Description
Change the way text is displayed. This is a comma-separated list of flags:

|Value|Effect|
|:---:|:---|
|lastline|When included, as much as possible of the last line in a window will be displayed. "@@@" is put in the last columns of the last screen line to indicate the rest of the line is not displayed.|
|truncate|Like "lastline", but "@@@" is displayed in the first column of the last screen line. Overrules "lastline".|
|uhex|Show unprintable characters hexadecimal as <xx> instead of using ^C and ~C.|
|msgsep|Obsolete flag. Allowed but takes no effect. [msgsep](https://neovim.io/doc/user/vim_diff.html#msgsep)|
 
When neither "lastline" nor "truncate" is included, a last line that doesn't fit is replaced with "@" lines.

The "@" character can be changed by setting the "lastline" item in ['fillchars'](https://neovim.io/doc/user/options.html#'fillchars'). The character is highlighted with [hl-NonText](https://neovim.io/doc/user/syntax.html#hl-NonText).