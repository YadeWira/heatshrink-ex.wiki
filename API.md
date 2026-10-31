# API

Both headers (`heatshrink_encoder.h`, `heatshrink_decoder.h`) expose a
push/poll state machine. They are C99, include `extern "C"` guards, and take a
`const uint8_t *` input buffer in `sink()`.

## Dynamic allocation

```c
heatshrink_encoder *hse = heatshrink_encoder_alloc(window_sz2, lookahead_sz2);
heatshrink_decoder *hsd = heatshrink_decoder_alloc(input_buf_size,
                                                   window_sz2, lookahead_sz2);
/* ... */
heatshrink_encoder_free(hse);
heatshrink_decoder_free(hsd);
```

`alloc()` returns `NULL` for invalid settings (`window_sz2` outside 4..15,
`lookahead_sz2` outside 3..`window_sz2-1`, decoder input buffer size 0). Always
check it — `free(NULL)` is safe, but there is nothing to encode with.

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

The decoder is the mirror image: `sink` compressed bytes, `poll` decompressed
bytes, then call `heatshrink_decoder_finish()` and keep polling until it
returns `HSDR_FINISH_DONE`.

Rules that matter:

* `sink()` after `finish()` is a misuse (`HSER_SINK_ERROR_MISUSE`); `reset()`
  the state machine to reuse it.
* `poll()` needs a non-empty output buffer: with a zero sized one it returns
  `HSDR_POLL_ERROR_MISUSE` (the encoder returns `HSER_POLL_ERROR_MISUSE`), so a
  caller cannot spin forever waiting for space it never gets.
* `POLL_MORE` means "call again with space in the output buffer". As of 0.5.0
  the decoder no longer reports `MORE` when it is merely waiting for input, so
  a buffer that is exactly the size of the decoded data terminates correctly.
* One state machine per thread; the objects hold no global state.

## Sizes and memory

Encoder memory is `2 << window_sz2` bytes plus, with `HEATSHRINK_USE_INDEX`, a
`uint16_t` index of the same number of entries. Decoder memory is
`(1 << window_sz2) + input_buffer_size` bytes. For `w14`: 32 KiB + 64 KiB
(encoder) and 16 KiB + 256 B (decoder). For `w15`: 64 KiB + 128 KiB and
32 KiB + 256 B.

See `heatshrink_encoder_alloc()` in `src/heatshrink_encoder.c` for the exact
allocation.

## ABI

0.5.0 changed `struct hs_index` (16-bit unsigned positions, `size_t` size) and
replaced flexible array members with `[1]` arrays plus `offsetof`-based
allocation. Recompile anything that was built against upstream 0.4.x; the API is
source compatible apart from `sink()` taking `const uint8_t *` (which is
assignment compatible for normal callers).
