# Source layout

| Path | What it is |
|---|---|
| `include/heatshrink_common.h` | Version, author and the shared constants and types |
| `include/heatshrink_config.h` | Compile-time knobs: `HEATSHRINK_DYNAMIC_ALLOC`, static window/lookahead, `HEATSHRINK_USE_INDEX`, `HEATSHRINK_HASH_BITS` |
| `include/heatshrink_encoder.h` | Encoder API: `alloc`, `reset`, `sink`, `poll`, `finish`, `free` |
| `include/heatshrink_decoder.h` | Decoder API: `alloc`, `reset`, `sink`, `poll`, `finish`, `free` |
| `src/heatshrink_encoder.c` | The encoder state machine and the search index |
| `src/heatshrink_decoder.c` | The decoder state machine |
| `src/heatshrink.c` | The command-line tool: argument parser, frame header, CRC32, file I/O |
| `src/enc_sm.dot`, `src/dec_sm.dot` | Graphviz drawings of the two state machines (documentation) |
| `test/test_heatshrink_dynamic.c` | Round trips and expected-byte vectors with runtime allocation |
| `test/test_heatshrink_dynamic_theft.c` | Adversarial `sink`/`poll` chunk sizes |
| `test/test_heatshrink_static.c` | The same round trips with static allocation |
| `test/cli_roundtrip.cmake` | End-to-end CLI test script (raw, framed, checksummed, error cases) |
| `test/benchmark` | Small POSIX shell benchmark used while tuning |
| `test/CMakeLists.txt` | Registers the three CTest tests |
| `vendor/greatest.h` | The single-header test framework used by the C suites |
| `cmake/heatshrinkConfig.cmake.in` | The `find_package(heatshrink CONFIG)` package template |
| `packaging/vendor-README.md` | The note placed in the vendor tarball |
| `CMakeLists.txt` | The build: two libraries, the CLI, tests, install and package |
| `Makefile` | Convenience wrapper for POSIX hosts (build, test, clean) |
| `make-release.sh` | Produces the release tarballs, zips and `SHA256SUMS` in `dist/` |
| `.github/workflows/ci.yml` | The 12-job CI matrix |
| `CHANGELOG.md` | Per-release notes, with whether the stream changed |
| `RELEASING.md` | The release checklist |
| `CONTRIBUTING.md` | How to build, test and send changes |
| `LICENSE` | ISC |

The library is the four files in `include/` plus the two `.c` files in `src/`; everything else is
the tool, the tests and the packaging around it.
