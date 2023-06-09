# omnifunc
### Type
string (default: empty)
### Scope
local to buffer
### Description
This option specifies a function to be used for Insert mode omni
 completion with CTRL-X CTRL-O. i_CTRL-X_CTRL-O
 See complete-functions for an explanation of how the function is
 invoked and what it should return. The value can be the name of a
 function, a lambda or a Funcref. See option-value-function for
 more information.
 This option is usually set by a filetype plugin:
 :filetype-plugin-on
 This option cannot be set from a modeline or in the sandbox, for
 security reasons.

<br>

# opendevice
### Type
boolean (default off)
### Scope
global
 {only for Windows}
### Description
Enable reading and writing from devices. This may get Vim stuck on a
 device that can be opened but doesn't actually do the I/O. Therefore
 it is off by default.
 Note that on Windows editing "aux.h", "lpt1.txt" and the like also
 result in editing a device.

<br>

# operatorfunc
### Type
string (default: empty)
### Scope
global
### Description
This option specifies a function to be called by the g@ operator.
 See :map-operator for more info and an example. The value can be
 the name of a function, a lambda or a Funcref. See
 option-value-function for more information.
 This option cannot be set from a modeline or in the sandbox, for
 security reasons.