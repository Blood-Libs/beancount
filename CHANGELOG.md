# Changelog

All notable changes to `beancount` (`Blood-Libs/beancount`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Core Spans, Errors & Unescaping (`error.blood`):**
  - `@derive(Copy, Eq, Show)` `Span` and `BeancountError` with exact byte offset and
    1-based line diagnostics, plus zero-allocation `unescape_string_into`.
- **Exact Fixed-Scale Decimal Arithmetic (`decimal.blood`):**
  - 16-byte `@repr(C)` `Decimal` (96-bit signed mantissa, `scale 0..=28`, HalfEven rounding,
    `normalize()`, `Eq`/`Ord`/`Show`, zero-alloc `write_into`).
  - Thousands separator `,` parsing and bounded-depth Beancount expression evaluator
    (`+`, `-`, `*`, `/`, unary negation, parentheses, `*/` > `+-` precedence).
- **Beancount v2/v3 Types & Validators (`types.blood`):**
  - Gregorian leap-year validated `Date` (`YYYY-MM-DD` and v3 `YYYY/MM/DD`), `AccountType`,
    `BookingMethod`, `PriceKind`, `MetaValueView`/`MetaValue` (all 8 types), `CostSpec`,
    `PriceAnnotation`, and all 12 directive AST structures.
- **Zero-Allocation Streaming Scanner (`stream.blood`):**
  - `@derive(Copy)` `BeancountStreamIter` proven `@budget(max_heap_allocs: 0)` with
    `TagLinkIter`, `CurrencyListIter`, and `CustomValueIter`.
  - Complete coverage of all 12 Beancount directives and all 7 top-level control directives
    (`option`, `plugin`, `include`, `pushtag`, `poptag`, `pushmeta`, `popmeta`).
- **High-Level AST Parser (`parser.blood`):**
  - `parse`, `parse_bytes`, and `parse_with_options` resolving `pushtag`/`poptag` and
    `pushmeta`/`popmeta` stacks cleanly into `BeancountFile`.
- **Double-Entry Balance & Accounting Engine (`ledger.blood`):**
  - `resolve_transaction`, `verify_transaction`, `compute_balances`, and `compute_balances_with`
    with keyed `std.SecureMap` storage, posting weight calculation (cost & price), single-posting
    elision inference, chronological same-day ordering, `Pad` adjustments, and `Balance` checks.
- **Canonical Formatter (`writer.blood`):**
  - `BeancountWriter` and `format_file` producing idempotent canonical Beancount text compatible
    with upstream `beancount-parser 2.6.0`.
- **Verification Suite (`decimal_tests.blood`, `parser_tests.blood`, `ledger_property_tests.blood`):**
  - 31 BIR VM tests including `@budget(max_heap_allocs: 0)` proofs, `std.Tape` decimal algebra,
    writer/parser round-trip & double-entry conservation properties, and zero-trap fuzzing.
