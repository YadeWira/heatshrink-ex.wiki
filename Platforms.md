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
* **Windows XP SP3 x86** (beyond the supported range): the release x86 binary
  runs there (PE subsystem 4.0, only basic KERNEL32 plus `msvcrt`), and the
  full suite, `-v`, raw/`-f`/`-c` round trips, `-w 15`, `-i 1` and pipes were
  tested on 2026-10-31. It is not a supported target, but nothing in the code
  is known to prevent it.
* **macOS**: no platform specific code; CI runs on Apple Silicon. Intel Macs
  are expected to work but are not in the matrix (the runner is arm64).
* **ARM**: only cross compiled and emulated here. That proves correctness, not
  speed — do not quote benchmark numbers from qemu.
* **Big endian**: the bit stream is defined bit by bit, so it is endian
  independent; however no big endian target is in the CI matrix.
* The CLI uses `char *` filenames; on Windows, non-ASCII paths are subject to
  the ANSI code page (use `wmain`-style handling if you need UTF-8 paths).

## Verification log for v0.7.2

* Bug hunt before the release: 2000 library fuzz cases (random, mutated,
  truncated and extended streams), 1000 CLI cases (malformed frames and random
  arguments) under ASan+UBSan, a 19 case malformed header matrix, pipes and
  `-i 1`; plus 400 random differential comparisons against 0.7.0 and the
  one-byte chain path (identical bytes). All clean.
* The new zero-sized output buffer test passes on x86_64, i686, and Windows 7
  x86/x64 (12,286 + 1,600 tests).
* `-v` output verified on real Windows 7 x86 and x64 (the `%llu` formatting
  works with the msvcrt builds).

## Verification log for v0.7.1

* The two-byte search chains produce **byte-identical output**: 240
  data/parameter combinations (windows 6..15, lookahead 3..5, eight files of
  different kinds), the expected-byte vectors in the test suite, and the old
  one-byte path (`HEATSHRINK_HASH_BITS=0`) all match.
* CTest 3/3 in Release, Debug and ASan+UBSan; CI green on the 12 job matrix.
* Encode speed on the 9.8 MB mixed corpus: 17.6 -> 30.2 MB/s at `w11l4`,
  4.0 -> 17.0 at `w14l6`, 2.1 -> 9.9 at `w15l6`; a 40 MB file at `w14l6` goes
  from 4.2 to 17.3 MB/s.

## Verification log for v0.7.0

* CI: 13 jobs green on the release commit; CTest 3/3 in Release, Debug and
  ASan+UBSan locally.
* The `-c` extension is checked against known values (22,000-byte file, CRC32
  `0x62e2aedc`, validated with zlib), extra bytes after the payload are
  detected, the output file is removed on failure, and `-c` from a pipe is
  rejected.
* 40 MB round trip with `-c` at `w14 l6`, size and CRC verified.
* The Windows x86 release binary verifies a `-c` archive under Wine.

## Verification log for v0.6.0

* CI: 13 jobs green on the release commit; CTest 3/3 in Release, Debug and
  ASan+UBSan locally.
* New frame cases pass on Linux, macOS, MSVC and MinGW: auto-detection,
  matching and contradictory `-w`/`-l`, truncated and bogus headers, empty
  input, pipe use and `-w 15`.
* Raw output re-checked byte-identical to upstream 0.4.1, and the release
  Windows binaries (x86 under Wine) round trip a framed stream.

## Verification log for v0.5.0

Run against the exact tag (`git archive v0.5.0`), before freezing the release:

* `ctest`: 3/3 in Release, Debug (`-O0`) and ASan+UBSan builds; CI green on the
  13 job matrix.
* Windows 7 SP1 x64 (native VM): x86 and x64 release binaries, cross
  architecture round trips (32→64 and 64→32) of 5 MB at `w11l4`, `w13l5`,
  `w14l6` and `w15l6`, plus the full suites on both architectures (12,285 +
  1,600 tests each, 0 failures).
* Native **Windows 7 x86 (32-bit OS)**: covered by zpaq-std 1.6.0, which
  creates and extracts `-ma:hs` levels 0/1/2 identically on Win7 x86 and x64,
  and whose output is readable by zpaq 7.15 and zpaqfranz.
* Edge sizes 0, 1, 2, 3, 16, 255, 256, 257, 1023 … 65,537, 1 MiB and 8 MiB:
  round trip OK and byte-identical to upstream 0.4.1 for `w11l4`, `w13l5` and
  `w14l6`.
* 40 MB round trip at `w14l6` and `w15l6`, both decode with upstream 0.4.1.
* Decoder fuzz under ASan/UBSan: 1,800 cases (random streams, valid streams,
  mutated and truncated streams) with random `sink` chunks and `poll` buffer
  sizes, all `w`/`l` values: no memory errors, no UBSan reports, no hangs, no
  round-trip mismatches.
