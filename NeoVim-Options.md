# Indention Options
- `autoindent={boolean}` : New lines inherit the indentation of previous lines.
- `expendtab={boolean}` : Convert tabs to spaces.
- `shiftwidth={number}` : When shifting, indent using number of spaces
- `smarttab={boolean}` : Insert `tabstop` number of spaces when the `tab` key is pressed.
- `tabstop={number}` : Indent using number of spaces.
<br><br>

# Search Options
- `hlsearch={boolean}` : Highlight all matches on previous search pattern.
- `ignorecase={boolean}` : Ignore case when searching.
- `incsearch={boolean}` : Incremental search that shows partial matches.
- `smartcase={boolean}` : Automatically switch search to case-sensitive when search query contains an uppercase letter.
<br><br>

# Performance Options
- `lazyredraw` : Don't update screen during macro and script execution.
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