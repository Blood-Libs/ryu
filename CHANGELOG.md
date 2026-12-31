# Changelog

All notable changes to `ryu` (`Blood-Libs/ryu`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Common Constants, Errors & Approximations (`common.blood`):** `MAX_F64_LEN`
  (`24`), `MAX_F32_LEN` (`16`), `BUFFER_SIZE` (`24`), IEEE-754 layout constants,
  zero-alloc `FormatError` and `ParseError`, `FloatingDecimal64`,
  `FloatingDecimal32`, `DIGIT_TABLE` (`200` bytes), `decimal_length9`,
  `decimal_length17`, `log2_pow5`, `pow5bits`, `ceil_log2_pow5`, `log10_pow2`,
  and `log10_pow5`.
- **Full & Compact Power-of-5 Tables (`tables.blood`):** exact bit-identical
  `DOUBLE_POW5_INV_SPLIT` (342 × 128-bit), `DOUBLE_POW5_SPLIT` (326 × 128-bit),
  L1-friendly `FLOAT_POW5_INV_SPLIT` (55 × 64-bit), `FLOAT_POW5_SPLIT`
  (48 × 64-bit), and compact `compute_pow5` / `compute_inv_pow5` generators.
- **Core Ryū `d2s` & `f2s` Converters (`d2s.blood`, `f2s.blood`):** pure Blood
  `d2d`, `f2d`, `pow5_factor`, `pow5factor_32`, `multiple_of_power_of_5`,
  `multiple_of_power_of_2`, `mul_shift_64`, `mul_shift_32`, and 2-multiply
  `(vr, vp, vm)` boundary evaluators (`0 unsafe`, `@overflow(wrap)`).
- **Zero-Allocation Pretty, Scientific & `Buffer` API (`pretty.blood`):**
  exact `ryu 1.0.23` pretty formatting (`format_f64_into`, `format_f32_into`,
  `format_f64_finite_into`, `format_f32_finite_into`, `format_f64_bits_into`,
  `format_f32_bits_into`, `format_f64_bits_finite_into`,
  `format_f32_bits_finite_into`), scientific raw formatting (`format_f64_raw_into`,
  `format_f32_raw_into`, `format_f64_raw`, `format_f32_raw`), reusable 24-byte
  inline stack `Buffer`, and ergonomic `str` helpers (`format_f64`, `format_f32`,
  `format_f64_finite`, `format_f32_finite`, `format_f64_bits`,
  `format_f32_bits`) with packed `u64`/`u32`/`u16` `DIGIT_TABLE` stores.
- **Ryū Decimal Parsers (`parse.blood`):** zero-allocation `s2d` / `parse_f64`
  and `s2f` / `parse_f32`.
- **Verification Suite:** 40 tests across `ryu_tests.blood` and
  `budget_property_tests.blood` porting 100% of upstream `ryu 1.0.23` tests,
  3 `@budget(max_heap_allocs: 0)` proofs, 5 `std.Tape` round-trip & shortest-digit
  minimality property tests, and a zero-trap fuzz suite.
