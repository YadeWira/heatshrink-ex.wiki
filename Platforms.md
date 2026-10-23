# Platforms

`heatshrink-ex` is plain C99 with the C standard library as its only
dependency. There are no POSIX-only calls in the command line tool: file I/O
uses `fopen`/`fread`/`fwrite` in binary mode and the option parser is built in.

## Verified

Everything below is exercised by CI on every push
(`.github/workflows/ci.yml`), except Windows 7 which was verified manually.

| Platform | Arch | Compiler | How |
|---|---|---|---|
| Linux | x86_64 | GCC, Clang | CI, build + full test suite |
| Linux | i686 | GCC (`-m32`, multilib) | CI |
| Linux | x86_64 | GCC, shared libs | CI |
| Linux | AArch64 | GCC cross | CI, tests under `qemu-aarch64 -L …` |
| Linux | ARMv7 hard float | GCC cross | CI, tests under `qemu-arm -L …` |
| Windows | x86 (Win32) | MSVC 2022 | CI, build + full test suite |
| Windows | x86_64 | MSVC 2022 | CI |
| Windows | x86, x86_64 | MinGW-w64 | CI (MSYS2), build + full test suite |
| Windows | x86_64 (and x86 under WOW64) | MinGW-w64 | **Windows 7 SP1 VM**, natively |
| macOS | arm64 | Apple Clang | CI, build + full test suite |

Debug builds (`-O0`) and ASan/UBSan builds are also part of the CI matrix.

## Notes

* **Windows 7 SP1+** is the minimum. Nothing in the code needs APIs newer than
  the CRT; a `v141` (VS2017) toolset is enough.
* **macOS**: no platform specific code; CI runs on Apple Silicon. Intel Macs
  are expected to work but are not in the matrix (the runner is arm64).
* **ARM**: only cross compiled and emulated here. That proves correctness, not
  speed — do not quote benchmark numbers from qemu.
* **Big endian**: the bit stream is defined bit by bit, so it is endian
  independent; however no big endian target is in the CI matrix.
* The CLI uses `char *` filenames; on Windows, non-ASCII paths are subject to
  the ANSI code page (use `wmain`-style handling if you need UTF-8 paths).
