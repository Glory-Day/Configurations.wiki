# NeoVim Configuration Options
Vim has a lot of options. This document describes only the frequently used options among Vim's.

### Indention Options
- `autoindent={boolean}` : New lines inherit the indentation of previous lines.
- `expendtab={boolean}` : Convert tabs to spaces.
- `shiftwidth={number}` : When shifting, indent using number of spaces
- `smarttab={boolean}` : Insert `tabstop` number of spaces when the `tab` key is pressed.
- `tabstop={number}` : Indent using number of spaces.

### Search Options
- `hlsearch={boolean}` : Highlight all matches on previous search pattern.
- `ignorecase={boolean}` : Ignore case when searching.
- `incsearch={boolean}` : Incremental search that shows partial matches.
- `smartcase={boolean}` : Automatically switch search to case-sensitive when search query contains an uppercase letter.

### Performance Options
- `lazyredraw` : Don't update screen during macro and script execution.

### Text Rendering Options
- encoding : Use an encoding that supports unicode.