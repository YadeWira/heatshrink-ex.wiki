# heatshrink-ex

A maintained line of [heatshrink](https://github.com/atomicobject/heatshrink), the LZSS
compression library for embedded and real-time systems, with a portable build, a command-line tool
and the upstream bitstream kept intact.

**Every stream heatshrink-ex has written, and every heatshrink 0.4.1 stream, still decodes** with
the settings it was written with; for `-w 4..14` the streams are byte-identical to upstream 0.4.1
in both directions.

heatshrink compresses byte streams with LZSS using tens to hundreds of bytes of state. It is meant
for devices that cannot afford a general-purpose codec, not for maximum ratio: on the Silesia
corpus at the default settings it stores 47.9% of the input (2.09x), and incompressible data grows
by 12.5% because every byte becomes a literal. See [Benchmarks](Benchmarks) for speeds and
[Compatibility and format](Compatibility-and-format) for what the format does and does not carry.

```sh
heatshrink -e data.bin data.hs         # compress (raw stream, -w 11 -l 4 by default)
heatshrink -d -w 11 -l 4 data.hs out   # decompress
```

The settings are not stored in a raw stream: decode with the same `-w`/`-l`, or encode with `-f` so
the 8-byte frame carries them, and add `-c` to also store and verify the size and a CRC32.

## The c-ex family

| Project | Codec |
|---|---|
| [bcm-ex](https://github.com/YadeWira/bcm-ex) | BCM (BWT + arithmetic coding) |
| **heatshrink-ex** | heatshrink (LZSS) |
| [lizard-ex](https://github.com/YadeWira/lizard-ex) | Lizard (LZ5/LZ4 family) |
| [lz5-ex](https://github.com/YadeWira/lz5-ex) | LZ5 |
| [lzham-ex](https://github.com/YadeWira/lzham-ex) | LZHAM |
| [ultra-fast-lzma2](https://github.com/YadeWira/ultra-fast-lzma2) | fast-lzma2 / LZMA2 |
| [lzfse-ex](https://github.com/YadeWira/lzfse-ex) | LZFSE |
| [FreeArc-ex](https://github.com/YadeWira/FreeArc-ex) | FreeArc archiver |

These projects share a documentation and command-line standard; the code, the format and the
version of each one stay independent.

## Documentation

* [Installing](Installing) — release archives, checksums, build and install
* [Using heatshrink](Using-heatshrink) — every option, examples, pipes, exit codes
* [Compatibility and format](Compatibility-and-format) — the bit stream, the frame header, the promise
* [Benchmarks](Benchmarks) — ratio and speed, with the machine and the method
* [Safety and robustness](Safety-and-robustness) — fuzzing, sanitizers, damaged input, what it does not do
* [Library API](Library-API) — encoder/decoder state machines, static and dynamic allocation, integration
* [Platforms](Platforms) — what is verified where, and by what
* [Building](Building) — CMake options, cross compiling, installation
* [Testing](Testing) — suites, CI matrix, what counts as passing
* [Source layout](Source-layout) — file by file
* [Releases](Releases) — version history, and whether the stream changed
* [FAQ](FAQ) — "my output decodes to garbage" and friends

## License

ISC, same as upstream. The original library is by Scott Vokes (`HEATSHRINK_AUTHOR` in
`heatshrink_common.h`); see `LICENSE`.
