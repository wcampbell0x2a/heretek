# Main view (F1)

The Main view opens when heretek starts. It shows the registers, stack, instructions and source on one screen.

![main view](../images/main_view.gif)

## Layout

The panels are in this order, from top to bottom:

1. [Registers](./registers.md), which uses the space that the other panels leave.
2. [Stack](./stack.md), with 10 lines.
3. [Instructions](./instructions.md), with 10 lines.
4. [Source](./source.md), if heretek can read the source file.
5. [Backtrace](./backtrace.md), after the program stops for the first time.
6. [Output](./output.md), with the last 9 lines.

Before you run a program, the Registers panel shows the heretek logo.

## Keybindings

The keys scroll the Registers panel:

| Key | Action |
|-----|--------|
| `j` | Scroll down 1 line |
| `k` | Scroll up 1 line |
| `J` | Scroll down 50 lines |
| `K` | Scroll up 50 lines |

See [Keybindings](../keybindings.md) for the keys that work in all views.
