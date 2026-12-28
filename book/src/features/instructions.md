# Instructions (F4)

The Instructions view shows the disassembly around the program counter (`$pc`).

![instructions view](../images/instructions_view.gif)

## Display

```
── Instructions main ───────────────────────
  0x401825         main+00   push   rbp
  0x401826         main+01   mov    rbp,rsp
>>0x401829         main+04   sub    rsp,0x40
  0x40182d         main+08   mov    QWORD PTR [rbp-0x8],0x11111111
```

- The title shows the current function.
- The columns are the address, the function with a hexadecimal offset, and the instruction.
- The instruction at `$pc` is green and has the marker `>>`.

heretek disassembles from 40 bytes before `$pc` to 120 bytes after it. The view starts five instructions before `$pc`, and it does not scroll.

## Syntax

heretek sets GDB to Intel syntax when you use `run` or `attach`. To use AT&T syntax, run `set disassembly-flavor att` after that.
