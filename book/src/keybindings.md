# Keybindings

To see the most common keys while heretek runs, press `?` in normal mode.

## Modes

heretek starts in **normal mode**, where keys move through the views. To type a command, press `i` to go to **editing mode**. To go back to normal mode, press `Esc`.

## Keys in both modes

| Key | Action |
|-----|--------|
| `Ctrl+C` | Interrupt the program (sends `-exec-interrupt`) |
| `F1`–`F9` | Go to a view |
| `Up` / `Down` | Move through the command history |
| `Enter` | Send the command, or run the last command again if the input is empty |

## Normal mode

| Key | Action |
|-----|--------|
| `i` | Go to editing mode |
| `Tab` | Go to the next view |
| `?` | Open or close the help |
| `q` | Quit, after you confirm with `Enter` |

## Editing mode

| Key | Action |
|-----|--------|
| `Esc` | Go back to normal mode |
| `Tab` | Complete the command |

GDB supplies the completions. If there is only one, heretek puts it in the input. If there are more, heretek lists them below the input.

## Scrolling

These keys work in normal mode:

| Key | Action |
|-----|--------|
| `j` / `k` | Move down / up 1 line |
| `J` / `K` | Move down / up 50 lines |
| `g` / `G` | Go to the top / bottom |

The Stack and Instructions views do not scroll. `g` and `G` do nothing in the Main and Registers views.

## Mouse

Click a tab to go to that view. The wheel scrolls the Main, Registers, Output, Hexdump and Source views.

## Keys for one view

### Mapping (F6)

| Key | Action |
|-----|--------|
| `H` | Open the selected mapping in the Hexdump view |

### Hexdump (F7)

| Key | Action |
|-----|--------|
| `H` | Load the heap |
| `T` | Load the stack |
| `:` | Go to an address |
| `S` | Save the bytes to a file |

### Symbols (F8)

| Key | Action |
|-----|--------|
| `/` | Search |
| `Enter` | Disassemble the selected symbol, or finish the search |
| `Esc` | Close the disassembly, or finish the search |
| `r` / `R` | Load the symbols again |
