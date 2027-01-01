# `ryu` — Pure Blood Ulf Adams Ryū Shortest Exact IEEE-754 Float Formatter

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/ryu/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/ryu/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/ryu@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/ryu/](https://blood-libs.github.io/ryu/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Core, Math & Systems

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.651 ms | 0.686 ms | **Blood 1.05× faster** |
| WASM32 `Oz` gz | 16.0 KiB | 20.4 KiB | -21% |
| Native ELF / RSS | 166.0 KiB / 1856 KiB | 316.2 KiB / 1972 KiB | -48% ELF |
| LLVM Tests | 40/40 passed (0.68s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Zero-allocation **Ulf Adams Ryū** shortest exact round-trip IEEE-754 `f64` &
`f32` decimal float-to-string formatter (plus Ryū `s2d` / `s2f` decimal-to-float
parsers) in pure **Blood `v0.0.26`** with **100% character-for-character
semantic parity** against [`dtolnay/ryu`](https://github.com/dtolnay/ryu)
(`1.0.23`, 1.56B+ crates.io downloads, `Apache-2.0 OR BSL-1.0`).

## Capabilities & Scope

- **Exact Ryū `d2s` (`f64`) & `f2s` (`f32`) Algorithms (`d2s.blood`, `f2s.blood`, `tables.blood`):**
  - Full 128-bit `DOUBLE_POW5_INV_SPLIT` (342 pairs) and `DOUBLE_POW5_SPLIT`
    (326 pairs) precomputed tables plus compact L1-friendly 64-bit
    `FLOAT_POW5_INV_SPLIT` (55 entries) and `FLOAT_POW5_SPLIT` (48 entries) —
    all computed in pure Blood `u64` / `std.u64.mul_wide` / `std.u64.mul_hi`
    arithmetic with `@overflow(wrap)` and `0 unsafe`.
  - Compact small-table generators (`compute_pow5`, `compute_inv_pow5`) verified
    bit-for-bit against all 326 forward and 292 inverse full-table entries.
  - 2-multiply `(vr, vp, vm)` boundary evaluation (`mul_shift_all_64` and
    `mul_shift_all_32`) replacing six wide multiplications with two while
    preserving bit-exact parity across all normal, subnormal, halfway
    ties-to-even, and non-finite bit patterns.
- **Exact `ryu 1.0.23` Pretty & Raw Scientific Formatting (`pretty.blood`):**
  - Reusable 24-byte inline stack `Buffer` (`Buffer.new`, `format_f64`,
    `format_f32`, `format_f64_finite`, `format_f32_finite`, `format_f64_bits`,
    `format_f32_bits`, `format_f64_raw`, `format_f32_raw`, `as_bytes`, `len`,
    `is_empty`, `to_str`).
  - Zero-allocation slice writers (`format_f64_into`, `format_f32_into`,
    `format_f64_finite_into`, `format_f32_finite_into`, `format_f64_bits_into`,
    `format_f32_bits_into`, `format_f64_bits_finite_into`,
    `format_f32_bits_finite_into`, `format_f64_raw_into`, `format_f32_raw_into`)
    emitting 8 digits per `u64` store / 4 digits per `u32` store / 2 digits per
    `u16` store via the 200-byte `DIGIT_TABLE`.
  - Ergonomic `str` helpers (`format_f64`, `format_f32`, `format_f64_finite`,
    `format_f32_finite`, `format_f64_bits`, `format_f32_bits`, `format_f64_raw`,
    `format_f32_raw`).
  - Exact pretty formatting thresholds matching `ryu 1.0.23`:
    - Special values: `"NaN"`, `"inf"`, `"-inf"`, `"0.0"`, `"-0.0"`.
    - `f64`: fixed decimal for `-5 < kk <= 16` (`0.00001`..`1234000000000000.0`),
      scientific notation otherwise (`1e-6`, `1e16`, `5e-324`, `1.7976931348623157e308`).
    - `f32`: fixed decimal for `-6 < kk <= 13` (`0.000001`..`1234000000000.0`),
      scientific notation otherwise (`1e-7`, `1.234e13`, `1e-45`, `3.4028235e38`).
- **Ryū Exact Decimal Parsers (`parse.blood`):**
  - Zero-allocation `s2d` / `parse_f64` (up to 17 significant digits) and
    `s2f` / `parse_f32` (up to 9 significant digits) with `ParseError`
    (`InputTooShort`, `InputTooLong`, `MalformedInput`).

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0
  external dependencies** (`std` only) — compiles identically on native LLVM,
  BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation hot paths (`@budget(max_heap_allocs: 0)`):**
  `Buffer`, `format_f64_into`, `format_f32_into`, `format_f64_finite_into`,
  `format_f32_finite_into`, `format_f64_raw_into`, `format_f32_raw_into`,
  `s2d`, and `s2f` all pass `@budget(max_heap_allocs: 0)` verification.
- **Verified & fuzz-hardened:** 40 tests across `ryu_tests.blood` and
  `budget_property_tests.blood` porting 100% of upstream `ryu 1.0.23` unit
  tests (`common_test.rs`, `d2s_intrinsics_test.rs`, `d2s_table_test.rs`,
  `d2s_test.rs`, `f2s_test.rs`, `s2d_test.rs`, `s2f_test.rs`), 3
  `@budget(max_heap_allocs: 0)` proofs, 5 `std.Tape` round-trip & shortest-digit
  minimality property tests, and a zero-trap parser fuzz suite.

## Installation

Add `ryu` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "ryu", git: "https://github.com/Blood-Libs/ryu", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Allocation Formatting with `Buffer`

```blood
let b: ryu.Buffer = ryu.Buffer.new()

let n1: u64 = b.format_f64(1.234f64)
assert n1 == 5u64 && std.bytes.eq(b.as_bytes(), "1.234")

let n2: u64 = b.format_f64(std.f64.from_bits(1u64))
assert std.bytes.eq(b.as_bytes(), "5e-324")

let n3: u64 = b.format_f32(3.4028235e38f32)
assert std.bytes.eq(b.as_bytes(), "3.4028235e38")
```

### Slice Writers & Scientific Notation

```blood
let out: [u8; 24] = [0u8; 24]
let len: u64 = ryu.format_f64_into(3.141592653589793f64, mut out)?
assert std.bytes.eq(out[0u64..len], "3.141592653589793")

assert ryu.format_f64(std.f64.NAN) == "NaN"
assert ryu.format_f64(std.f64.NEG_INFINITY) == "-inf"
assert ryu.format_f64_raw(123.45f64) == "1.2345e2"
assert ryu.format_f32_raw(1e-45f32) == "1e-45"
```

## Parity & Coverage vs Upstream `ryu 1.0.23`

| Capability | Upstream `ryu 1.0.23` | `ryu` `v0.1.0` |
|---|---|---|
| `Buffer` (24-byte stack array, zero-alloc) | `Buffer::new`, `format`, `format_finite` | `Buffer.new`, `format_f64`, `format_f32`, `format_f64_finite`, `format_f32_finite`, `format_*_bits`, `format_*_raw`, `as_bytes`, `to_str` |
| Safe slice writers (no raw pointers) | `unsafe raw::format64` / `raw::format32` | Safe zero-alloc `format_f64_into`, `format_f32_into`, `format_*_finite_into`, `format_*_bits_into`, `format_*_raw_into` (`0 unsafe`) |
| Full 128-bit power-of-5 tables (`d2s`, `f2s`) | `DOUBLE_POW5_INV_SPLIT` (342), `DOUBLE_POW5_SPLIT` (326) | Exact bit-identical `DOUBLE_POW5_INV_SPLIT`, `DOUBLE_POW5_SPLIT`, plus compact L1 `FLOAT_POW5_INV_SPLIT` (55) & `FLOAT_POW5_SPLIT` (48) |
| Compact table generators (`small` feature) | `compute_pow5`, `compute_inv_pow5` | Always available & verified bit-for-bit against full tables |
| Exact pretty rules (`NaN`, `±inf`, `±0.0`, fixed/sci thresholds) | `pretty::format64` (`-5<kk<=16`), `pretty::format32` (`-6<kk<=13`) | 100% character-for-character identical |
| Scientific notation (`[-]d[.ddd]e[-]exp`) | Internal `d2d` / `f2d` | First-class `format_f64_raw` / `format_f32_raw` & `*_into` |
| Exact decimal parsers (`s2d`, `s2f`) | Internal `s2d` / `s2f` (test-only) | Public `s2d`, `parse_f64`, `s2f`, `parse_f32` (`0 unsafe`, zero-alloc) |
| `no-panic` Cargo feature | Optional Rust link-time macro | Total bounds-checked Blood (`@budget(max_heap_allocs: 0)` verified) |

## Known Limitations

- The Ryū `s2d` and `s2f` parsers mirror upstream's bounded significand limits
  (at most 17 significant mantissa digits for `s2d` and 9 for `s2f`, returning
  `ParseError.InputTooLong` on longer inputs such as 10–13-digit fixed `f32`
  integers). For arbitrary-length decimal string parsing, use `std.num.parse_f64`
  or `std.num.parse_f32`.
- Blood's `format_f64` / `format_f32` string-returning helpers store outputs
  up to 23 bytes inline inside Blood's 24-byte SSO `str`; only 24-byte extreme
  negative binary64 outputs (such as `"-2.2250738585072014e-308"`) allocate a
  heap string. Use `Buffer` or `format_*_into` for guaranteed 0-allocation
  formatting across every bit pattern.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `ryu` 1.0.23 using identical fixtures, identical FNV-1a 64-bit output checksums (`7277613072032832924`), ABBA interleaving, and `5×` liveness gates. Full harness and all 330 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 311-ryu Benchmark Workload (Ryū Shortest Exact Round-Trip IEEE-754 `f64` & `f32` Formatting)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.651 ms/call | 0.686 ms/call | **Blood 1.05× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1856 KiB | 1972 KiB | -6% |
| **Native ELF binary** (stripped release) | 166.0 KiB | 316.2 KiB | -48% |
| **Release build time** (cold) | 1.6s | 1.9s | 1.2× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.837 ms/call | 1.008 ms/call | **Blood 1.20× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 27.7 KiB / **16.5 KiB** | 35.6 KiB / 21.7 KiB | -24% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 20.3 KiB / **16.0 KiB** | 30.2 KiB / 20.4 KiB | -21% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=40 executed=40 passed=40 failed=0 skipped=0 refused=0` (0.68s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.05× faster natively** (`0.651 ms` vs `0.686 ms`) and **Blood is 1.20× faster in WASM32** (-21% `Oz` gz), with `0 unsafe`, `caps: []`, -48% native ELF, and -6% Peak RSS.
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

- Licensed under the **Apache License, Version 2.0** (see [`LICENSE`](LICENSE)).
- Upstream attribution (Ulf Adams & David Tolnay) is documented in [`NOTICE.md`](NOTICE.md).
