# Releases

The stream is the compatibility promise: "Stream changed?" says whether a release altered the bytes
produced or accepted. A release that changes nothing in the stream keeps existing archives readable
and byte-identical.

| Version | Date | What changed | Stream changed? |
|---|---|---|---|
| Unreleased | — | CLI refuses an output that resolves to the input (same path, symlink, hard link); README and wiki rewritten to the family documentation standard | No |
| [0.7.2](https://github.com/YadeWira/heatshrink-ex/releases/tag/v0.7.2) | 2026-10-31 | `decoder_poll()` with a zero-sized output buffer returns `HSDR_POLL_ERROR_MISUSE` instead of looping; `HEATSHRINK_HASH_BITS` outside 0..16 is a compile error | No |
| [0.7.1](https://github.com/YadeWira/heatshrink-ex/releases/tag/v0.7.1) | 2026-10-31 | Two-byte search chains: encoder 1.7x-4.7x faster with byte-identical output (`HEATSHRINK_HASH_BITS`, default 9) | No |
| [0.7.0](https://github.com/YadeWira/heatshrink-ex/releases/tag/v0.7.0) | 2026-10-23 | `-c`: 12 extra header bytes with the uncompressed size and a CRC32, verified on decode | No (new optional frame extension) |
| [0.6.0](https://github.com/YadeWira/heatshrink-ex/releases/tag/v0.6.0) | 2026-10-23 | `-f`: optional 8-byte frame header with `w`, `l` and version | No (new optional header) |
| 0.5.0 | 2026-10-22 | Portable CMake build, CLI without POSIX headers, MSVC/C++ support, `-w 15` fixed, empty input fixed, `decoder_poll` exact-buffer fix | No (fixes only) |
| 0.4.1 | 2015-11-01 | Upstream base (heatshrink by Scott Vokes) | — |

## How a release is made

The checklist is in `RELEASING.md`: all twelve CI jobs green, the test suites in Release, Debug and
ASan+UBSan, the real-VM checks (Windows 10, Windows 7, and the XP VM when declared), the release
notes starting with "Library: changed/unchanged", the artifacts from `./make-release.sh`, and a
heads-up to downstream consumers (zpaq-std vendors the codec).

Release notes: <https://github.com/YadeWira/heatshrink-ex/releases>. The per-version detail,
including the verification log, is in `CHANGELOG.md` and [Testing](Testing).
