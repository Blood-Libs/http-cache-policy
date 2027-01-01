# `http_cache_policy` — Pure Blood Zero-Alloc RFC 9111 HTTP Cache Policy Engine

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/http-cache-policy/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/http-cache-policy/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/http-cache-policy@v0.1.0 --name http_cache_policy`
> **Docs & Benchmarks:** [blood-libs.github.io/http-cache-policy/](https://blood-libs.github.io/http-cache-policy/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.214 ms | 1.247 ms | **Blood 5.84× faster** |
| WASM32 `Oz` gz | 19.1 KiB | 55.4 KiB | -66% |
| Native ELF / RSS | 239.9 KiB / 2164 KiB | 452.8 KiB / 2456 KiB | -47% ELF |
| LLVM Tests | 60/60 passed (1.07s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, sans-I/O, zero-allocation **RFC 9111 / RFC 7234** HTTP caching
semantics engine in pure **Blood `v0.0.26`**, with full bit-for-bit parity
against Rust [`http-cache-semantics 3.0.0`](https://crates.io/crates/http-cache-semantics/3.0.0).

Evaluates HTTP `Cache-Control`, `Vary`, `ETag`, `Age`, `Expires`, `Pragma`,
`Warning`, `Date`, `Last-Modified`, hop-by-hop / `Connection` header removal,
shared CDN vs private browser cache rules, heuristic freshness lifetimes,
stale serving constraints, and `304 Not Modified` conditional revalidation.

## Capabilities & Scope

- **Divisionless HTTP-Date Codec (`http_date.blood`, `@budget(max_heap_allocs: 0)`):**
  - Full RFC 9110 §5.6.7 + RFC 2822 parser (`parse_http_date`,
    `parse_http_date_at`, `parse_imf_fixdate`, `parse_rfc850_date`,
    `parse_asctime_date`, `parse_rfc2822_date`) covering IMF-fixdate, RFC 850
    with sliding 50-year cutoff, ANSI C `asctime()`, and RFC 2822 numeric/US
    timezones with strict proleptic Gregorian and weekday validation.
  - Zero-division calendar math (`days_from_civil`, `civil_from_unix_secs`,
    `unix_secs_from_civil`, `is_leap_year`, `weekday_from_days`) and zero-alloc
    formatters (`format_imf_fixdate_into`, `format_rfc2822_utc_into`) plus
    owned `str` helpers (`format_imf_fixdate`, `format_rfc2822_utc`).
- **Zero-Allocation `Cache-Control` Engine (`cache_control.blood`, `@budget(max_heap_allocs: 0)`):**
  - Streaming `CacheControlIter`, multi-header `CacheControlParser`, and
    bitflag `CacheControl` with 4-state `DeltaDirective` (`Absent` / `NoValue`
    / `Invalid` / `Seconds(u64)`) supporting every request and response
    directive: `max-age`, `s-maxage`, `no-cache`, `no-store`, `must-revalidate`,
    `proxy-revalidate`, `public`, `private`, `no-transform`, `immutable`,
    `stale-while-revalidate`, `stale-if-error`, `max-stale`, `min-fresh`,
    `only-if-cached`, `must-understand`, legacy `pre-check` / `post-check`,
    RFC 9110 §5.6.4 quoted-string values with `\"` / `\\` escapes, conflicting
    duplicate detection (raising `must-revalidate`), and extension directives.
  - Builder helpers, zero-alloc `format_cache_control_into`,
    `unescape_quoted_into`, and owned `parse_cache_control_owned`.
- **`ETag`, `Vary` & Hop-by-Hop Primitives (`etag_vary.blood`, `@budget(max_heap_allocs: 0)`):**
  - RFC 9110 §8.8.3 `parse_etag`, `etag_strong_match`, `etag_weak_match`,
    `etag_matches_revalidation`, `is_weak_etag`, case-insensitive header/token
    matching, `Pragma: no-cache`, `Vary: *`, 1xx `Warning` filtering,
    hop-by-hop & `304`-excluded header tables, and RFC 9111 status tables.
- **Dual Ergonomic + Zero-Alloc Policy Engine (`policy.blood` + `headers.blood`):**
  - Owned `CachePolicy` (`new_options`, `new`, `is_storable`, `age`, `max_age`,
    `time_to_live`, `is_stale`, `vary_matches`, `before_request`,
    `response_headers`, `revalidation_headers`, `revalidated_policy`,
    `after_response`) with `CacheOptions` (`shared`, `cache_heuristic`,
    `immutable_min_time_to_live_secs`, `ignore_cargo_cult`).
  - Zero-allocation `PolicyView` (`new_options`, `is_storable`, `age`,
    `max_age`, `time_to_live`, `is_stale`, `vary_matches`,
    `before_request_decision`, `response_headers_into`,
    `revalidation_headers_into`, `after_response_into`) proven end-to-end under
    `@budget(max_heap_allocs: 0)` and differentially verified against
    `CachePolicy` via `std.Tape` property tests.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0 external
  dependencies** (`std` only) — compiles identically on native LLVM, BIR VM, and
  freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Zero ambient clock:** all timestamps (`response_time`, `now`, `reval_time`)
  are passed explicitly as deterministic Unix seconds (`u64` / `i64`), avoiding
  platform clock syscalls on freestanding WASM32.
- **O(1) freshness queries & proven zero-alloc hot paths:** single-pass header
  indexing into `PolicyCore` makes `is_storable`, `age`, `max_age`,
  `time_to_live`, and `is_stale` constant-time scalar operations with zero heap
  allocations.

## Installation

Add `http_cache_policy` to your `package.blood`:

```blood
Package {
    name: "my_proxy"
    src: "."
    deps: [
        Dep { name: "http_cache_policy", git: "https://github.com/Blood-Libs/http-cache-policy", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Owned `CachePolicy` Lifecycle

```blood
let t0: u64 = 1_700_000_000u64
let req: http_cache_policy.Request = http_cache_policy.Request.new(.Get, "/assets/app.js")
    .header("host", "cdn.example.com")
    .header("accept-encoding", "br")
let res: http_cache_policy.Response = http_cache_policy.Response.new(200u16)
    .header("cache-control", "public, max-age=300, s-maxage=3600")
    .header("vary", "Accept-Encoding")
    .header("etag", "\"v42\"")

let policy: http_cache_policy.CachePolicy = http_cache_policy.CachePolicy.new_options(
    req,
    res,
    t0,
    http_cache_policy.CacheOptions.default(),
)
assert policy.is_storable()
assert policy.time_to_live(t0 + 60u64) == 3540u64

match policy.before_request(req, t0 + 60u64) {
    .Fresh(cached_res) => {
        assert cached_res.headers.get("age") == .Some("60")
    },
    .Stale { request, matches } => {
        let _ = (request, matches)
    },
}
```

### Zero-Allocation `PolicyView` (`@budget(max_heap_allocs: 0)`)

```blood
let pv: http_cache_policy.PolicyView = http_cache_policy.PolicyView.new_options(
    wire_buf,
    header_spans,
    req_view,
    res_view,
    t0,
    http_cache_policy.CacheOptions.default(),
)
if pv.before_request_decision(wire_buf, header_spans, next_req_view, now) == .Fresh {
    let out_spans: [http_cache_policy.HeaderSpan; 32] = [http_cache_policy.HeaderSpan.empty(); 32]
    let out_buf: [u8; 2048] = [0u8; 2048]
    let _ = pv.response_headers_into(wire_buf, header_spans, now, mut out_spans, mut out_buf)
}
```

## Parity & Coverage vs Upstream `http-cache-semantics 3.0.0` & RFC 9111

| Capability | Rust `http-cache-semantics 3.0.0` | `http_cache_policy` `v0.1.0` |
|---|---|---|
| `CacheOptions` (`shared`, `cache_heuristic`, `immutable_min_time_to_live`, `ignore_cargo_cult`) | Yes | Yes (exact `f32` heuristic parity) |
| `CachePolicy.new_options` / `is_storable` / `age` / `max_age` / `time_to_live` / `is_stale` | Yes (`HashMap` + `HeaderMap` allocs) | Yes (owned `CachePolicy` + zero-alloc `PolicyView`) |
| `before_request` (`Fresh` / `Stale { request, matches }`) & `Vary` matching | Yes | Yes (exact parity + zero-alloc fast path) |
| `response_headers` (`Age`, `Date`, `Warning: 113`, 1xx warning & hop-by-hop removal) | Yes | Yes (owned + zero-alloc `response_headers_into`) |
| `revalidation_headers` (`If-None-Match`, `If-Modified-Since`, weak-validator guards, `If-Range`) | Yes | Yes (owned + zero-alloc `revalidation_headers_into`) |
| `after_response` / `revalidated_policy` (`304 Not Modified`, excluded body headers) | Yes | Yes (owned + zero-alloc `after_response_into`) |
| RFC 9110 §5.6.7 HTTP-date (IMF-fixdate, RFC 850 50-yr window, `asctime()`, RFC 2822) | RFC 2822 only (`time` crate) | All 4 formats (divisionless, `@budget(max_heap_allocs: 0)`) |
| RFC 9111 quoted-string `Cache-Control` escapes & `stale-while-revalidate` / `stale-if-error` | Split on `,` only | Full RFC 9110 quoted-string + escapes + all RFC 9111 extensions |
| RFC 9110 §8.8.3 `ETag` parser + strong/weak comparators | Inline `W/` trim only | Full strict `parse_etag`, `etag_strong_match`, `etag_weak_match` |

## Known Limitations

- `http_cache_policy` is **sans-I/O** (`caps: []`, `0 unsafe`): storage eviction,
  body buffering, and HTTP wire framing live in the caller's server/proxy layer.
- Like `http-cache-semantics 3.0.0`, partial range responses (`206 Partial
  Content` / `If-Range`) are treated as non-storable rather than merged.
- `PolicyView` tracks up to 8 distinct extension directives on the stack for
  duplicate-conflict detection without heap allocation; all 18 standard and
  legacy directives have dedicated conflict slots.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `http-cache-semantics` 3.0.0 + `http` 1.4.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`10946214597849305274`), ABBA interleaving, and `5×` liveness gates. Full harness and all 280 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 274-http-cache-policy Benchmark Workload (RFC 9111 / RFC 7234 HTTP Cache Policy Engine)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.214 ms/call | 1.247 ms/call | **Blood 5.84× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2164 KiB | 2456 KiB | -12% |
| **Native ELF binary** (stripped release) | 239.9 KiB | 452.8 KiB | -47% |
| **Release build time** (cold) | 3.0s | 5.8s | 1.9× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.327 ms/call | 1.892 ms/call | **Blood 5.78× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 104.9 KiB / **28.1 KiB** | 181.6 KiB / 69.4 KiB | -60% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 38.7 KiB / **19.1 KiB** | 127.2 KiB / 55.4 KiB | -66% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=60 executed=60 passed=60 failed=0 skipped=0 refused=0` (1.07s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 5.84× faster natively** (`0.214 ms` vs `1.247 ms`) and **Blood is 5.78× faster in WASM32** (-66% `Oz` gz), with `0 unsafe`, `caps: []`, -47% native ELF, and -12% Peak RSS.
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

## Credits & License

- Licensed under the **BSD 2-Clause License** (see [`LICENSE`](LICENSE)).
- Upstream attribution (`http-cache-semantics 3.0.0`, Kornel Lesiński,
  BSD-2-Clause) and RFC references are documented in [`NOTICE.md`](NOTICE.md).
