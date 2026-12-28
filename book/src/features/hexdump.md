# Hexdump (F7)

The Hexdump view shows the bytes of a memory region, and which registers point into it.

![hexdump](../images/hexdump_view.gif)

## Load memory

| Method | What it loads |
|--------|-------------|
| `hexdump <addr> <len>` command | Any address and length |
| `H` in this view | The heap |
| `T` in this view | The stack |
| `H` in the [Mapping](./mapping.md) view | The selected mapping |

The address and the length must be numbers, in decimal or in hexadecimal with `0x`. You cannot use a register such as `$rsp`, but you can use a [heretek variable](../commands.md#variables):

```
hexdump $HERETEK_MAPPING_START_[heap] $HERETEK_MAPPING_LEN_[heap]
```

The command does not open this view, so press `F7` to see the result. When the program runs again, heretek clears the hexdump.

## Display

The title shows the address of the first byte. Each row shows 16 bytes:

```
00000000: 48 65 6c 6c 6f 00 00 00 01 00 00 00 00 00 00 00 | Hello...........| ← $rsp(0x7fffffffe000)
00000010: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 | ................|
*
```

- The number on the left is the offset from the first byte.
- The text column shows `.` for a byte that is not a visible ASCII character.
- If a register points into the row, its name and value are on the right.
- A `*` replaces the other rows when two or more rows in sequence contain only zeros.

## Colors

| Color | Byte |
|-------|---------|
| Dark gray | Zero |
| Blue | Visible ASCII character |
| Green | ASCII whitespace |
| Orange | Other ASCII control character |
| Yellow | Not ASCII (`0x80` and higher) |

## Go to an address

Press `:`, type a hexadecimal address and press `Enter`. The `0x` is optional. If the address is not in the hexdump, the [Output](./output.md) view shows a message.

## Save to a file

Press `S`, type a file path and press `Enter`. heretek writes the bytes to the file, and replaces the file if it exists. The path can start with `~/`.

## Keybindings

| Key | Action |
|-----|--------|
| `g` | Go to the top |
| `G` | Go to the bottom |
| `j` | Scroll down 1 row |
| `k` | Scroll up 1 row |
| `J` | Scroll down 50 rows |
| `K` | Scroll up 50 rows |
| `H` | Load the heap |
| `T` | Load the stack |
| `:` | Go to an address |
| `S` | Save the bytes to a file |
