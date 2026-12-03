# Library API and integration

Both headers (`heatshrink_encoder.h`, `heatshrink_decoder.h`) expose a push/poll state machine. They
are C99, include `extern "C"` guards, and take a `const uint8_t *` input buffer in `sink()`.

## Dynamic allocation

```c
heatshrink_encoder *hse = heatshrink_encoder_alloc(window_sz2, lookahead_sz2);
heatshrink_decoder *hsd = heatshrink_decoder_alloc(input_buf_size,
                                                   window_sz2, lookahead_sz2);
/* ... */
heatshrink_encoder_free(hse);
heatshrink_decoder_free(hsd);
```

`alloc()` returns `NULL` for invalid settings (`window_sz2` outside 4..15, `lookahead_sz2` outside
3..`window_sz2-1`, decoder input buffer size 0). Always check it — `free(NULL)` is safe, but there
is nothing to encode with.

## Static allocation

Set `HEATSHRINK_DYNAMIC_ALLOC=0` in `heatshrink_config.h` and:

```c
static heatshrink_encoder hse;
heatshrink_encoder_reset(&hse);
```

The window/lookahead sizes then come from `HEATSHRINK_STATIC_WINDOW_BITS` and
`HEATSHRINK_STATIC_LOOKAHEAD_BITS`.

## The loop

```c
size_t sunk = 0, polled = 0, count = 0;
uint8_t out[4096];

while (sunk < input_size) {
    heatshrink_encoder_sink(hse, input + sunk, input_size - sunk, &count);
    sunk += count;                       /* may be 0 if the buffer is full */

    HSE_poll_res pres;
    do {
        pres = heatshrink_encoder_poll(hse, out + polled, sizeof(out) - polled, &count);
        if (pres < 0) { /* error */ }
        polled += count;
    } while (pres == HSER_POLL_MORE);
}

while (heatshrink_encoder_finish(hse) != HSER_FINISH_DONE) {
    HSE_poll_res pres;
    do {
        pres = heatshrink_encoder_poll(hse, out + polled, sizeof(out) - polled, &count);
        polled += count;
    } while (pres == HSER_POLL_MORE);
}
```

The decoder is the mirror image: `sink` compressed bytes, `poll` decompressed bytes, then call
`heatshrink_decoder_finish()` and keep polling until it returns `HSDR_FINISH_DONE`.

Rules that matter:

* `sink()` after `finish()` is a misuse (`HSER_SINK_ERROR_MISUSE`); `reset()` the state machine to
  reuse it.
* `poll()` needs a non-empty output buffer: with a zero sized one it returns
  `HSDR_POLL_ERROR_MISUSE` (the encoder returns `HSER_POLL_ERROR_MISUSE`), so a caller cannot spin
  forever waiting for space it never gets.
* `POLL_MORE` means "call again with space in the output buffer". The decoder no longer reports
  `MORE` when it is merely waiting for input, so a buffer that is exactly the size of the decoded
  data terminates correctly (0.5.0, upstream #74).
* One state machine per thread; the objects hold no global state.

## Sizes and memory

Encoder memory is `2 << window_sz2` bytes plus, with `HEATSHRINK_USE_INDEX`, a `uint16_t` index of
the same number of entries. Decoder memory is `(1 << window_sz2) + input_buffer_size` bytes. For
`w14`: 32 KiB + 64 KiB (encoder) and 16 KiB + 256 B (decoder). For `w15`: 64 KiB + 128 KiB and
32 KiB + 256 B. See `heatshrink_encoder_alloc()` in `src/heatshrink_encoder.c` for the exact
allocation.

## ABI

0.5.0 changed `struct hs_index` (16-bit unsigned positions, `size_t` size) and replaced flexible
array members with `[1]` arrays plus `offsetof`-based allocation. Recompile anything built against
upstream 0.4.x; the API is source compatible apart from `sink()` taking `const uint8_t *` (which is
assignment compatible for normal callers).

## Vendoring the sources

heatshrink is small enough to copy into a project. `heatshrink-ex-<version>-vendor.tar.gz` from the
release page contains the six files flat in `hs/`:

```
hs/heatshrink_common.h
hs/heatshrink_config.h
hs/heatshrink_encoder.h   + hs/heatshrink_encoder.c
hs/heatshrink_decoder.h   + hs/heatshrink_decoder.c
```

Build the two `.c` files with the rest of your project; there is no build system or dependency to
add. `HEATSHRINK_DYNAMIC_ALLOC` (default 1) and the static sizes live in `heatshrink_config.h`, all
wrapped in `#ifndef` so they can also be overridden with `-D`.

## As a CMake subproject or installed package

```cmake
add_subdirectory(third_party/heatshrink-ex)
target_link_libraries(my_app PRIVATE heatshrink::heatshrink_dynamic)
```

```cmake
find_package(heatshrink 0.7 CONFIG REQUIRED)
target_link_libraries(my_app PRIVATE heatshrink::heatshrink)
```

## Storing the settings

heatshrink does not put `-w`/`-l` in the stream. A container that wants to be self-describing should
store at least two bytes before the bit stream, for example:

```
magic   'H' 'S'
flags   version (4 bits) | window_sz2 (4 bits)
further lookahead_sz2, uncompressed size, checksum ...
payload raw heatshrink bit stream
```

heatshrink-ex keeps the payload raw on purpose so that existing embedded decoders keep working. Its
own frame (`-f`, `-c`) is one such container, described in
[Using heatshrink](Using-heatshrink#framed-streams).

## zpaq-std integration

zpaq-std vendors the codec into `compressors/hs` (six files, unmodified) and drives it through its
own `hs_wrapper.c`, which stays in its tree. Integration is a file replacement, not a library
dependency.

* Compile with `HEATSHRINK_DYNAMIC_ALLOC 1` and `HEATSHRINK_USE_INDEX 1`.
* Whole zpaq blocks (up to tens of MB) go through `sink`/`poll`/`finish`; the decoder input buffer
  is 256 bytes.
* `-ma:hs` levels store `w` and `l` in the first byte of the zpaq stream: `0 = w11 l4`,
  `1 = w13 l5`, `2 = w14 l6`. `w15` is not enabled because the ZPAQHS decoder would have to support
  it; measured gain over `w14 l6` on 10 MB of mixed data is +0.3 percentage points at 60% of the
  speed.
* Streams are byte-identical to upstream 0.4.1 for `w <= 14`, so existing archives remain valid.

Shipped in [zpaq-std 2.0.3](https://github.com/YadeWira/zpaq-std/releases/tag/v2.0.3): the six
vendored files are byte-identical to tag `v0.7.2`, `-ma:hs` output is unchanged since 1.6.0, and it
is verified on Windows 7 x86 and x64 and readable by zpaq 7.15 and zpaqfranz.
