# Changelog

All notable changes to `http_cache_policy` (`Blood-Libs/http-cache-policy`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Divisionless HTTP-Date Codec (`http_date.blood`):**
  - Zero-allocation RFC 9110 §5.6.7 & RFC 2822 parsers (`parse_http_date`,
    `parse_http_date_at`, `parse_imf_fixdate`, `parse_rfc850_date`,
    `parse_asctime_date`, `parse_rfc2822_date`) with SWAR 3-byte weekday/month
    lookups, RFC 9110 sliding 50-year cutoff for two-digit RFC 850 years, and
    strict proleptic Gregorian + weekday verification.
  - Zero-division Gregorian calendar conversions (`days_from_civil`,
    `civil_from_unix_secs`, `unix_secs_from_civil`, `is_leap_year`,
    `weekday_from_days`) and zero-alloc formatters (`format_imf_fixdate_into`,
    `format_rfc2822_utc_into`, `format_imf_fixdate`, `format_rfc2822_utc`).
- **Zero-Allocation `Cache-Control` Engine (`cache_control.blood`):**
  - Streaming `CacheControlIter`, multi-header `CacheControlParser`, bitflag
    `CacheControl`, and 4-state `DeltaDirective` (`Absent`, `NoValue`,
    `Invalid`, `Seconds(u64)`) covering all RFC 9111 request/response directives
    (`max-age`, `s-maxage`, `no-cache`, `no-store`, `must-revalidate`,
    `proxy-revalidate`, `public`, `private`, `no-transform`, `immutable`,
    `stale-while-revalidate`, `stale-if-error`, `max-stale`, `min-fresh`,
    `only-if-cached`, `must-understand`, legacy `pre-check`/`post-check`),
    RFC 9110 §5.6.4 quoted-string escapes, duplicate-conflict `must-revalidate`
    escalation, builder helpers, `format_cache_control_into`,
    `unescape_quoted_into`, and owned `parse_cache_control_owned`.
- **`ETag`, `Vary` & Header Primitives (`etag_vary.blood`, `headers.blood`):**
  - RFC 9110 §8.8.3 `parse_etag`, `etag_strong_match`, `etag_weak_match`,
    `etag_matches_revalidation`, `is_weak_etag`, RFC 9111 status cacheability
    tables, hop-by-hop / `Connection` / `304`-excluded predicates, `Pragma`,
    `Vary`, `Warning` helpers, owned `Method`/`Header`/`Headers`/`Request`/
    `Response`, and zero-alloc `ByteSpan`/`HeaderSpan`/`RequestView`/
    `ResponseView`.
- **RFC 9111 Cache Policy Engine (`policy.blood`):**
  - Full semantic parity with Rust `http-cache-semantics 3.0.0` via both owned
    `CachePolicy` (`new_options`, `new`, `is_storable`, `age`, `max_age`,
    `time_to_live`, `is_stale`, `vary_matches`, `before_request`,
    `response_headers`, `revalidation_headers`, `revalidated_policy`,
    `after_response`) and zero-allocation `PolicyView` (`new_options`,
    `before_request_decision`, `response_headers_into`,
    `revalidation_headers_into`, `after_response_into`).
- **Verification Suite (60 VM Tests):**
  - 52 unit/integration tests covering the full RFC 9111 & `http-cache-semantics
    3.0.0` matrix, 4 `@budget(max_heap_allocs: 0)` zero-allocation proofs, 3
    `std.Tape` property & owned-vs-zero-alloc differential tests, and
    adversarial/fuzz zero-trap tests.
