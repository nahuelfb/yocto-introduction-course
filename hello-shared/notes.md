# Homework 1 notes - cross-compiled C app + shared library

## Toolchain
- Bootlin `aarch64--glibc--stable-2024.05-1` (GCC 13.3.0, glibc), prefix `aarch64-linux-`.
- Host: Ubuntu 22.04 x86_64. Toolchain extracted outside the repo and added to `PATH`.

## Build command
```bash
export PATH=<toolchain>/bin:$PATH
export CROSS_COMPILE=aarch64-linux-
make clean && make
```
`CROSS_COMPILE` can also be passed as `make CROSS_COMPILE=aarch64-linux-gnu-` for the Ubuntu/Debian toolchain. Full reproduction steps: `commands.txt`. Full log: `build.log` (exit status 0).

## Files
- `message.h` / `message.c`: `print_message()` prints `Hello from a shared library!` to stdout.
- `main.c`: calls `print_message()` once; links to `libmessage.so` via `-L. -lmessage`.
- `Makefile`: builds `message.o` (`-fPIC`) -> `libmessage.so` (`-shared`), `main.o` -> `hello`. Header dependencies via `-MMD -MP`; `make clean` removes executable, library, objects and `.d` files.
- Evidence: `build.log`, `file.txt`, `readelf.txt`.

## Questions
**Which compiler option produces position-independent code, and why is it used for shared-library objects?**
`-fPIC`. A shared library is mapped at a different address in each process (and with ASLR, at a different address each run), so its code cannot contain absolute addresses fixed at link time. PIC uses PC-relative addressing and the GOT/PLT for globals and external functions, so the same code pages can be loaded anywhere and shared between processes.

**Why does successfully compiling on your Linux PC not imply that the resulting program can run on that PC?**
Because it was compiled for another architecture. The binaries are AArch64 ELF files; the PC is x86_64 and its CPU cannot execute AArch64 instructions. Running `./hello` on the host fails with `Exec format error` (the kernel also has no `/lib/ld-linux-aarch64.so.1` loader). It can only run on an AArch64 target (or an emulator).

## Dynamic linkage findings (see `readelf.txt`)
- **NEEDED entry for my library:** `hello` has `NEEDED Shared library: [libmessage.so]` (plus `libc.so.6`).
- **print_message:** *undefined* (`UND`) in `hello` (imported symbol); *defined* in `libmessage.so` (`FUNC GLOBAL DEFAULT 11 print_message`, in `.text`).
- **C output routine:** `message.c` calls `printf` with a constant string ending in `\n`; GCC optimizes this to `puts`, so `libmessage.so` has `UND puts@GLIBC_2.17`. It is supplied by glibc: `libmessage.so` has `NEEDED [libc.so.6]`.
- **How the loader finds `libmessage.so`:** `hello` carries `RUNPATH [$ORIGIN]`, so the dynamic loader looks in the directory where `hello` lives. Copying both files into the same directory on the target is enough; no absolute host path is embedded.

## Runtime-loader choice: `$ORIGIN` RUNPATH (not `LD_LIBRARY_PATH`)
- The binary is self-contained: it works wherever the two files are copied together, without requiring the user to set environment variables.
- I explicitly use `RUNPATH` (`-Wl,--enable-new-dtags`) instead of the legacy `RPATH`. The Bootlin toolchain's linker emits `RPATH` by default for `-rpath`. `RPATH` is deprecated and is searched *before* `LD_LIBRARY_PATH`, so it cannot be overridden; `RUNPATH` is searched after it, so `LD_LIBRARY_PATH` can still override it for testing/debugging.
- `$` is escaped as `$$ORIGIN` in the Makefile so that `make` passes a literal `$ORIGIN` to the linker, and the single quotes protect it from the shell.
- Build time (`-L. -lmessage`) and run time (`RUNPATH`) are handled separately.

## Problems solved
- No toolchain is hardcoded in the Makefile: the prefix comes from `CROSS_COMPILE` (default empty = native gcc), so forgetting to set it silently builds for x86_64. `file` on both artifacts is the check.
- Got `RPATH` instead of `RUNPATH` with this toolchain; fixed with `--enable-new-dtags`.
- Header changes trigger recompilation through `-MMD -MP` + `-include $(DEPS)` (tested with `touch message.h`).
- Optional run: no board available. Verified output (`Hello from a shared library!`) with `qemu-aarch64` + the toolchain sysroot (`QEMU_LD_PREFIX`), which is *not* required by the task. Without the sysroot, even with binfmt, the loader `/lib/ld-linux-aarch64.so.1` is not found.
