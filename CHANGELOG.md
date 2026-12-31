# Changelog

All notable changes to `exr_hdr` (`Blood-Libs/exr-hdr`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy & Checked Binary Utilities (`error.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `ExrError` covering magic/version/flag validation,
    attribute & channel-list integrity, chunk offset/header bounds, RLE/zlib/DEFLATE/Adler-32
    corruption, anti-zip-bomb memory limits, unsupported feature/codec reporting, and writer checks.
  - Checked `u64` arithmetic, OpenEXR positive modulo (`mod_p_i32`), zero-alloc byte comparison,
    and little-endian IEEE 754 float loaders.
- **IEEE 754 Binary16 Half-Precision Float (`half.blood`):**
  - `Half`, `f16_to_f32_bits` / `f16_to_f32`, and exact round-to-nearest-even
    `f32_bits_to_f16` / `f32_to_f16` covering `±0.0`, all 2,046 subnormals, all 61,440 normals,
    `±Inf`, and quiet/signaling NaN preservation.
- **Zero-Alloc Header, Attributes, Channels & Offset Tables (`header.blood`):**
  - `@derive(Copy)` zero-allocation `ExrFileView`, `PartHeaderView`, `PartHeaderIter`, `AttrIter`,
    `AttrView`, `ChannelIter`, `ChannelDescView`, `StringVecIter`, `PreviewView`, `BytesAttrView`,
    and `ScanlineChunkView`.
  - Full support for all 25 OpenEXR attribute types (`chlist`, `box2i`, `box2f`, `compression`,
    `lineOrder`, `v2i`, `v2f`, `v3i`, `v3f`, `m33f`, `m44f`, `float`, `double`, `int`, `string`,
    `stringvector`, `chromaticities`, `rational`, `keycode`, `timecode` with SMPTE TV60 BCD helpers,
    `envmap`, `tiledesc` with `OneLevel`/`MipMap`/`RipMap` chunk math, `preview`, `bytes`, `custom`).
- **Pure-Blood RFC 1950/1951 Zlib & Adler-32 (`deflate.blood`):**
  - 8x-unrolled NMAX-5552 `adler32`, reusable `ZlibInflater` with 2-level O(1) Huffman lookup
    tables (10-bit litlen / 9-bit distance / 7-bit code-length) and anti-zip-bomb limits, plus
    `ZlibDeflater` (4K hash-chain LZ77 + fixed Huffman + multi-block stored fallback).
- **OpenEXR Pixel Pipeline & Reusable Decoder (`codec.blood`):**
  - Fused delta-reconstruction + byte-interleaving (`reconstruct_and_interleave`) and fast encode
    transform (`separate_and_diff`).
  - Zero-allocation `rle_decompress_into` / `decode_scanline_chunk_zero_alloc` (`NONE` + `RLE`),
    canonical `rle_compress_into`, and reusable `ExrDecoder` supporting `NONE`, `RLE`, `ZIPS`,
    and `ZIP` (`decode_scanline_block_in_place`, `decode_scanline_block_into`, `decode_part_rgba_into`).
- **Canonical Single-Part & Multi-Part Writer (`writer.blood`):**
  - `ExrWriter` and `ExrPartBuilder` supporting `NONE`, `RLE`, `ZIPS`, and `ZIP`, `Half`/`Float`/`UInt`
    channels (auto-sorted lexicographically), automatic `FLAG_MULTI_PART` and `FLAG_LONG_NAMES`,
    `IncreasingY`/`DecreasingY`, raw incompressible fallback, all 25 attribute writers, and exact
    backpatched `u64` LE chunk offset tables.
- **Verification Suite (`half_tests.blood`, `header_tests.blood`, `codec_tests.blood`, `property_tests.blood`):**
  - 24 tests in BIR VM including exhaustive 65,536-value `f16` round-trip, all 25 attribute types,
    real `BTYPE=2` dynamic Huffman vector, all 4 codecs across `Half`/`Float`/`UInt` and multi-part,
    `@budget(max_heap_allocs: 0)` proofs, `std.Tape` property round-trips, and zero-trap fuzzing
    (plus verified bit-identical decode against 8 real upstream ASWF/exrs `f16` & `f32` `.exr` files).
