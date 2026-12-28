# Remote targets

heretek can debug a program on another machine without `gdbserver`. The remote machine needs only `gdb`, `nc`, `cat` and `mkfifo`.

## Start GDB on the remote machine

Run these commands on the remote machine:

```
$ mkfifo gdb_pipe
$ cat gdb_pipe | gdb --interpreter=mi | nc -l -p 12345 > gdb_pipe
```

`nc` listens on port 12345 and sends the output of GDB to heretek. It writes the commands from heretek into `gdb_pipe`, and GDB reads them from there.

The connection has no password and no encryption. Anyone who can connect to the port can control GDB, so use a network that you trust.

## Connect from your machine

Pass the IP address and the port of the remote machine:

```
$ heretek --remote 192.168.1.100:12345
```

heretek does not resolve host names, so you must use an IP address.
