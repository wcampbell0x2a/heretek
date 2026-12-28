# Configuration

heretek reads these environment variables:

- `RUST_LOG` sets the log level, which is `info` by default. heretek writes a log only if you also pass `--log-path`.
- `NO_COLOR` turns off the colors of the TUI.

For example, to write a debug log to a file, run:

```
$ RUST_LOG=debug heretek --log-path heretek.log
```
