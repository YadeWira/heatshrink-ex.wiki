# Safety and robustness

## Testing and sanitizers

The CI matrix builds and runs the three test suites on twelve jobs, including:

* Release, `-O0` Debug and AddressSanitizer + UndefinedBehaviorSanitizer builds;
* Linux x86_64 (GCC and Clang), i686, shared libraries, AArch64 under QEMU;
* Windows x86 and x64 with MSVC and MinGW-w64, and macOS arm64.

Before v0.7.2 the release also ran, under ASan+UBSan:

* 2,000 library fuzz cases: random, mutated, truncated and extended streams;
* 1,000 CLI cases with malformed frames and random arguments, plus a 19-case malformed header
  matrix, pipes and `-i 1`;
* 400 random differential comparisons against 0.7.0 and the one-byte search path (identical bytes).

The v0.5.0 decoder fuzz ran 1,800 cases (random, valid, mutated and truncated streams, with random
`sink` chunk sizes and `poll` buffer sizes, all `w`/`l` values): no memory errors, no UBSan reports,
no hangs, no round-trip mismatches. See [Testing](Testing) for how to run the suites.

## Damaged input

The decoder validates what it reads and never trusts a length that does not fit. With a `-c` stream
it also checks the declared uncompressed size and the CRC32; on any mismatch it exits 1 and removes
the partial output file. Raw and `-f` streams carry no checksum, so damaged input can decode to
damaged output — wrap the stream in a container with a checksum if that matters to you.

heatshrink-ex does not repair streams and does not authenticate them. A CRC32 detects accidental
corruption, not a forged stream.

## The output file

The CLI refuses to write when the output resolves to the input: the same path, a symlink or a hard
link. The check compares the file identity (`st_dev`/`st_ino`; `GetFileInformationByHandle` on
Windows) before the output is opened, so the input is never truncated. The refusal exits 1.

It does **not** write atomically yet: the output is opened and written directly, so an interrupted
run (Ctrl+C, power loss, a full disk) can leave a truncated file under the final name. Temporary
file + `fsync` + `rename`, `--clean-temps` and the rest of the planned write contract are planned for
the CLI release. Until then, write to a temporary name and rename yourself, or keep a copy of the
input.

## Windows

The tool opens files in binary mode (`_setmode`), so CR/LF translation and Ctrl-Z do not corrupt
data on a pipe. Paths are narrow (`char *`): non-ASCII names are subject to the ANSI code page. The
supported minimum is Windows 7 SP1; XP SP3 x86 runs the 32-bit build but is not a supported target.

## Reporting a bug

Open an issue at <https://github.com/YadeWira/heatshrink-ex/issues> and include:

* the version (`heatshrink -V`), the OS and architecture, and the compiler;
* the exact command line, including `-w`, `-l`, `-f`/`-c`/`-r`;
* whether the input is a raw, framed or checksummed stream;
* if possible, the smallest input that reproduces it, or its size and a hash.

The [FAQ](FAQ) covers the most common reports ("the output decodes to garbage", "it grew", "it
loops") before you file one.
