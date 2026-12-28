# Registers (F2)

The Registers view shows each CPU register, its value and what the value points to.

![registers view](../images/registers_view.gif)

## Display

```
rax → 0x401825           → main+0 (push   rbp)
rbx → 0x1
rdi → 0x7fffffffe1a8     → 0x7fffffffe3b0     → "/home/user/a.out"
```

- A register name is red if its value changed since the last stop. Other names are purple.
- The color of a value shows if it points to the heap, the stack or code. See [Colors](./index.html#colors).
- The values after the first one are the [dereference chain](./index.html#dereference-chains).

## 32-bit and 64-bit targets

heretek asks GDB for the pointer size when the program stops. It then reads 4 or 8 bytes for each step of a chain. If the size is incorrect, set it with `--ptr-size 32` or `--ptr-size 64`.

## Keybindings

| Key | Action |
|-----|--------|
| `j` | Scroll down 1 line |
| `k` | Scroll up 1 line |
| `J` | Scroll down 50 lines |
| `K` | Scroll up 50 lines |
