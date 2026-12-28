# Output (F5)

The Output view shows your commands, the output of GDB and the output of the program.

## Display

The other views show the last 9 lines at the bottom of the screen. Press `F5` to see all lines. When there is a new line, the view scrolls to it.

A prefix shows where some lines come from:

| Prefix | Source |
|--------|--------|
| `h>` | heretek, such as `h> -gdb-set mi-async on` |
| `p>` | The stdout and stderr of the program, in blue |

heretek sends some commands to GDB for its own use, such as the one that reads the memory mappings. It does not show the output of those commands.

## Keybindings

| Key | Action |
|-----|--------|
| `g` | Go to the top |
| `G` | Go to the bottom |
| `j` | Scroll down 1 line |
| `k` | Scroll up 1 line |
| `J` | Scroll down 50 lines |
| `K` | Scroll up 50 lines |
