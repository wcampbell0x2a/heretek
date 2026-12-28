# Stack (F3)

The Stack view shows the first 14 entries of the stack, from the stack pointer (`$sp`).

![stack view](../images/stack_view.gif)

## Display

```
0x7fffffffdfe0  (rsp)→ 0x01
0x7fffffffdfe8 → 0x7fffffffe1a8     → 0x7fffffffe3b0     → "/home/user/a.out"
0x7fffffffdff0  (rbp)→ 0x00
```

- The address of the entry is on the left. Each entry is 8 bytes, or 4 bytes on a 32-bit target.
- If a register points to the entry, its name follows the address in parentheses.
- The value and its [dereference chain](./index.html#dereference-chains) are on the right.

This view does not scroll. To see more of the stack, press `T` in the [Hexdump](./hexdump.md) view.
