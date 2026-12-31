# NOTICE

`beancount` (`Blood-Libs/beancount`) is an independent, clean-room pure Blood
implementation of a Beancount v2/v3 double-entry plain-text accounting lexer,
zero-allocation streaming parser, exact fixed-scale decimal arithmetic engine,
full AST parser, double-entry balance/ledger engine, and canonical writer.

## Upstream References Studied

- **Project:** `jcornaz/beancount-parser` (crate `beancount-parser` `2.6.0`)
  - **Repository:** <https://github.com/jcornaz/beancount-parser>
  - **Commit SHA studied:** `62a29e9c4dd2a1d1cd65b87a50f79e4ad204c93d`
  - **Original Author:** Jonathan Cornaz and contributors
  - **Original License:** `Unlicense`
- **Specification:** Beancount Language Syntax v2 / v3 (Double-Entry Plain-Text Accounting)
  - **Reference:** <https://beancount.github.io/docs/beancount_language_syntax.html>
  - **Original Author:** Martin Blais and contributors

## Scope Implemented

- **Exact Fixed-Scale Decimal Arithmetic (`decimal.blood`):**
  - 96-bit signed mantissa (`0 <= m < 2^96`) + `u8` scale (`0..=28`) with HalfEven
    rounding matching `rust_decimal::Decimal`, `,` thousands separators, exact comparison
    and normalization, and a bounded-depth recursive-descent evaluator for Beancount
    arithmetic expressions (`+`, `-`, `*`, `/`, unary negation, parentheses, `*/` > `+-`).
- **Beancount v2/v3 Zero-Allocation Streaming Scanner (`stream.blood`, `types.blood`):**
  - `BeancountStreamIter` (`@derive(Copy)`, proven `@budget(max_heap_allocs: 0)`), plus
    zero-alloc `TagLinkIter`, `CurrencyListIter`, and `CustomValueIter`.
  - Validated Gregorian calendar dates (`YYYY-MM-DD` and v3 `YYYY/MM/DD`) with leap-year rules.
  - All 12 directives (`Transaction`, `Open`, `Close`, `Commodity`, `Balance`, `Pad`, `Price`,
    `Event`, `Note`, `Document`, `Query`, `Custom`), all 7 top-level controls (`option`,
    `plugin`, `include`, `pushtag`, `poptag`, `pushmeta`, `popmeta`), cost specs (`{...}`,
    `{{...}}`, date, lot label, merge `*`), price annotations (`@`, `@@`), and all 8 metadata
    value types (string, account, currency, date, tag, bool, decimal, amount) on directives
    and postings.
- **Double-Entry Balance & Ledger Engine (`ledger.blood`):**
  - Posting weight calculation, single-posting auto-elision inference, balance tolerance
    verification, chronological same-day directive ordering (`Open -> Balance -> Pad -> Transaction -> Close`),
    `Pad` resolution, `Balance` assertion checks, and `std.SecureMap`-backed `compute_balances`.
- **Canonical Formatter (`writer.blood`):**
  - `BeancountWriter` and `format_file` producing canonical, idempotent Beancount output
    compatible with upstream `beancount-parser 2.6.0`.

This repository contains no code copied verbatim from any upstream crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the MIT
License (see `LICENSE`).
