# NOTICE

`ryu` (`Blood-Libs/ryu`) is an independent pure Blood implementation of Ulf
Adams's **Ryū** shortest exact round-trip IEEE-754 floating-point-to-string
conversion algorithm (and Ryū `s2d` / `s2f` decimal-to-float parsers), carrying
100% character-for-character semantic parity with `ryu 1.0.23`.

## Upstream References Studied

- **Rust Crate:** `dtolnay/ryu` (crate `ryu` `1.0.23`, 1.56B+ downloads on crates.io)
  - **Repository:** <https://github.com/dtolnay/ryu>
  - **Crates.io VCS SHA-1 (`.cargo_vcs_info.json`):** `f0b52bb194befe6fd242154f2182fafd43a819b8`
  - **Author / Maintainer:** David Tolnay (`<dtolnay@gmail.com>`)
  - **Original License:** Dual-licensed under Apache License, Version 2.0 or Boost Software License, Version 1.0 (`Apache-2.0 OR BSL-1.0`)
- **Original Algorithm & C Reference Implementation:**
  - **Paper:** Ulf Adams, *"Ryū: fast float-to-string conversion"*, PLDI 2018 (<https://dl.acm.org/citation.cfm?id=3192369>)
  - **Repository:** <https://github.com/ulfjack/ryu>
  - **Original Author / Copyright:** Copyright 2018 Ulf Adams
  - **Original License:** Dual-licensed under Apache License, Version 2.0 or Boost Software License, Version 1.0

## Semantics Implemented

- **Common Utilities & Constants (`common.blood`):** `MAX_F64_LEN` (`24`),
  `MAX_F32_LEN` (`16`), `BUFFER_SIZE` (`24`), IEEE-754 bit constants,
  `FormatError`, `ParseError`, `FloatingDecimal64`, `FloatingDecimal32`,
  `DIGIT_TABLE` (`200` bytes), `decimal_length9`, `decimal_length17`,
  `log2_pow5`, `pow5bits`, `ceil_log2_pow5`, `log10_pow2`, `log10_pow5`.
- **Precomputed Tables & Compact Generators (`tables.blood`):** full 128-bit
  `DOUBLE_POW5_INV_SPLIT` (`342` pairs) and `DOUBLE_POW5_SPLIT` (`326` pairs),
  compact L1-friendly 64-bit `FLOAT_POW5_INV_SPLIT` (`55` entries) and
  `FLOAT_POW5_SPLIT` (`48` entries), plus the small-table `compute_pow5` and
  `compute_inv_pow5` generators verified bit-for-bit against the full tables.
- **Core `d2s` & `f2s` Converters (`d2s.blood`, `f2s.blood`):** pure Blood
  `d2d` (`f64`) and `f2d` (`f32`) using `std.u64.mul_wide` / `std.u64.mul_hi`
  with `@overflow(wrap)`, `0 unsafe`, and 2-multiply `(vr, vp, vm)` boundary
  scaling (`mul_shift_all_64` / `mul_shift_all_32`).
- **Pretty & Raw Scientific Formatters + Stack `Buffer` (`pretty.blood`):**
  exact `ryu 1.0.23` pretty rules (`kk <= 16` / `-5 < kk <= 0` for `f64`,
  `kk <= 13` / `-6 < kk <= 0` for `f32`, `NaN`/`inf`/`-inf`/`0.0`/`-0.0`),
  reusable 24-byte inline stack `Buffer`, zero-allocation `format_*_into`
  writers using packed `u64`/`u32`/`u16` `DIGIT_TABLE` stores, raw scientific
  formatters (`format_f64_raw`, `format_f32_raw`), and raw-bit entry points
  (`format_f64_bits`, `format_f32_bits`).
- **Ryū Decimal Parsers (`parse.blood`):** zero-allocation `s2d` / `parse_f64`
  and `s2f` / `parse_f32` matching `ryu 1.0.23` (`src/s2d.rs`, `src/s2f.rs`).

All Blood source files in this repository are pure Blood `v0.0.26`
implementations licensed under the Apache License, Version 2.0 (see `LICENSE`).
