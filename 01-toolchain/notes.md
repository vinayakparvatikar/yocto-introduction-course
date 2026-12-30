# 01 - Toolchain: shared library and cross-compilation

A small C program, `hello`, that prints a message through a shared library,
`libmessage.so`. It is built natively for x86-64 and cross-compiled for AArch64.

## Source files

| File | Purpose |
|------|---------|
| `main.c` | Entry point; calls `print_message()` |
| `message.h` | Declares `print_message()` |
| `message.c` | Implements `print_message()`; built into `libmessage.so` |
| `Makefile` | Builds the library and the executable |

## Makefile setup

The compiler is `$(CROSS_COMPILE)gcc`. `CROSS_COMPILE` is empty by default, so
the same Makefile handles both native and cross builds.

| Target | Result |
|--------|--------|
| `all` (default) | Builds `hello` and everything it depends on |
| `libmessage.so` | Shared library, linked with `-shared` from `message.o` |
| `message.o` | Compiled with `-fPIC`, as needed for a shared library |
| `main.o` | Compiled from `main.c` |
| `hello` | Linked against the library with `-L. -lmessage` |
| `clean` | Removes `hello`, `libmessage.so` and the object files |

`-Wl,-rpath,'$$ORIGIN'` makes `hello` look for `libmessage.so` in its own
directory at runtime, so the two files must be kept together.

### Build commands

Native (x86-64):

```bash
make clean && make
```

Cross-compiled (AArch64), with the toolchain
`aarch64--glibc--stable-2024.05-1` (GCC 13.3.0) on `PATH`:

```bash
make clean && make CROSS_COMPILE=aarch64-linux-
```

Run `make clean` when switching architecture, so that old object files are not
reused. The Makefile builds in the current directory; the results are then
placed in `out/<arch>/`.

## Deliverables

```
out/
├── amd64/                        # native build
│   ├── hello
│   ├── libmessage.so
│   ├── main.o
│   └── message.o
└── aarch64/                      # cross-compiled build
    ├── hello
    ├── libmessage.so
    ├── main.o
    ├── message.o
    ├── hello-aarch64-readelf.txt # readelf output for hello
    └── aarch64-session.log       # terminal session on the target
```

## Verification

- `readelf` reports `Machine: AArch64` for the cross-compiled `hello`, with
  `libmessage.so` and `libc.so.6` as its `NEEDED` libraries.
- The AArch64 build ran on a Raspberry Pi 4 Model B (Debian 13, aarch64) and
  printed `Hello from a shared library!`. See `aarch64-session.log`.
