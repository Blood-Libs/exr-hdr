# `exr_hdr` — Pure Blood OpenEXR 2.0 HDR Cinema/VFX Image Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/exr-hdr/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/exr-hdr/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/exr-hdr@v0.1.0 --name exr_hdr`
> **Docs & Benchmarks:** [blood-libs.github.io/exr-hdr/](https://blood-libs.github.io/exr-hdr/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Compression & Integrity

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.669 ms | 0.558 ms | Rust 1.20× faster |
| WASM32 `Oz` gz | 13.5 KiB | 112.2 KiB | -88% |
| Native ELF / RSS | 177.7 KiB / 1836 KiB | 800.6 KiB / 3252 KiB | -78% ELF |
| LLVM Tests | 24/24 passed (0.91s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, high-performance **OpenEXR 2.0** High Dynamic Range (HDR) cinema & VFX image codec
written in pure **Blood `v0.0.26`**, inspired by `johannesvollmer/exrs` (`exr 1.74.3`, BSD-3-Clause).

## Scope & Supported Features

- **Binary Container & Multi-Part Headers (`header.blood`):**
  - Validates OpenEXR magic `0x01312F76` (`76 2F 31 01`), version `1`/`2`, and feature flags
    (`TILED = 0x200`, `LONG_NAMES = 0x400`, `NON_IMAGE = 0x800`, `MULTI_PART = 0x1000`), rejecting
    reserved flag bits and mutually exclusive flag combinations.
  - Zero-allocation `@derive(Copy)` views (`ExrFileView`, `PartHeaderView`, `PartHeaderIter`,
    `AttrIter`, `AttrView`, `ChannelIter`, `ChannelDescView`, `StringVecIter`, `PreviewView`,
    `BytesAttrView`, `ScanlineChunkView`) — proven **0 heap allocations** by
    `@budget(max_heap_allocs: 0)`.
  - Full typed decoding & encoding for all **25** OpenEXR attribute types: `chlist`, `box2i`,
    `box2f`, `compression`, `lineOrder`, `v2i`, `v2f`, `v3i`, `v3f`, `m33f`, `m44f`, `float`,
    `double`, `int`, `string`, `stringvector`, `chromaticities`, `rational`, `keycode`, `timecode`
    (with SMPTE TV60 BCD helpers), `envmap`, `tiledesc` (with `OneLevel`/`MipMap`/`RipMap` chunk
    count math), `preview`, `bytes`, and `custom`.
  - Exact `u64` LE chunk offset table lookup and scanline chunk framing (both single-part and
    multi-part `part_number`-prefixed chunks, including OpenEXR raw-block fallback).
- **IEEE 754 Binary16 Half-Precision Floats (`half.blood`):**
  - `Half`, `f16_to_f32_bits` / `f16_to_f32`, and exact IEEE 754-2008 round-to-nearest-ties-to-even
    `f32_bits_to_f16` / `f32_to_f16` — exhaustively verified across all **65,536** `u16` patterns
    (`±0.0`, all 2,046 subnormals, all 61,440 normals, `±Inf`, and NaNs).
- **Native Scanline Compression Codecs (`codec.blood` + `deflate.blood`):**
  - **`NONE` (`0`):** zero-copy direct slice read in `decode_scanline_block_in_place` and zero-alloc
    slice copy in `decode_scanline_chunk_zero_alloc`.
  - **`RLE` (`1`):** canonical OpenEXR run-length codec (`ImfRle`) + fused delta predictor &
    byte interleaver (`reconstruct_and_interleave` / `separate_and_diff`) — zero-alloc decode path
    proven by `@budget(max_heap_allocs: 0)`.
  - **`ZIPS` (`2`, 1 scanline/block) & `ZIP` (`3`, 16 scanlines/block):** 100% pure-Blood RFC 1950
    `zlib` + RFC 1951 `DEFLATE`/`INFLATE` (2-level O(1) 10-bit litlen / 9-bit dist Huffman tables,
    8x-unrolled NMAX-5552 Adler-32, anti-zip-bomb limit enforcement) + fused OpenEXR
    predictor/interleaver — byte-for-byte compatible with `exr 1.74.3` and ASWF OpenEXR C++.
  - **Explicit Scope Note on Lossy/Wavelet Codecs:** `PIZ` (`4`), `PXR24` (`5`), `B44` (`6`),
    `B44A` (`7`), `DWAA` (`8`), `DWAB` (`9`), `HTJ2K256` (`10`), and `HTJ2K32` (`11`) are recognized
    and validated in headers and offset tables (with exact `scan_lines_per_block()` chunk counts),
    and cleanly return `ExrError.UnsupportedCompression` when flat scanline pixel decoding is
    requested. Tiled and deep image headers are similarly parsed/validated and return
    `ExrError.UnsupportedFeature` on flat scanline decode.
- **Canonical OpenEXR 2.0 Writer (`writer.blood`):**
  - `ExrWriter` + `ExrPartBuilder` supporting single-part and multi-part files, automatic
    `FLAG_MULTI_PART` and `FLAG_LONG_NAMES`, lexicographically sorted `Half`/`Float`/`UInt`
    channels, `IncreasingY`/`DecreasingY`, `NONE`/`RLE`/`ZIPS`/`ZIP` with canonical raw-fallback,
    and exact backpatched `u64` LE chunk offset tables.
- **Pure & Freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies,
  0 host imports on freestanding `wasm32-unknown-unknown`.

## Installation

Add `exr_hdr` to your `package.blood`:

```blood
Package {
    name: "my_vfx_pipeline"
    src: "."
    deps: [
        Dep { name: "exr_hdr", git: "https://github.com/Blood-Libs/exr-hdr", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc Header Inspection & Reusable Scanline Decoding

```blood
let file: exr_hdr.ExrFileView = exr_hdr.ExrFileView.parse(exr_bytes)?
let part: exr_hdr.PartHeaderView = file.part(0u64)?

// Iterate sorted channels with 0 heap allocations
let cit: exr_hdr.ChannelIter = part.channels()
loop {
    let .Some(ch) = cit.next()? else { break }
    let _ = (ch.name.len(), ch.sample_type)
}

// Reusable decoder: 0 per-block allocations across NONE, RLE, ZIPS, ZIP
let dec: exr_hdr.ExrDecoder = exr_hdr.ExrDecoder.new()
let rgba_f32: Vec<f32> = Vec.new<f32>()
let dims: (u64, u64) = dec.decode_part_rgba_into(part, mut rgba_f32)?
let _ = (dims.0, dims.1, rgba_f32.len())
```

### Writing a Canonical OpenEXR 2.0 File

```blood
let pb: exr_hdr.ExrPartBuilder = exr_hdr.ExrPartBuilder.new(64u32, 48u32, .Zip)?
pb.add_attr_string("comments", "Rendered in ACEScg")?
pb.add_channel_f16("R", false, r_half_bits)?
pb.add_channel_f16("G", false, g_half_bits)?
pb.add_channel_f16("B", false, b_half_bits)?
pb.add_channel_f16("A", true, a_half_bits)?

let wr: exr_hdr.ExrWriter = exr_hdr.ExrWriter.new()
wr.add_part(move pb)
let exr_bytes: Vec<u8> = wr.finish()?
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | `@derive(Copy, Eq, Show)` `ExrError` taxonomy, checked `u64` math, slice helpers, float loaders |
| `half.blood` | IEEE 754 binary16 `Half`, `f16_to_f32` / `f16_to_f32_bits`, round-to-nearest-even `f32_to_f16` / `f32_bits_to_f16` |
| `header.blood` | Zero-alloc `ExrFileView`, `PartHeaderView`, `PartHeaderIter`, `AttrIter`/`AttrView` (all 25 types), `ChannelIter`, offset tables, `ScanlineChunkView` |
| `deflate.blood` | 8x-unrolled NMAX Adler-32, reusable `ZlibInflater` (10-bit 2-level Huffman + zip-bomb cap), `ZlibDeflater` (4K hash LZ77 + fixed Huffman + stored fallback) |
| `codec.blood` | Fused `reconstruct_and_interleave`, `separate_and_diff`, zero-alloc `rle_decompress_into` & `decode_scanline_chunk_zero_alloc`, `rle_compress_into`, reusable `ExrDecoder` |
| `writer.blood` | Canonical single-part & multi-part `ExrWriter` + `ExrPartBuilder` with all 25 attribute helpers |
| `half_tests.blood` | 4 tests including exhaustive 65,536-value `f16` round-trip, monotonicity, ties-to-even, overflow/underflow |
| `header_tests.blood` | 8 tests covering all 25 attribute types, multi-part, `FLAG_LONG_NAMES`, tiled chunk math, error rejection |
| `codec_tests.blood` | 8 tests covering predictor/interleaver, RLE, Adler-32, real `BTYPE=2` dynamic Huffman zlib, `NONE`/`RLE`/`ZIPS`/`ZIP`, mixed channels, raw fallback, multi-part, unsupported PIZ |
| `property_tests.blood` | 4 tests: `@budget(max_heap_allocs: 0)` proofs, `std.Tape` writer/decoder round-trip, and zero-trap fuzzing |

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `exr` 1.74.3 using identical fixtures, identical FNV-1a 64-bit output checksums (`2069161931090892395`), ABBA interleaving, and `5×` liveness gates. Full harness and all 164 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 162-exr-hdr Benchmark Workload (OpenEXR 2.0 HDR Cinema/VFX — `NONE` + `RLE` + `ZIPS` + `ZIP`)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.669 ms/call | 0.558 ms/call | Rust 1.20× faster |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1836 KiB | 3252 KiB | -44% |
| **Native ELF binary** (stripped release) | 177.7 KiB | 800.6 KiB | -78% |
| **Release build time** (cold) | 2.1s | 10.5s | 5.0× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.768 ms/call | 0.648 ms/call | Rust 1.18× faster |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 41.8 KiB / **17.6 KiB** | 391.4 KiB / 121.5 KiB | -86% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 27.1 KiB / **13.5 KiB** | 279.7 KiB / 112.2 KiB | -88% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=24 executed=24 passed=24 failed=0 skipped=0 refused=0` (0.91s) | — | 0 failed, 0 refused |

> **Honest note:** Rust leads **1.20×** natively (`0.669 ms` vs `0.558 ms`) and Rust leads **1.18×** in WASM32 (-88% `Oz` gz), with `0 unsafe`, `caps: []`, -78% native ELF, and -44% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

BSD 3-Clause License — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
