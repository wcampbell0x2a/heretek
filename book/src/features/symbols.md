# Symbols (F8)

The Symbols view lists the functions of the program. You can search the list and disassemble a function.

![symbols view](../images/symbols_view.gif)

## Symbol list

```
Address            Name
0x0000000000401000 _start
0x0000000000401030 main
0x0000000000401080 helper_function
```

heretek runs `info functions` to fill the list when you press `F8` and the list is empty. If you open the view with `Tab` or the mouse, press `r` to fill it.

Press `r` again after GDB loads new symbols, such as those of a shared library.

## Search

Press `/` and type a part of the name. The list changes as you type.

A name matches if it contains your characters in the same order, with or without others between them. For example, `hlpf` matches `helper_function`. The search ignores case, and an exact match is first in the list.

Press `Enter` or `Esc` to finish the search. The list stays filtered, and the title shows the filter. To clear the filter, press `/` and then `Enter`.

## Disassembly

Select a function and press `Enter` to see its instructions next to the list:

```
── Symbols ──────────── ── Disassembly main ────────────────
Address            Name Address            Instruction
0x0000000000401000 _st… 0x0000000000401030 push   rbp
0x0000000000401030 main 0x0000000000401031 mov    rbp,rsp
0x0000000000401080 hel… 0x0000000000401034 sub    rsp,0x10
```

heretek disassembles 500 bytes from the start of the function. It thus cuts off a longer function, and shows the code that follows a shorter one.

While the disassembly is open, the scroll keys move it and not the list. Press `Esc` to close it.

## Keybindings

| Key | Action |
|-----|--------|
| `g` | Go to the top |
| `G` | Go to the bottom |
| `j` | Move down 1 |
| `k` | Move up 1 |
| `J` | Move down 50 |
| `K` | Move up 50 |
| `/` | Search |
| `Enter` | Disassemble the selected function, or finish the search |
| `Esc` | Close the disassembly, or finish the search |
| `r` / `R` | Load the symbols again |
