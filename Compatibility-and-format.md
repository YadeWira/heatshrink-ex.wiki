# Compatibility and format

## The bit stream

heatshrink is LZSS: the encoder walks the input and, for each position, either copies a literal or
emits a back-reference to a match in the last 2^`w` bytes, with a maximum match length of 2^`l`.
Bits are written least significant first with no byte alignment, so a stream is a sequence of one
tag bit plus either 8 data bits (literal) or `w + l` reference bits.

The two parameters are the window (`w`, 4..15) and the lookahead (`l`, 3..`w-1`). The tool's
defaults are `w = 11` and `l = 4`.

**The parameters are not stored in a raw stream.** A decoder must be given the same `w` and `l` used
to encode, or it decodes garbage; this is upstream's design, not a bug.

## Upstream compatibility

| What | Compatibility |
|---|---|
| Raw streams, `-w 4..14` | Byte-identical to upstream heatshrink 0.4.1, in both directions |
| Raw streams, `-w 15` | Unique to this line: upstream's 15-bit index was broken (see below) |
| Framed streams (`-f`, `-c`) | An addition; upstream tools do not read the header and see it as stream data |
| API | Source compatible with 0.4.x except `sink()` taking `const uint8_t *`; recompile (see [Library API](Library-API)) |

**Every stream heatshrink-ex has written, and every heatshrink 0.4.1 stream, still decodes** with
the settings it was written with. That is what has been verified: byte-identical output against
0.4.1 for `-w 4..14`, and round trips of every release's own streams. Pre-0.4 upstream versions
are not verified; 0.4.0 still accepted `lookahead_sz2 == window_sz2`, a setting removed in 0.4.1
and not supported here. The `-w 15` output from this line decodes with both the fixed encoder and
the upstream decoder (the decoder was never the broken part). Frames written since 0.6.0 keep
decoding; the 0.6.0 format (`-f` without `-c`) has no checksum and is still accepted.

The upstream `-w 15` failure: positions in the search index were signed 16-bit, so the maximum
window overflowed, the encoder emitted literals only (exactly 9/8 of the input) and could loop
forever on inputs of 32 KiB or more (upstream #55, #86). 0.5.0 stores positions in `uint16_t` with
an explicit sentinel.

## The frame

The optional 8-byte header (`-f`) carries the version, the flags, `w` and `l`; `-c` extends it to 20
bytes with the uncompressed size and a CRC32 of the uncompressed data. The payload is the unchanged
raw stream. Decoding auto-detects the magic and takes the settings from the header; a contradicting
`-w`/`-l` is an error, and `-r` forces raw interpretation.

The exact layout is in [Using heatshrink](Using-heatshrink#framed-streams). A container of your own
can store more: the payload is raw and self-contained, so wrap it however your protocol needs.

## Damaged input

| Stream | What the decoder checks |
|---|---|
| Raw, or `-f` | That it decodes without running out of bits; no checksum, no declared size |
| `-c` | Declared size and CRC32; on a mismatch it exits 1 and removes the partial output |

There is no repair and no authentication: `-c` detects accidental corruption, not a forged stream.
For raw streams, a truncated or damaged input can decode to damaged output; add your own checksum
in the container if you need one.

## Limits

* Incompressible data grows to about 112.5% (9 bits per byte). That is inherent to the format.
* Encoder memory is `2 << w` bytes plus an index of `2 << w` 16-bit entries with
  `HEATSHRINK_USE_INDEX=ON`; decoder memory is `(1 << w) + input_buffer_size`. At `w 15` that is
  64 KiB + 128 KiB for the encoder and 32 KiB + 256 B for the decoder. See
  [Library API](Library-API#sizes-and-memory).
* The stream is defined bit by bit and is endian independent; no big-endian target is in the CI
  matrix, however.

## History of the stream

| Version | Stream changed? |
|---|---|
| 0.7.x | No: the faster search chains skip only candidates that could not match |
| 0.6.0 | No: added the optional frame (`-f`) in front of the same payload |
| 0.5.0 | No: fixed `-w 15`, empty input and `decoder_poll`; raw output unchanged |
| 0.4.1 | Upstream base |

See [Releases](Releases) for dates and details.
