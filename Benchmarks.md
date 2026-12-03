# Benchmarks

heatshrink trades ratio for a tiny decoder and bounded memory; it is not meant to beat LZMA-class
codecs. The numbers below say what it costs and what it gives.

## Silesia, aggregate

`silesia.tar` (211,957,760 bytes), single-threaded, through the CLI (`heatshrink -e` / `-d`), times
include file I/O:

| Settings | Compressed | Ratio | Compress | Decompress |
|---|---:|---:|---:|---:|
| `-w 8 -l 4` | 119,038,128 | 56.16% | 8.9 MB/s | 16.9 MB/s |
| `-w 11 -l 4` (default) | 101,453,506 | 47.86% | 8.1 MB/s | 19.4 MB/s |
| `-w 14 -l 6` | 86,115,732 | 40.63% | 4.5 MB/s | 22.1 MB/s |

heatshrink-ex 0.7.2, Intel Xeon E5-2697A v4 @ 2.60 GHz (64 cores, one used), Linux x86_64,
GCC 14.2.0, measured 2026-12-02.

How it was measured:

```sh
time heatshrink -e -w 11 -l 4 silesia.tar s11.hs
time heatshrink -d -w 11 -l 4 s11.hs s11.out
cmp silesia.tar s11.out
```

Larger windows buy ratio with time; `-w 15 -l 6` is slower still and is only worth it when the data
has long-range repetition. The default (`w 11 l 4`) is the embedded-friendly point.

## Speed-ups from 0.7.1

The two-byte search chains (`HEATSHRINK_HASH_BITS=9`, the default) keep the same output bytes and
speed up encoding. Measured on the 9.8 MB mixed corpus:

| Settings | 0.7.0 | 0.7.2 |
|---|---:|---:|
| `w11l4` | 17.6 MB/s | 30.2 MB/s |
| `w14l6` | 4.0 MB/s | 17.0 MB/s |
| `w15l6` | 2.1 MB/s | 9.9 MB/s |

A 40 MB file at `w14l6` goes from 4.2 to 17.3 MB/s. The smaller corpus fits in cache, which is why
its numbers are higher than the Silesia ones above; both are honest for their working set.
`-DHEATSHRINK_HASH_BITS=0` restores the old path (and costs 1 KB less transient stack).

## Downstream: zpaq-std

zpaq-std 2.0.3 vendors the six library files and exposes the codec as `-ma:hs` levels 0/1/2. On
their 104 MB corpus (0.7.2, same machine class):

| Level | Settings | Time |
|---|---|---:|
| 0 | `w11 l4` | 2.0 s |
| 1 | `w13 l5` | 2.5 s |
| 2 | `w14 l6` | 3.7 s |

That is down from 3.7 / 5.6 / 11.0 s with 0.7.0, with identical output bytes. Verified on Windows 7
x86 and x64 and readable by zpaq 7.15 and zpaqfranz.

## What not to quote

ARM and AArch64 are cross-compiled and run under QEMU in CI; that proves correctness, not speed. Do
not quote qemu numbers as performance. For real ARM figures, build natively and measure there.
