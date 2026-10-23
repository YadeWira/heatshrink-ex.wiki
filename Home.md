# heatshrink-ex

A multiplatform fork of [heatshrink](https://github.com/atomicobject/heatshrink),
the data compression/decompression library for embedded and real-time systems.

**The bit stream is identical to upstream heatshrink 0.4.x.** Files compressed
with this fork decode with the original tool and vice versa; no header, no
format change.

## Why this fork

| | upstream | heatshrink-ex |
|---|---|---|
| Linux x86 / x86_64 / ARMv7 / AArch64 | via plain Makefile | CMake, 32 and 64 bit, static and shared |
| Windows x86 / x64 | not supported | MSVC 2017+ and MinGW-w64, **Windows 7 SP1+** |
| macOS (Intel / Apple Silicon) | untested since Yosemite | CI on `macos-latest` |
| `heatshrink` CLI on Windows | needs `getopt.h` / `err.h` | portable, binary-safe stdio, `-V` |
| settings in the stream | no | optional 8-byte frame (`-f`), raw by default |
| integrity check | no | optional size + CRC32 in the frame (`-c`) |
| `-w 15` (15-bit window) | expands data (9/8) or hangs | works |
| Empty input | crash (out-of-bounds read) | works |
| `decoder_poll` with an exactly sized buffer | returns `MORE` forever | returns `EMPTY` |
| C++ / MSVC C mode | needs patches | `extern "C"`, no flexible array members |

## Quick start

    git clone https://github.com/YadeWira/heatshrink-ex
    cd heatshrink-ex
    cmake -S . -B build
    cmake --build build
    ctest --test-dir build
    cmake --install build --prefix /usr/local

    echo "hello hello hello" | heatshrink -e - | heatshrink -d -

## Documentation

* [[Building]] — CMake options, cross compiling, installation
* [[Platforms]] — what is verified where, and how
* [[Command line tool]] — options and examples
* [[API]] — encoder/decoder state machines, static and dynamic allocation
* [[Integration]] — vendoring, CMake consumers, embedding in another project
* [[FAQ]] — the classic "my output decodes to garbage" and friends

## License

ISC, same as upstream. The original library is by Scott Vokes
(`HEATSHRINK_AUTHOR` in `heatshrink_common.h`); see `LICENSE`.
