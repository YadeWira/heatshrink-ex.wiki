# Command line tool

    Usage:
      heatshrink [-h] [-V] [-e|-d] [-v] [-w SIZE] [-l BITS] [IN_FILE] [OUT_FILE]

`IN_FILE` / `OUT_FILE` default to `-` (standard input / output). On Windows the
streams are switched to binary mode, so piping does not corrupt data.

## Options

| Option | Meaning |
|---|---|
| `-e` | encode (compress) — default |
| `-d` | decode (decompress) |
| `-w SIZE` | base-2 log of the LZSS window size, 4..15 (default 11) |
| `-l BITS` | back-reference length bits, 3..`w-1` (default 4) |
| `-i SIZE` | decoder input buffer size in bytes (default 256) |
| `-f` | encode: write an 8-byte frame header; decode: require one |
| `-c` | encode: add uncompressed size and CRC32 to the frame (implies `-f`) |
| `-r` | decode: treat the input as raw, never as a framed stream |
| `-v` | print input/output sizes and ratio |
| `-V` | print version and exit |
| `-h` | usage |

Options may be bundled (`-dv`) and values attached (`-w11`). `--` ends option
parsing.

## Examples

    heatshrink -e data.bin data.hs          # compress (raw stream)
    heatshrink -d -w 11 -l 4 data.hs out.bin

    heatshrink -e -f -w 13 -l 5 data.bin data.hs   # framed stream
    heatshrink -d data.hs out.bin                  # settings come from the frame

    heatshrink -e -c -w 13 -l 5 data.bin data.hs   # framed + size + CRC32
    heatshrink -d data.hs out.bin                  # verified while decoding

    cat data.bin | heatshrink -e | ssh host 'heatshrink -d > data.bin'

    for w in 6 7 8 9 10 11 12 13 14 15; do
        heatshrink -e -v -w $w -l 4 data.bin /dev/null
    done

## Framed streams

`-f` writes an eight byte header in front of the bit stream:

| offset | bytes | field |
|---|---|---|
| 0 | 4 | magic `H` `S` `H` `R` |
| 4 | 1 | version (1) |
| 5 | 1 | flags (0, reserved) |
| 6 | 1 | `window_sz2` (4..15) |
| 7 | 1 | `lookahead_sz2` (3..14) |

The payload is still the raw heatshrink stream. With `-f` alone there is no
length field and no checksum: integrity belongs to the container.

`-c` adds twelve more bytes (flag bit 0 set):

| offset | bytes | field |
|---|---|---|
| 8 | 8 | uncompressed size, 64-bit little endian |
| 16 | 4 | IEEE CRC32 of the uncompressed data, 32-bit little endian |

Decoding verifies both and exits with status 1 (removing the partial output
file) on a mismatch. `-c` reads the input twice, so it needs a regular input
file; the checksum is in the header, so decoding from a pipe still works.

Decoding detects the header by
its magic and takes the settings from it; a command line `-w`/`-l` that
contradicts the header is an error. `-f` on decode requires a framed input,
`-r` forces raw interpretation (useful for the very unlikely raw stream that
starts with the magic).

Frames are opt-in: without `-f` the output is unchanged raw heatshrink, byte
compatible with upstream 0.4.x. Frames written by 0.6.0 (`-f` without `-c`)
carry no checksum and keep decoding. Binaries older than 0.6.0 will decode a framed
file as garbage, so keep raw streams for embedded targets.

## The one thing everybody gets wrong

**The compression settings are not stored in the stream.** The decoder must be
given the same `-w` and `-l` values that were used to encode. Decoding with the
default (`-w 11`) a file compressed with `-w 10` produces garbage that looks like
a decoder bug — it is not. This is upstream's design decision (see
[issue #56](https://github.com/atomicobject/heatshrink/issues/56)): the stream is
raw LZSS, meant to be wrapped in whatever header your protocol uses.

The exception is a framed stream (`-f`): the header carries `-w` and `-l`, so
`heatshrink -d` alone is enough.

Use `-v` to see the settings that were used:

    $ heatshrink -e -v -w 10 -l 5 data.bin data.hs
    data.bin 63.21 %     153374 -> 56424 (-w 10 -l 5)

## Notes

* Empty input is valid: it produces an empty stream, which decodes to an empty
  file (fixed in 0.5.0).
* Incompressible data expands to about 112.5 % (1 tag bit per literal byte).
  That is inherent to the format; see upstream issues #17 and #99.
* `-w 15` works in 0.5.0 and later (it was broken upstream), but larger windows
  are not always better: measure with `-v` on your own data.
