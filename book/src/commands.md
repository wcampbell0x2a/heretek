# Commands and variables

You can type any GDB command, such as `break main`, `info registers` or `x/10x $rsp`. heretek changes a few commands before it sends them, and sends all others to GDB as you typed them.

## Commands that heretek changes

GDB has a machine interface (MI) for programs that control it. heretek replaces these commands with their MI form, so that you can interrupt the program while it runs:

| You type | heretek sends | Notes |
|----------|---------------|-------|
| `r`, `run` | `-exec-run` | Also turns on `mi-async` and Intel syntax |
| `c`, `continue` | `-exec-continue` | |
| `si`, `stepi` | `-exec-step-instruction` | |
| `ni`, `nexti` | `-exec-next-instruction` | |
| `step` | `-exec-step` | |
| `n`, `next` | `-exec-next` | |
| `fin`, `finish` | `-exec-finish` | |
| `hexdump <addr> <len>` | `-data-read-memory-bytes` | Loads the [Hexdump](./features/hexdump.md) view |

A command in this table that has no `<addr>` must match exactly. For example, heretek sends `run arg1` and `next 5` to GDB as you typed them.

heretek sends these commands with no change, but also does something else:

| You type | What heretek also does |
|----------|------------------------|
| `until <loc>` | Shows the program as running |
| `attach <pid>` | Shows the program as running, and turns on Intel syntax |
| `file <path>` | Saves the path, to find which mappings belong to the program |

## Arithmetic expressions

heretek calculates an expression in parentheses before it sends the command. For example, this command reads `0x1200` bytes from the start of the heap:

```
hexdump $HERETEK_MAPPING_START_[heap] (0x1000 + 0x200)
```

This applies to all commands, and heretek removes the parentheses even if it cannot calculate the expression. Thus a command with a cast or a function call, such as `print (int)$rax`, does not reach GDB as you typed it.

## Variables

heretek replaces these variables with a number before it sends the command:

| Variable | Value |
|----------|-------|
| `$HERETEK_MAPPING_START_{index}_{path}` | Start address of the mapping |
| `$HERETEK_MAPPING_END_{index}_{path}` | End address of the mapping |
| `$HERETEK_MAPPING_LEN_{index}_{path}` | Length of the mapping |

`{path}` must be the same as the full text in the `Path` column of the [Mapping](./features/mapping.md) view. For example, `$HERETEK_MAPPING_START_[heap]` is the start of the heap.

`{index}` is optional. It starts at 0 and selects one mapping if more than one has the same path. For example, a program can have these mappings:

```
Start Address      End Address        Size         Offset       Perms       Path
0x00400000         0x00401000         0x00001000   0x00000000   r--p        /tmp/a.out
0x00401000         0x00479000         0x00078000   0x00001000   r-xp        /tmp/a.out
```

`$HERETEK_MAPPING_START_1_/tmp/a.out` selects the second one, so its value is `0x00401000`.

## Command history

heretek keeps the last 100 commands, including those from a command file. Press `Up` and `Down` to move through them. To run the last command again, press `Enter` when the input is empty.

## Command file

To run commands from a file at startup, use `-c`:

```
$ heretek -c commands.txt
```

heretek runs the file one line at a time, as if you typed each line. It ignores a line that starts with `#`.
