# hl-zip (`hlz`)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> **Archived:** This is the older standalone `hl-zip` repository (`v0.1.0`) and is no longer maintained. Active development moved to [`hl_zip` in `hlangdev/hllibs`](https://github.com/hlangdev/hllibs/tree/main/hl_zip).

A lossless parallel compression library and CLI written in **H**.

`hlz` combines reversible block pre-filters, multi-level LZ77 with repeat offsets, and a 4-way interleaved tANS entropy coder in a CRC-32-verified container (`HLZ1`).

## Features

- **Parallel independent blocks:** Splits inputs across worker threads (`1 MiB` default blocks at `-1`..`-6`, `2 MiB` at `-7`..`-9`).
- **Reversible pre-filters:** Automatic or manual selection across x86 `E8`/`E9` 25-bit bijective BCJ (`bcj`), byte-wise delta (`delta1`), and 4-byte stride delta (`delta4`).
- **Multi-level LZ77 (`-1` to `-9`):** Greedy direct-hash (`-1`..`-2`), lazy hash-chain (`-3`..`-5`), and backward DP optimal parser (`-6`..`-9` / `--ultra`) with bit-packed offset slots.
- **4-way interleaved tANS:** 11-bit (`L = 2048`) entropy coding across literals, sequence tags, and offset slots, with automatic `store` fallback on incompressible blocks.
- **Integrity checks:** Per-block CRC-32 verification and strict header and payload bounds checking.

## Installation

Requires the [H toolchain](https://github.com/hlangdev/h-lang) (`hlc` and `hlpkg`).

Add `hl-zip` as a library dependency (module name `hl_zip` in H imports):

```sh
hlpkg pin hlangdev/hl-zip --name hl_zip
hlpkg sync --locked
```

Or declare it in `h.toml`:

```toml
[dependencies]
hl_zip = { github = "hlangdev/hl-zip" }
```

Install the standalone `hlz` CLI binary into `~/.local/bin`:

```sh
hlpkg install hlangdev/hl-zip --name hlz
```

Manual page: `man 3 hl-zip` (`man/man3/hl-zip.3`).

### Modules

- `hl_zip` (`src/lib.hln`): `default_config`, `compress_bytes`, `decompress_bytes`, `parse_header`
- `hl_zip/codec`: `HLZ1` frame and block worker-pool codec
- `hl_zip/lz`: `@[nogc]` split-stream LZ77 and optimal parser
- `hl_zip/tans`: `@[nogc]` 4-way interleaved 11-bit tANS coder
- `hl_zip/filter`: `@[nogc]` reversible `bcj_x86`, `delta1`, and `delta4` transforms

## Building & Testing

```sh
make build
make test
make install   # installs hlz into ~/.local/bin/hlz
```

## CLI Usage

```sh
hlz -5 input.bin              # compress to input.bin.hlz
hlz -9 -T16 archive.tar       # maximum compression using 16 threads
hlz -d input.bin.hlz          # decompress to input.bin
hlz -t input.bin.hlz          # verify CRC-32 integrity
hlz -l input.bin.hlz          # inspect frame and block metadata
hlz --bench large_file.bin    # time compress + decompress in memory
```

## Benchmarks & Documentation

- [bench/README.md](bench/README.md): Benchmark methodology and local comparison script (`bench/compare.sh`).
- [hlangdev/hl-zbench](https://github.com/hlangdev/hl-zbench): Standalone H benchmark library, corpus generators, scaling sweeps, and side-by-side results against `zstd`, `lz4`, `gzip`, `bzip2`, and `xz`.
- [CHANGELOG.md](CHANGELOG.md): Release history.

## License

MIT License. See [LICENSE](LICENSE).
