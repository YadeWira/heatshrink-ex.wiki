# Testing

## The three suites

| Test | What it covers |
|---|---|
| `heatshrink_dynamic` | The encoder and decoder state machines with runtime allocation: round trips over many sizes and `w`/`l` combinations, the expected-byte vectors, the two-byte search chains against the one-byte path and against 0.4.1 output, and the "theft" tests that feed a decoder through odd `sink`/`poll` chunk sizes |
| `heatshrink_static` | The same round trips with `HEATSHRINK_DYNAMIC_ALLOC=0` |
| `cli_roundtrip` | End-to-end through the binary: raw, framed and `-c` streams, `-w 15`, empty input, pipes, malformed and truncated headers, a contradictory `-w`/`-l`, and the refusal to write the output over the input (same path, hard link, symlink) |

## How to run them

```sh
cmake -S . -B build
cmake --build build --parallel
ctest --test-dir build --output-on-failure
```

For a cross build, point CMake at an emulator:

```sh
cmake -S . -B build-arm64 -DCMAKE_SYSTEM_NAME=Linux \
    -DCMAKE_C_COMPILER=aarch64-linux-gnu-gcc \
    "-DCMAKE_CROSSCOMPILING_EMULATOR=qemu-aarch64;-L;/usr/aarch64-linux-gnu"
cmake --build build-arm64 --parallel
ctest --test-dir build-arm64
```

## What the CI runs

Twelve jobs: Linux x86_64 with GCC and with Clang, i686, shared libraries, `-O0` Debug,
ASan+UBSan, and AArch64 under QEMU; Windows x86 and x64 with MSVC and with MinGW-w64; macOS arm64.
Each one builds and runs all three suites. A release requires all of them green, plus the real-VM
checks in [Platforms](Platforms).

## What counts as passing

`100% tests passed, 3 tests failed: 0` in each configuration, with `HEATSHRINK_WERROR=ON` where the
job sets it. A test that crashes in `-O0` or trips a sanitizer counts as a failure even if the
Release build passes.

## Verification logs

### Unreleased: same-file guard on real Windows

On 2026-12-03, static MinGW-w64 builds from commit `e5d17af` were run natively on the Windows 10
VM (x86_64) and the Windows 7 SP1 VM (x86), with a 400,000-byte random input:

* `-V`; raw round trip at `w11l4` and `w15l6`; `-c` round trip with size and CRC32 verified;
  pipe (`type in | heatshrink -e > out`, then back) — all byte-identical.
* Output equal to the input refused with exit 1 and the input intact, through the same path, a
  hard link (`mklink /H`) and a symlink (`mklink`). Both VMs allow creating both link kinds.

Every check passed on both VMs. These are not the release zips: the checklist repeats the run
with the published binaries before a release.

### v0.7.2

* 2,000 library fuzz cases (random, mutated, truncated and extended streams) and 1,000 CLI cases
  (malformed frames, random arguments) under ASan+UBSan; a 19-case malformed header matrix, pipes
  and `-i 1`. Clean.
* 400 random differential comparisons against 0.7.0 and the one-byte chain path: identical bytes.
* The zero-sized output buffer test passes on x86_64, i686 and Windows 7 x86/x64 (12,286 + 1,600
  tests).
* `-v` output verified on real Windows 7 x86 and x64 (the `%llu` formatting works with the
  `msvcrt` builds).

### v0.7.1

* The two-byte search chains produce byte-identical output: 240 data/parameter combinations
  (windows 6..15, lookahead 3..5, eight files of different kinds), the expected-byte vectors, and
  the old one-byte path (`HEATSHRINK_HASH_BITS=0`).
* CTest 3/3 in Release, Debug and ASan+UBSan; CI green on the 12-job matrix.

### v0.7.0

* The `-c` extension checked against known values (22,000-byte file, CRC32 `0x62e2aedc`, validated
  with zlib), extra bytes after the payload detected, the output removed on failure, `-c` from a
  pipe rejected.
* 40 MB round trip with `-c` at `w14 l6`, size and CRC verified; the Windows x86 release binary
  verifies a `-c` archive under Wine.

### v0.6.0

* New frame cases on Linux, macOS, MSVC and MinGW: auto-detection, matching and contradictory
  `-w`/`-l`, truncated and bogus headers, empty input, pipes and `-w 15`.
* Raw output re-checked byte-identical to upstream 0.4.1 on 198 file/parameter combinations.

### v0.5.0

* CTest 3/3 in Release, Debug and ASan+UBSan.
* Windows 7 SP1 x64: x86 and x64 release binaries, cross-architecture round trips (32→64 and
  64→32) of 5 MB at `w11l4`, `w13l5`, `w14l6` and `w15l6`, plus the full suites on both
  architectures (12,285 + 1,600 tests each, 0 failures).
* Decoder fuzz under ASan/UBSan: 1,800 cases (random, valid, mutated and truncated streams, random
  `sink` and `poll` sizes, all `w`/`l`): no memory errors, no UBSan reports, no hangs, no
  round-trip mismatches.
* Edge sizes 0, 1, 2, 3, 16, 255, 256, 257, 1023 … 65,537, 1 MiB and 8 MiB round trip and are
  byte-identical to upstream 0.4.1 for `w11l4`, `w13l5` and `w14l6`.
