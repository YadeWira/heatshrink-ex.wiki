# FAQ

### My decompressed file is corrupted or has a different size

You decoded with different settings than you encoded. In a raw stream `-w` and `-l` are **not**
stored. Decode with the same values (use `-v` when encoding to print them), or encode with `-f` so
that the eight-byte frame header carries them and `-d` alone is enough. This is the single most
common report upstream (issues #56, #89, #93).

### Can I avoid repeating -w and -l when decoding?

Yes, with a framed stream: `heatshrink -e -f ...` writes an eight-byte header with the settings, and
`heatshrink -d file.hs` reads them back. The payload is still the raw stream, so embedded decoders
keep working on raw files. See [Using heatshrink](Using-heatshrink#framed-streams).

### `-w 15` produces a bigger file

Fixed in 0.5.0. Before, positions in the search index were signed 16-bit and overflowed at the
maximum window, so the encoder emitted literals only (exactly 9/8 of the input) and could loop
forever on inputs of 32 KiB or more (upstream issues #55, #86).

### Compressing an empty file fails

Fixed in 0.5.0 (upstream issue #57): the encoder underflowed a loop bound and read past the input
buffer.

### My decoder loops forever when the output buffer is exactly the right size

Fixed in 0.5.0 (upstream issue #74): `heatshrink_decoder_poll()` returned `HSDR_POLL_MORE` while
waiting for input if the output buffer happened to be full. A zero-sized output buffer is now a
misuse error (0.7.2), not a loop.

### How do I detect a corrupted or truncated file?

Encode with `-c` (which implies `-f`): the frame carries the uncompressed size and a CRC32, and
decoding verifies them, failing with status 1 and deleting the partial output if anything is off.
Plain `-f` frames and raw streams carry no checksum by design, so add one in your container if you
need it there. See [Compatibility and format](Compatibility-and-format#damaged-input).

### Why does incompressible data grow by 12.5%?

Every byte is emitted as a literal: one tag bit plus eight data bits, with no byte alignment. That
is the format (upstream issues #17, #99). If that matters, batch such data in your container or use
a different codec for it.

### Can two threads share one encoder or decoder?

No. One object per stream, one thread per object. The library keeps no global state, so separate
objects are safe in separate threads.

### Why not just use zlib or zstd?

heatshrink targets very small decoders and bounded memory, not maximum ratio. That is why it is used
in bootloaders, firmware updaters and small embedded targets. If you can afford zlib, use zlib.

### Does the faster encoder change the compressed stream?

No. The two-byte search chains only skip candidates that cannot produce a usable back-reference, so
the output is byte-identical to the previous encoder and to upstream 0.4.1 for the same input and
settings. Only the encoder's speed changed (1.7x to 4.7x depending on the window size).

### Is the output compatible with upstream heatshrink?

Yes for `-w 4` .. `-w 14`: byte-identical to 0.4.1. At `-w 15` the output differs because 0.4.1 is
broken there; heatshrink-ex streams still decode with the 0.4.1 decoder.

### Will the tool overwrite my input file if I give the same name?

No. It refuses when the output resolves to the input, whether through the same path, a symlink or a
hard link, and leaves the input intact. It does not yet write atomically, though: an interrupted run
can leave a truncated output under the final name.

### Windows: my non-ASCII filenames are mangled

The CLI uses `main(int, char **)` and the ANSI code page. Pipe the data instead
(`type file | heatshrink -e > out`) or use the library with your own file handling.

### Where do I report a bug?

Open an issue at <https://github.com/YadeWira/heatshrink-ex/issues> with the version (`heatshrink
-V`), the OS and architecture, the exact command line (`-w`, `-l`, `-f`/`-c`/`-r`), the kind of
stream, and the smallest input that reproduces it (or its size and a hash). See
[Safety and robustness](Safety-and-robustness#reporting-a-bug).
