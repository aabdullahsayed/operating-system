# Terminal & Editor Keyboard Shortcuts

## Bash / shell shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+C` | interrupt/kill current foreground command |
| `Ctrl+Z` | suspend current foreground command |
| `Ctrl+D` | end input / exit shell |
| `Ctrl+L` | clear screen (same as `clear`) |
| `Ctrl+A` | move cursor to start of line |
| `Ctrl+E` | move cursor to end of line |
| `Ctrl+U` | delete from cursor to start of line |
| `Ctrl+K` | delete from cursor to end of line |
| `Ctrl+W` | delete word before cursor |
| `Ctrl+R` | reverse search command history |
| `Ctrl+_` | undo last edit on the command line |
| `Tab` | autocomplete file/command names |
| `Tab Tab` | show all completion options |
| `↑` / `↓` | navigate command history |
| `!!` | re-run the last command |
| `!$` | last argument of the previous command |

## tmux

| Shortcut | Action |
|---|---|
| `Ctrl+B D` | detach from session |
| `Ctrl+B C` | create a new window |
| `Ctrl+B N` / `Ctrl+B P` | next / previous window |
| `Ctrl+B %` | split pane vertically |
| `Ctrl+B "` | split pane horizontally |
| `Ctrl+B arrow` | move between panes |

## vim

| Shortcut | Action |
|---|---|
| `i` | insert mode |
| `Esc` | back to normal mode |
| `:w` | save |
| `:q` | quit |
| `:wq` or `ZZ` | save and quit |
| `:q!` | quit without saving |
| `dd` | delete current line |
| `yy` | yank (copy) current line |
| `p` | paste after cursor |
| `u` | undo |
| `Ctrl+R` | redo |
| `/text` + `n`/`N` | search, next/previous match |
| `gg` / `G` | jump to top / bottom of file |
| `:%s/old/new/g` | replace all occurrences in file |

## nano

| Shortcut | Action |
|---|---|
| `Ctrl+O` | save (write out) |
| `Ctrl+X` | exit |
| `Ctrl+K` | cut line |
| `Ctrl+U` | paste |
| `Ctrl+W` | search |
| `Ctrl+\` | search and replace |

## less / man pager

| Shortcut | Action |
|---|---|
| `Space` / `f` | next page |
| `b` | previous page |
| `/text` | search forward |
| `?text` | search backward |
| `n` / `N` | next / previous match |
| `q` | quit |
