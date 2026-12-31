# Changelog

All notable changes to `hls_m3u8` (`Blood-Libs/hls-m3u8`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy & Zero-Copy Spans (`error.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `HlsError` covering missing `#EXTM3U`, malformed/unterminated
    attributes, quoting/value violations, numeric overflow, invalid resolutions/byte ranges/hex sequences,
    ISO-8601 calendar validation, missing variant URIs, RFC 8216 media/session-data constraints, UTF-8
    decoding, and writer input validation.
  - Zero-copy `Span` and byte-slice utilities (`slice`, `eq_str`, `starts_with_str`, `validate_utf8_span`).
- **Zero-Alloc Lexer & Typed Parsers (`lexer.blood`):**
  - `@derive(Copy)` `M3u8LineIter` (`\r\n`/`\n`/EOF, UTF-8 BOM skipping, SIMD `find_byte` line splitting).
  - `@derive(Copy)` `AttrListIter` for RFC 8216 Section 4.2 attribute lists (quoted strings with commas,
    hexadecimal sequences, integers, floats, resolutions, enums).
  - Exact zero-alloc numeric (`parse_u64_span`, Clinger fast-path `parse_f64_span` / `parse_f32_span`),
    `Resolution`, `ByteRange`, 128-bit `parse_hex_iv_16`, and RFC 3339 / ISO-8601 `IsoDateTime`
    (with Gregorian leap-year validation and exact UTC `to_unix_seconds` / `to_unix_millis`).
  - `PlaylistKind`, `detect_playlist_kind`, and `is_master_playlist` (with `#EXT-X-MEDIA:` vs
    `#EXT-X-MEDIA-SEQUENCE:` disambiguation and LL-HLS / Content Steering detection).
- **Zero-Alloc Streaming Parsers (`stream.blood`):**
  - `MasterStreamIter` covering `#EXT-X-VERSION`, `#EXT-X-INDEPENDENT-SEGMENTS`, `#EXT-X-START`,
    `#EXT-X-STREAM-INF` (including `PATHWAY-ID`), `#EXT-X-I-FRAME-STREAM-INF`, `#EXT-X-MEDIA`,
    `#EXT-X-SESSION-DATA`, `#EXT-X-SESSION-KEY`, and `#EXT-X-CONTENT-STEERING`.
  - `SegmentIter` covering `#EXT-X-TARGETDURATION`, `#EXT-X-MEDIA-SEQUENCE`, `#EXT-X-DISCONTINUITY-SEQUENCE`,
    `#EXT-X-PLAYLIST-TYPE`, `#EXT-X-I-FRAMES-ONLY`, `#EXT-X-ENDLIST`, `#EXTINF` (`f64` + `f32` + title),
    `#EXT-X-BYTERANGE`, `#EXT-X-DISCONTINUITY`, `#EXT-X-KEY`, `#EXT-X-MAP`, `#EXT-X-PROGRAM-DATE-TIME`,
    `#EXT-X-DATERANGE`, `#EXT-X-GAP`, `#EXT-X-BITRATE`, RFC 8216 stateful `active_key()`/`active_map()`
    inheritance, and full LL-HLS (`#EXT-X-SERVER-CONTROL`, `#EXT-X-PART-INF`, `#EXT-X-PART`,
    `#EXT-X-PRELOAD-HINT`, `#EXT-X-RENDITION-REPORT`, `#EXT-X-SKIP`).
- **Owned AST & Canonical Writer (`playlist.blood`, `writer.blood`):**
  - `parse_playlist`, `parse_master_playlist`, `parse_media_playlist`, and `M3u8Writer` / `write_playlist`
    emitting RFC 8216 + LL-HLS playlists 100% readable by `m3u8-rs 6.0.1`.
- **Verification Suite (`lexer_tests.blood`, `playlist_tests.blood`, `property_tests.blood`):**
  - 21 tests including `@budget(max_heap_allocs: 0)` proofs across `AttrListIter`, `M3u8LineIter`,
    `MasterStreamIter`, and `SegmentIter`, `std.Tape` round-trip property suites, and zero-trap fuzzing.
