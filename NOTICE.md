# NOTICE

`exr_hdr` (`Blood-Libs/exr-hdr`) is an independent, clean-room pure Blood implementation of the
**OpenEXR 2.0** High Dynamic Range (HDR) cinema/VFX image format, featuring zero-allocation
binary header/attribute/offset-table views, exact IEEE 754 binary16 (`f16` <-> `f32`) conversion,
native pure-Blood `NONE`/`RLE`/`ZIPS`/`ZIP` scanline codecs (with RFC 1950 zlib + RFC 1951
DEFLATE/INFLATE + Adler-32 + OpenEXR predictor/interleaver), and a canonical single-/multi-part
writer.

## Upstream Reference Studied

- **Project:** `johannesvollmer/exrs` (crate `exr` `1.74.3`, 108.2M+ downloads on crates.io)
  - **Repository:** <https://github.com/johannesvollmer/exrs>
  - **Commit SHA studied:** `a3f5e811c28cb3c26d3e93e5a7cc5b38c57bbbcc`
  - **Original Author:** Johannes Vollmer & contributors to the `exrs` project
  - **Original License:** `BSD-3-Clause`

## Specifications Implemented

- **OpenEXR 2.0 Technical Introduction & File Layout (Academy Software Foundation, BSD-3-Clause):**
  - 4-byte magic identifier `0x01312F76` (`76 2F 31 01`), version `2`, feature bitflags
    (`TILED = 0x200`, `LONG_NAMES = 0x400`, `NON_IMAGE = 0x800`, `MULTI_PART = 0x1000`).
  - Single-part and multi-part header sequences, lexicographically ordered `chlist` (`UINT`,
    `HALF`, `FLOAT`), and all 25 standard attribute types (`chlist`, `box2i`, `box2f`,
    `compression`, `lineOrder`, `v2i`, `v2f`, `v3i`, `v3f`, `m33f`, `m44f`, `float`, `double`,
    `int`, `string`, `stringvector`, `chromaticities`, `rational`, `keycode`, `timecode`,
    `envmap`, `tiledesc`, `preview`, `bytes`, plus `custom`).
  - `u64` little-endian chunk offset tables and scanline chunk framing (including raw fallback
    when `packed_size == expected_uncompressed_bytes`).
  - OpenEXR byte separation/interleaving + delta prediction (`samples_to_differences` /
    `differences_to_samples`), OpenEXR RLE (`ImfRle`), and ZIPS/ZIP zlib scanline blocks.
- **IEEE 754-2008 Binary16 (`f16` <-> `f32`)** round-to-nearest-ties-to-even arithmetic.
- **RFC 1950 (ZLIB Compressed Data Format) & RFC 1951 (DEFLATE Compressed Data Format)**
  with Adler-32 checksum verification.

This repository contains no code copied verbatim from any upstream Rust or C++ library; all Blood
source files are original implementations written in Blood `v0.0.26` and licensed under the
BSD 3-Clause License (see `LICENSE`).
