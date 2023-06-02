# Indention Options
### smarttab
#### Type
#### Describe
<br><br>

# Search Options
### hlsearch
#### Type
#### Describe
<br><br>

# Performance Options
### lazyredraw
#### Type
#### Describe
<br><br>

# Text Options
### clipboard
#### Type
`string` (default "")
#### Describe
This option is a list of comma-separated names.
- **unnamed**<br>
When included, Vim will use the clipboard register `*` for all yank, delete, change and put operations which would normally go to the unnamed register.
- **unnamedplus**<br>
A variant of the `unnamed` flag which uses the clipboard register `+` (quoteplus) instead of register `*` for all yank, delete, change and put operations which would normally go to the unnamed register.
<br>

### encoding
#### Type
`string` (default "UTF-8")
#### Describe
Use an encoding that supports unicode.