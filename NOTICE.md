# NOTICE

`hls_m3u8` (`Blood-Libs/hls-m3u8`) is an independent, clean-room pure Blood implementation of
Apple HTTP Live Streaming (HLS) RFC 8216 and Low-Latency HLS (LL-HLS) `#EXTM3U` Master and Media
Playlist codecs, featuring zero-allocation streaming iterators, full owned ASTs, and a canonical
round-trip playlist writer.

## Upstream Reference Studied

- **Project:** `rutgersc/m3u8-rs` (crate `m3u8-rs` `6.0.1`)
  - **Repository:** <https://github.com/rutgersc/m3u8-rs>
  - **Commit SHA studied:** `8df664c7574a4a1b283e6d8543622c5e9842604c` (tag `6.0.1`, crates.io tarball SHA-256 `c94fe25bd0d08c68fd0fac4f9537f747246579cd270658fa9fee3d10af382716`)
  - **Original Authors:** Rutger (`rutgersc`) and contributors
  - **Original License:** `MIT`

## Specifications Implemented

- **IETF RFC 8216 — HTTP Live Streaming (HLS):**
  - Basic tags (`#EXTM3U`, `#EXT-X-VERSION`), Media/Master playlist auto-detection, UTF-8 BOM and CRLF/LF line handling.
  - Section 4.2 attribute lists (`AttrListIter`: quoted strings with embedded commas, hexadecimal sequences `0x...`, decimal integers, signed/unsigned floating-point decimals, `WxH` decimal resolutions, enumerated strings).
  - Master / Multivariant Playlist tags (`#EXT-X-STREAM-INF`, `#EXT-X-I-FRAME-STREAM-INF`, `#EXT-X-MEDIA` including `AUDIO`/`VIDEO`/`SUBTITLES`/`CLOSED-CAPTIONS` and `INSTREAM-ID` `CC`/`SERVICE` rules, `#EXT-X-SESSION-DATA`, `#EXT-X-SESSION-KEY`, `#EXT-X-INDEPENDENT-SEGMENTS`, `#EXT-X-START`).
  - Media Playlist & Segment tags (`#EXT-X-TARGETDURATION`, `#EXT-X-MEDIA-SEQUENCE`, `#EXT-X-DISCONTINUITY-SEQUENCE`, `#EXT-X-ENDLIST`, `#EXT-X-PLAYLIST-TYPE` `VOD`/`EVENT`, `#EXT-X-I-FRAMES-ONLY`, `#EXTINF`, `#EXT-X-BYTERANGE`, `#EXT-X-DISCONTINUITY`, `#EXT-X-KEY` `NONE`/`AES-128`/`SAMPLE-AES`/`SAMPLE-AES-CTR`, `#EXT-X-MAP`, `#EXT-X-PROGRAM-DATE-TIME` RFC 3339 / ISO-8601, `#EXT-X-DATERANGE` with `SCTE35-*` and `X-*` client attributes).
- **RFC 8216bis / Apple Low-Latency HLS (LL-HLS) & Content Steering:**
  - `#EXT-X-SERVER-CONTROL`, `#EXT-X-PART-INF`, `#EXT-X-PART`, `#EXT-X-PRELOAD-HINT`, `#EXT-X-RENDITION-REPORT`, `#EXT-X-SKIP`, `#EXT-X-GAP`, `#EXT-X-BITRATE`, and `#EXT-X-CONTENT-STEERING` (`SERVER-URI` + `PATHWAY-ID`).

This repository contains no code copied verbatim from any upstream Rust crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the MIT License
(see `LICENSE`).
