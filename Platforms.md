# Platforms

heatshrink-ex is plain C99 with the C standard library as its only dependency. There are no
POSIX-only calls in the command line tool: file I/O uses `fopen`/`fread`/`fwrite` in binary mode
and the option parser is built in.

## Supported and verified

Everything below is exercised by CI on every push (`.github/workflows/ci.yml`), except Windows 7
and Windows XP, which were verified manually.

| Platform | Arch | Compiler | How |
|---|---|---|---|
| Linux | x86_64 | GCC | CI: build and the three test suites |
| Linux | x86_64 | Clang | CI: build and tests |
| Linux | x86 (i686) | GCC `-m32` | CI: build and tests |
| Linux | x86_64 | GCC, shared libraries | CI: build and tests |
| Linux | x86_64 | GCC, `-O0` Debug | CI: build and tests |
| Linux | x86_64 | GCC, ASan + UBSan | CI: build and tests |
| Linux | AArch64 | GCC cross | CI: tests under `qemu-aarch64 -L …` |
| Windows | x86 (Win32) | MSVC 2022 | CI: build and tests |
| Windows | x86_64 | MSVC 2022 | CI: build and tests |
| Windows | x86, x86_64 | MinGW-w64 (MSYS2, Ninja) | CI: build and tests |
| macOS | arm64 | Apple Clang | CI (Apple Silicon runner): build and tests |
| Windows | x86_64 | MinGW-w64, static | **Windows 10 VM**, natively (2026-12-03) |
| Windows | x86 | MinGW-w64, static | **Windows 7 SP1 VM**, natively (2026-12-03) |

That is twelve CI jobs: Linux x86_64 GCC, Clang, i686, shared, debug, sanitizers and AArch64; MSVC
Win32 and x64; MinGW 32 and 64; macOS arm64.

Rows marked CI are compiled and tested on GitHub's runners (Windows Server for the MSVC and MinGW
jobs). Windows 10 and Windows 7 are manual VM runs, not CI jobs; the output-equals-input guard and
the round trips were exercised there on 2026-12-03 (see [Testing](Testing#unreleased-same-file-guard-on-real-windows)).
The release checklist repeats the run with the published binaries.

## Notes

* **Windows 7 SP1** is the minimum. Nothing in the code needs APIs newer than the CRT; a v141
  (VS2017) toolset is enough.
* **Windows XP SP3 x86** is beyond the supported range: the release x86 binary runs there (PE
  subsystem 4.0, only basic KERNEL32 plus `msvcrt`), and the full suite, `-v`, raw/`-f`/`-c` round
  trips, `-w 15`, `-i 1` and pipes were tested on 2026-10-31. It is not supported and not in CI.
* **macOS**: Apple Silicon only. Intel Macs were dropped from the supported and tested platforms
  (the code is still plain C99 and may build there). There is no macOS specific code.
* **ARM**: AArch64 is cross compiled and emulated here. That proves correctness, not speed — do not
  quote benchmark numbers from qemu. 32-bit ARM (ARMv7) is not supported.
* **Big endian**: the bit stream is defined bit by bit, so it is endian independent; however no
  big-endian target is in the CI matrix.
* The CLI uses `char *` filenames; on Windows, non-ASCII paths are subject to the ANSI code page
  (use the library with your own file handling if you need UTF-8 paths).

## Release verification

Before a release, the checklist requires proving the binary on the real VMs, not just CI: Windows
10 for the main path, Windows 7 for 32-bit specifics and, when the project declares the XP extra,
the XP VM. The logs of what was run for each release are in [Testing](Testing).
