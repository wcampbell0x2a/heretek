# Introduction

**heretek** is a GDB TUI dashboard inspired by `gef`. It can debug a remote target that has no working `gdbserver`.

- **No Python**: Many vendors ship a `gdb` that has no Python support, so heretek does not use it. The release binary is one static musl file.
- **Any architecture**: heretek gets all of its information from `gdb`, so it has no code for a specific architecture.
- **No gdbserver**: Many vendors ship a `gdbserver` that does not work. A remote target needs only `gdb`, `nc`, `cat` and `mkfifo`.

![screenshot](images/readme.gif)

> "To every problem, a solution lies in the application of tech-lore" - Ferrarch Asklepian, Warhammer 40,000: Mechanicus
