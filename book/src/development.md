# Development

Patches and merge requests are welcome.

## Tools

Install these tools first:

- The Rust compiler. See [Installing Rust](https://www.rust-lang.org/tools/install).
- `just`, which runs the recipes in the [justfile](https://github.com/wcampbell0x2a/heretek/blob/master/justfile). See [Installing Just](https://github.com/casey/just?tab=readme-ov-file#installation).
- `gdb`, which the tests run. Install it from your package manager.

## Recipes

To build heretek, run:

```console
$ just build
```

To run the tests, run:

```console
$ just test
```

To format the code and run clippy, run:

```console
$ just lint
```
