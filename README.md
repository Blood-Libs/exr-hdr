# `exr_hdr` — Pure Blood OpenEXR 2.0 HDR Cinema/VFX Image Codec

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/exr-hdr@v0.1.0 --name exr_hdr` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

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

## License

BSD 3-Clause License — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
