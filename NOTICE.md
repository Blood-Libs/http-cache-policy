# NOTICE

`http_cache_policy` (`Blood-Libs/http-cache-policy`) is an independent,
clean-room pure Blood implementation of RFC 9111 / RFC 7234 HTTP caching
semantics (`Cache-Control`, `Vary`, `ETag`, `Age`, `Expires`, `Pragma`,
`Warning`, RFC 9110 §5.6.7 HTTP-date, freshness lifetime, staleness,
response/request cacheability, and conditional revalidation).

## Upstream Reference Studied

- **Crate:** `http-cache-semantics` `3.0.0` on crates.io (`7.25M+` downloads)
  - **Repository:** `https://github.com/kornelski/rusty-http-cache-semantics`
  - **Crates.io tarball:** `https://static.crates.io/crates/http-cache-semantics/http-cache-semantics-3.0.0.crate`
  - **Tarball SHA-256:** `0603b99309a1e404c2c0945650c0f775b50bb72ac90ae570cb93f9ff05d9efe7`
  - **VCS Git SHA-1 (`.cargo_vcs_info.json`):** `b2141373103994ac3d6cc215d780b377b8e24be3`
  - **Original Author / Copyright:** Kornel Lesiński (Copyright 2016-2020 Kornel Lesiński) and contributors
  - **Original License:** BSD-2-Clause (`LICENSE` in `http-cache-semantics-3.0.0.crate`)

### Upstream BSD-2-Clause License Text (`http-cache-semantics 3.0.0`)

```text
Copyright 2016-2020 Kornel Lesiński

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

## Specifications & Algorithms Referenced

- **IETF RFC 9111 (HTTP Caching):** §3 (Storing Responses in Caches), §4 (Constructing Responses from Caches, `Vary`, Freshness, `Age`, `Expires`, Heuristic Freshness, Stale Responses, Validation), §5 (`Age`, `Cache-Control`, `Expires`, `Pragma`, `Warning`).
- **IETF RFC 7234 (Hypertext Transfer Protocol (HTTP/1.1): Caching):** obsoleted by RFC 9111; includes `Warning` code `113` (Heuristic Expiration) and `Pragma: no-cache` legacy rules.
- **IETF RFC 9110 (HTTP Semantics):** §5.6.4 (Quoted Strings), §5.6.7 (Date/Time Formats: IMF-fixdate, RFC 850 `obs-date`, ANSI C `asctime()`), §7.6.1 (`Connection` & hop-by-hop headers), §8.8.3 (`ETag` weak/strong comparison), §15 (Status Codes).
- **IETF RFC 8246 (`Cache-Control: immutable`):** immutable response freshness semantics.
- **IETF RFC 5861 (`stale-while-revalidate`, `stale-if-error`):** cache-control extension directives.
- **Howard Hinnant / Cassio Neri & Lorenz Schneider (2021):** proleptic Gregorian civil calendar conversions using divisionless multiply-shift arithmetic.

This repository contains no code copied verbatim from any upstream Rust package;
all Blood source files are original implementations written in Blood `v0.0.26`
and licensed under the BSD-2-Clause License (see [`LICENSE`](LICENSE)).
