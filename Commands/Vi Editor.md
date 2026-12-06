---
tags: [command, linux, vi]
---
# Vi Editor

> ✅ = learned in [[DevOps Pre-Requisite Course]] · others = coming later

## Modes
| Key | Goes to | Use it for |
|---|---|---|
| ✅ `i` | **Insert mode** | Typing text |
| ✅ `Esc` | **Command mode** | Everything else (move, delete, copy, save) |

## Open
| Command | What it does |
|---|---|
| ✅ `vi file.txt` | Open (or create) a file in vi |

## Move around *(command mode)*
| Key | What it does |
|---|---|
| ✅ `h` `j` `k` `l` | Left · down · up · right (arrow keys also work) |
| `gg` / `G` | Go to the first / last line |

## Edit *(command mode)*
| Key | What it does |
|---|---|
| ✅ `x` | Delete one character |
| ✅ `dd` | Delete the whole line |
| ✅ `yy` | Copy (yank) the line |
| ✅ `p` | Paste |
| `u` | Undo |

## Save and quit *(command mode, type `:` first)*
| Command | What it does |
|---|---|
| ✅ `:w` | Save |
| ✅ `:w filename` | Save as another file |
| ✅ `:q` | Quit (only works if there are no unsaved changes) |
| `:q!` | Quit and **discard** changes |
| ✅ `:wq` | Save and quit |

> 💡 Stuck? Press **Esc**, then type `:q!` and Enter.

Back: [[Commands]] · Topic: [[Linux]]
