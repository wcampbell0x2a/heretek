# Mapping (F6)

The Mapping view shows the memory mappings of the process. To see the bytes of a mapping, select it and press `H`.

![mapping view](../images/mapping_view.gif)

## Display

```
Start Address      End Address        Size         Offset       Perms       Path
0x00400000         0x00401000         0x00001000   0x00000000   r--p        /tmp/a.out
0x00401000         0x00479000         0x00078000   0x00001000   r-xp        /tmp/a.out
0x01234000         0x01255000         0x00021000   0x00000000   rw-p        [heap]
0x7ffff7dce000     0x7ffff7df0000     0x00022000   0x00000000   r--p        /usr/lib/libc.so.6
```

The selected mapping is orange.

## Mappings and colors

heretek uses the mappings to choose the [color](./index.html#colors) of a value in the other views:

- `[stack]` is the stack.
- `[heap]` is the heap.
- A mapping is code if it is executable, or if its path is the program that you debug.

## GDB versions

heretek reads the output of `info proc mappings`, and its format depends on the GDB version. The format of GDB 7.12 has no permissions, so the `Perms` column is empty. heretek also reads the formats of GDB 15.1 and 16.2.

## Keybindings

| Key | Action |
|-----|--------|
| `g` | Go to the first mapping |
| `G` | Go to the last mapping |
| `j` | Move down 1 |
| `k` | Move up 1 |
| `J` | Move down 50 |
| `K` | Move up 50 |
| `H` | Open the selected mapping in the Hexdump view |
