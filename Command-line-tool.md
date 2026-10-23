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
| `-v` | print input/output sizes and ratio |
| `-V` | print version and exit |
| `-h` | usage |

Options may be bundled (`-dv`) and values attached (`-w11`). `--` ends option
parsing.

## Examples

    heatshrink -e data.bin data.hs          # compress
    heatshrink -d -w 11 -l 4 data.hs out.bin

    cat data.bin | heatshrink -e | ssh host 'heatshrink -d > data.bin'

    for w in 6 7 8 9 10 11 12 13 14 15; do
        heatshrink -e -v -w $w -l 4 data.bin /dev/null
    done

## The one thing everybody gets wrong

**The compression settings are not stored in the stream.** The decoder must be
given the same `-w` and `-l` values that were used to encode. Decoding with the
default (`-w 11`) a file compressed with `-w 10` produces garbage that looks like
a decoder bug — it is not. This is upstream's design decision (see
[issue #56](https://github.com/atomicobject/heatshrink/issues/56)): the stream is
raw LZSS, meant to be wrapped in whatever header your protocol uses.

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
