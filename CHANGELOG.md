# Changelog

## [Unreleased]

- Added `man/man3/hl-zip.3` and installed it during `make install` (`6957456`).
- Updated documentation and manual page links to `hlangdev/hl-zip` and `hlangdev/hl-zbench` (`1db4da4`).

## 0.1.0

- Initial MIT-licensed release of `hl-zip` (`hlz` CLI and H library).
- Implemented `HLZ1` container format with per-block CRC-32 checksums and worker-pool multi-threading (`std/thread`).
- Added `@[nogc]` reversible pre-filters (`none`, bijective 25-bit `bcj_x86`, `delta1`, `delta4`).
- Implemented stack-allocated 4-way interleaved 11-bit tANS entropy coder with RLE single-symbol mode and 4-byte bitbuffer refills.
- Implemented split-stream `lz_tans` compressor with greedy (`-1`..`-2`), lazy (`-3`..`-5`), backward DP (`-6`..`-9`), bit-packed offset slots, and inline 8-byte copy fast paths.
- Added unit and integrity tests (`tests/hlz_test.hln`), shell comparison helper (`bench/compare.sh`), and benchmark methodology notes (`bench/README.md`).
