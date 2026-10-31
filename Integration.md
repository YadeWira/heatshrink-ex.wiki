# Integration

## Vendoring the sources

heatshrink is small enough to copy into a project. Grab
`heatshrink-ex-<version>-vendor.tar.gz` from the release page, which contains
the six files flat in `hs/`:

    hs/heatshrink_common.h
    hs/heatshrink_config.h
    hs/heatshrink_encoder.h   + hs/heatshrink_encoder.c
    hs/heatshrink_decoder.h   + hs/heatshrink_decoder.c

Build the two `.c` files with the rest of your project; there is no build
system or dependency to add. `HEATSHRINK_DYNAMIC_ALLOC` (default 1) and the
static sizes live in `heatshrink_config.h`, all wrapped in `#ifndef` so they can
also be overridden with `-D`.

## As a CMake subproject

    add_subdirectory(third_party/heatshrink-ex)
    target_link_libraries(my_app PRIVATE heatshrink::heatshrink_dynamic)

## Against an installed copy

    find_package(heatshrink 0.5 CONFIG REQUIRED)
    target_link_libraries(my_app PRIVATE heatshrink::heatshrink)

## Storing the settings

heatshrink does not put `-w`/`-l` in the stream. A container that wants to be
self-describing should store at least two bytes before the bit stream, for
example:

    magic   'H' 'S'
    flags   version (4 bits) | window_sz2 (4 bits)
    further lookahead_sz2, uncompressed size, checksum ...
    payload raw heatshrink bit stream

`heatshrink-ex` keeps the payload raw on purpose so that existing embedded
decoders keep working; a self-describing frame is planned for a later release
and will be opt-in.

## zpaq-std integration

`zpaq-std` vendors the codec into `compressors/hs` (six files, unmodified) and
drives it through its own `hs_wrapper.c`, which stays in its tree. Integration
is therefore a file replacement, not a library dependency.

* Compile with `HEATSHRINK_DYNAMIC_ALLOC 1` and `HEATSHRINK_USE_INDEX 1`.
* Whole zpaq blocks (up to tens of MB) are passed through
  `sink`/`poll`/`finish`; the decoder input buffer is 256 bytes.
* Compression levels `-ma:hs` store `w` and `l` in the first byte of the zpaq
  stream (low nibble `w`, high nibble `l`): `0 = w11 l4`, `1 = w13 l5`,
  `2 = w14 l6`. `w15` is not enabled because the ZPAQHS decoder would have to
  support it; measured gain over `w14 l6` on 10 MB of mixed data is +0.3
  percentage points at 60 % of the speed.
* Streams are byte-identical to upstream 0.4.1 for `w <= 14` (198
  file/parameter combinations verified), so existing archives remain valid.

Verified by `zpaq-std` on 2026-10-22:

* levels 0, 1 and 2 produce byte-identical output to 0.4.1 on two corpora;
* zpaq 7.15 (ZPAQHS) extracts every block identically;
* `codec_check` under ASan/UBSan over ~69,000 damaged blocks: no memory errors
  and no UBSan warnings;
* compiles cleanly with their Makefile.

`w15` stays disabled for now, by mutual agreement, until the ZPAQHS decoder
supports it.

**Shipped** in [zpaq-std 2.0.3](https://github.com/YadeWira/zpaq-std/releases/tag/v2.0.3)
(2026-10-31), after 1.6.0 introduced it. The six files vendored in its
`compressors/hs` are byte-identical to tag `v0.7.2` (verified against the
v2.0.3 tree), and `-ma:hs` output is unchanged since zpaq-std 1.6.0. Levels
0/1/2 produce the same bytes as heatshrink 0.4.1; verified on native Windows 7
x86 and x64, and the results are readable by zpaq 7.15, zpaqfranz and older
zpaq-std releases.

With 0.7.2 their 104 MB corpus takes 2.0 / 2.5 / 3.7 s for levels 0/1/2,
down from 3.7 / 5.6 / 11.0 s with 0.7.0 and the same output.
