# undodir
### Type
string (default "$XDG_STATE_HOME/nvim/undo//")
### Scope
global
### Description
List of directory names for undo files, separated with commas.
 See 'backupdir' for details of the format.
 "." means using the directory of the file. The undo file name for
 "file.txt" is ".file.txt.un~".
 For other directories the file name is the full path of the edited
 file, with path separators replaced with "%".
 When writing: The first directory that exists is used. "." always
 works, no directories after "." will be used for writing. If none of
 the directories exist Nvim will attempt to create the last directory in
 the list.
 When reading all entries are tried to find an undo file. The first
 undo file that exists is used. When it cannot be read an error is
 given, no further entry is used.
 See undo-persistence.
 This option cannot be set from a modeline or in the sandbox, for
 security reasons.
 Note that unlike 'directory' and 'backupdir', 'undodir' always acts as
 though the trailing slashes are present (see 'backupdir' for what this
 means).

<br>

# undofile
### Type
boolean (default off)
### Scope
local to buffer
### Description
When on, Vim automatically saves undo history to an undo file when
 writing a buffer to a file, and restores undo history from the same
 file on buffer read.
 The directory where the undo file is stored is specified by 'undodir'.
 For more information about this feature see undo-persistence.
 The undo file is not read when 'undoreload' causes the buffer from
 before a reload to be saved for undo.
 When 'undofile' is turned off the undo file is NOT deleted.

<br>

# undolevels
### Type
number (default 1000)
### Scope
global or local to buffer global-local
### Description
Maximum number of changes that can be undone. Since undo information
 is kept in memory, higher numbers will cause more memory to be used.
 Nevertheless, a single change can already use a large amount of memory.
 Set to 0 for Vi compatibility: One level of undo and "u" undoes
 itself:
set ul=0
 But you can also get Vi compatibility by including the 'u' flag in
 'cpoptions', and still be able to use CTRL-R to repeat undo.
 Also see undo-two-ways.
 Set to -1 for no undo at all. You might want to do this only for the
 current buffer:
setlocal ul=-1
 This helps when you run out of memory for a single change.
 The local value is set to -123456 when the global value is to be used.
 Also see clear-undo.

<br>

# undoreload
### Type
number (default 10000)
### Scope
global
### Description
Save the whole buffer for undo when reloading it. This applies to the
 ":e!" command and reloading for when the buffer changed outside of
 Vim. FileChangedShell
 The save only happens when this option is negative or when the number
 of lines is smaller than the value of this option.
 Set this option to zero to disable undo for a reload.
 When saving undo for a reload, any undo file is not read.
 Note that this causes the whole buffer to be stored in memory. Set
 this option to a lower value if you run out of memory.

<br>

# updatecount
### Type
number (default: 200)
### Scope
global
### Description
After typing this many characters the swap file will be written to
 disk. When zero, no swap file will be created at all (see chapter on
 recovery crash-recovery). 'updatecount' is set to zero by starting
 Vim with the "-n" option, see startup. When editing in readonly
 mode this option will be initialized to 10000.
 The swapfile can be disabled per buffer with 'swapfile'.
 When 'updatecount' is set from zero to non-zero, swap files are
 created for all buffers that have 'swapfile' set. When 'updatecount'
 is set to zero, existing swap files are not deleted.
 This option has no meaning in buffers where 'buftype' is "nofile"
 or "nowrite".

<br>

# updatetime
### Type
number (default 4000)
### Scope
global
### Description
If this many milliseconds nothing is typed the swap file will be
 written to disk (see crash-recovery). Also used for the
 CursorHold autocommand event.