# Source (F9)

The Source view shows the source file of the current line.

![source view](../images/source_view.gif)

## Display

```
── Source main.c:42 [c] ────────────
    40  int x = 10;
    41  int y = 20;
>   42  int z = x + y;
    43  printf("%d\n", z);
    44  return 0;
```

The title shows the file, the current line and the language. The current line has the marker `>` and a green number.

The view does not scroll to the current line. If you do not see the marker, scroll to the line number in the title.

The Main view also shows this panel, below the instructions.

## Find the source file

GDB gives heretek the path of the file when the program stops. heretek reads the file from your machine, also when you debug a remote target. If the file is not at that path, there is no source to show.

## Syntax colors

heretek asks GDB for the language of the program. It has syntax colors for C, C++ and Rust, and shows other languages as plain text.

## Keybindings

| Key | Action |
|-----|--------|
| `g` | Go to the top |
| `G` | Go to the bottom |
| `j` | Scroll down 1 line |
| `k` | Scroll up 1 line |
| `J` | Scroll down 50 lines |
| `K` | Scroll up 50 lines |
