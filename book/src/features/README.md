# Features

heretek shows the state of GDB in nine views. Press a function key to open one:

| Key | View | Content |
|-----|-----|-------------|
| F1 | [Main](./main-view.md) | Registers, stack, instructions and source together |
| F2 | [Registers](./registers.md) | Registers and the values that they point to |
| F3 | [Stack](./stack.md) | Memory at the stack pointer |
| F4 | [Instructions](./instructions.md) | Disassembly around the program counter |
| F5 | [Output](./output.md) | Output of GDB and of the program |
| F6 | [Mapping](./mapping.md) | Memory mappings of the process |
| F7 | [Hexdump](./hexdump.md) | Bytes of a memory region |
| F8 | [Symbols](./symbols.md) | Functions of the program, with search and disassembly |
| F9 | [Source](./source.md) | Source code at the current line |

Press `Tab` to go through the views in this order:

![tab cycling](../images/tab_cycle.gif)

## Colors

The color of a value shows what it points to:

- **<span style="color: #aad94c">Green</span>**: heap
- **<span style="color: #d2a6ff">Purple</span>**: stack
- **<span style="color: #ff3333">Red</span>**: code
- **<span style="color: #e6b450">Yellow</span>**: ASCII string
- **<span style="color: #ff8f40">Orange</span>**: assembly instruction

The Hexdump view has [its own colors](./hexdump.md#colors) for bytes.

## Dereference chains

In this example, `rdi` points to an address on the stack, and that address points to a string:

```
rax → 0x401825           → main+0 (push   rbp)
rdi → 0x7fffffffe1a8     → 0x7fffffffe3b0     → "/home/user/a.out"
```

heretek reads the memory at each address until it finds a value that is not an address. This is a _dereference chain_, and the Registers and Stack views show one for each value.

- For a code address, the chain ends with the symbol and the instruction.
- For an ASCII string, the chain ends with the text.
- If the addresses repeat, the chain ends with `→ [loop detected]`.

## When the data changes

heretek reads the data from GDB each time the program stops, such as at a breakpoint, after a step or on a signal. While the program runs, the registers, stack, instructions and hexdump are empty.
