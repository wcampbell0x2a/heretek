# Backtrace

The Backtrace panel shows the call stack. It has no tab of its own. After the program stops for the first time, it appears above the output in each view except Output.

## Display

Each line shows an address and its function, and the current function is first:

```
  00401238 → main
  7ffff7a2d840 → __libc_start_main
  00401060 → _start
```

GDB gives the name `??` to a function that it does not know.

The panel has one line for each frame, so a deep call stack leaves less space for the view above it.

heretek reads the frames each time the program stops. While the program runs, the panel shows the frames of the last stop.
