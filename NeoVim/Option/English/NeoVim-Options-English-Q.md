# quickfixtextfunc
### Type
string (default "")
### Scope
global
### Description
This option specifies a function to be used to get the text to display
 in the quickfix and location list windows. This can be used to
 customize the information displayed in the quickfix or location window
 for each entry in the corresponding quickfix or location list. See
 quickfix-window-function for an explanation of how to write the
 function and an example. The value can be the name of a function, a
 lambda or a Funcref. See option-value-function for more
 information.
 This option cannot be set from a modeline or in the sandbox, for
 security reasons.

<br>

# quoteescape
### Type
string (default "\")
### Scope
local to buffer
### Description
The characters that are used to escape quotes in a string. Used for
 objects like a', a" and a` a'.
 When one of the characters in this option is found inside a string,
 the following character will be skipped. The default value makes the
 text "foo\"bar\\" considered to be one string.