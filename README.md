# `beancount` — Pure Blood Beancount v2/v3 Double-Entry Accounting Parser, Decimal Engine, Ledger & Writer

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/beancount/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/beancount/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/beancount@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/beancount/](https://blood-libs.github.io/beancount/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.389 ms | 2.301 ms | **Blood 5.92× faster** |
| WASM32 `Oz` gz | 18.8 KiB | 57.2 KiB | -67% |
| Native ELF / RSS | 207.0 KiB / 1956 KiB | 428.8 KiB / 4428 KiB | -52% ELF |
| LLVM Tests | 31/31 passed (1.06s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation streaming and full AST toolkit for **Beancount v2/v3**
double-entry plain-text accounting ledgers in pure **Blood `v0.0.26`**, featuring behavioral
parity with [`jcornaz/beancount-parser`](https://github.com/jcornaz/beancount-parser) (`2.6.0`)
plus the full official [Beancount Language Syntax v2/v3](https://beancount.github.io/docs/beancount_language_syntax.html),
an exact 96-bit fixed-scale `Decimal` arithmetic engine, a double-entry balance/ledger verifier,
and a canonical `BeancountWriter`.

## Capabilities & Scope

- **Exact Fixed-Scale Decimal Arithmetic (`decimal.blood`):**
  - 16-byte `@repr(C)` `Decimal` (`96-bit` unsigned magnitude + sign + `u8` scale `0..=28`,
    matching `rust_decimal::Decimal` precision with zero floating-point drift).
  - Exact parsing with `,` thousands separators (`1,234,567.89`), leading/trailing dots (`.125`, `42.`),
    exact cross-scale `Eq`/`Ord`, `normalize()`, `add`/`sub`/`mul`/`div` (192-bit intermediate
    precision + HalfEven rounding), and zero-alloc `write_into`.
  - Built-in Beancount arithmetic expression evaluator (`+`, `-`, `*`, `/`, unary negation,
    parentheses, `*/` > `+-` precedence, anti-DoS recursion limit `DEFAULT_MAX_EXPR_DEPTH = 64`).
- **Complete Beancount v2/v3 Lexer, Zero-Alloc Streaming Scanner & AST (`types.blood`, `stream.blood`, `parser.blood`):**
  - Validated Gregorian calendar `Date` (`YYYY-MM-DD` and v3 `YYYY/MM/DD`) with leap-year checks.
  - Hierarchical accounts (`Assets`/`Liabilities`/`Equity`/`Income`/`Expenses` plus localized roots
    like `Aktiva`/`Ausgaben`), currencies/commodities (`USD`, `BRL`, `VTI`, `A1`, v3 `/SYM`),
    tags `#tag`, links `^link`, and all 8 metadata types (`string`, `account`, `currency`, `date`,
    `tag`, `bool`, `decimal`, `amount`) on both directives and postings.
  - **All 12 Directives:** `Transaction` (`*`/`!`/`txn`/custom flag, payee + narration, tags, links,
    postings with optional flag, auto-elided amount, `CostSpec` `{...}` / `{{total}}` / date /
    `"lot-label"` / `{*}`, `PriceAnnotation` `@` / `@@`, and posting metadata), `Open` (currencies
    + booking method), `Close`, `Commodity`, `Balance` (with optional `~ tolerance`), `Pad`,
    `Price`, `Event`, `Note`, `Document`, `Query`, and `Custom`.
  - **All 7 Top-Level Controls:** `option`, `plugin` (with optional config), `include`,
    `pushtag`/`poptag`, and `pushmeta`/`popmeta`.
  - **Zero-Allocation Streaming (`BeancountStreamIter`):** `@derive(Copy)` single-pass scanner
    proven `@budget(max_heap_allocs: 0)` with zero-alloc sub-iterators (`TagLinkIter`,
    `CurrencyListIter`, `CustomValueIter`) and stack-buffer string unescaping (`unescape_string_into`).
- **Double-Entry Balance & Accounting Engine (`ledger.blood`):**
  - Keyed `std.SecureMap`-backed `compute_balances` / `compute_balances_with` (HashDoS-safe, `caps: []`).
  - Exact posting weights (units, unit cost `{C}`, total cost `{{C}}`, unit price `@`, total price `@@`),
    automatic single-posting elision inference (single- and multi-currency), configurable tolerance,
    chronological ordering (`Open -> Balance -> Pad -> Transaction -> Close`), `Pad` auto-padding,
    and `Balance` assertion verification.
- **Canonical Beancount Formatter (`writer.blood`):**
  - `BeancountWriter` and `format_file` emit deterministic, idempotent Beancount text that
    round-trips cleanly through both `beancount.parse` and upstream `beancount-parser 2.6.0`.

## Installation

Add `beancount` to your `package.blood`:

```blood
Package {
    name: "my_ledger_app"
    src: "."
    deps: [
        Dep { name: "beancount", git: "https://github.com/Blood-Libs/beancount", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Parsing, Double-Entry Verification & Canonical Formatting

```blood
let src: str = """
2026-01-01 open Assets:Bank:Checking USD
2026-01-01 open Expenses:Cloud USD
2026-01-01 open Income:SaaS USD

2026-01-05 * "Stripe" "Monthly payouts" #saas
  Assets:Bank:Checking  4,500.00 USD
  Income:SaaS

2026-01-10 * "AWS" "Infrastructure"
  Expenses:Cloud        (120.50 + 29.50) * 2 USD
  Assets:Bank:Checking

2026-01-15 balance Assets:Bank:Checking  4,200.00 USD
"""

let file: beancount.BeancountFile = beancount.parse(src)?
let state: beancount.LedgerState = beancount.compute_balances(file)?
let checking: beancount.Decimal = state.balance_of("Assets:Bank:Checking", "USD")
// checking == 4200.00
let canonical: str = beancount.format_file(file)?
```

### Zero-Allocation Streaming (`@budget(max_heap_allocs: 0)`)

```blood
let it: beancount.BeancountStreamIter = beancount.BeancountStreamIter.new(ledger_bytes)
let scratch: [u8; 4096] = [0u8; 4096]
loop {
    let .Some(ev) = it.next()? else { break }
    match ev {
        .Transaction { date, narration, has_narration, .. } => {
            if has_narration {
                let n: u64 = beancount.unescape_string_into(ledger_bytes, narration, mut scratch)?
                let _ = (date, scratch[0u64..n])
            }
        },
        .Posting { account, has_amount, amount, currency, .. } => {
            let _ = (account.slice(ledger_bytes), has_amount, amount, currency.slice(ledger_bytes))
        },
        _ => {},
    }
}
```

## Coverage & Parity Matrix

| Area | Feature | Status | Notes |
|---|---|---|---|
| Core Types | Exact 96-bit `Decimal` (`scale 0..=28`, `,`, HalfEven, `normalize`) | Complete | Matches `rust_decimal::Decimal` domain & rounding |
| Core Types | Arithmetic expressions (`+`, `-`, `*`, `/`, unary, `(...)`, precedence) | Complete | Bounded depth (`max_expr_depth = 64`) |
| Core Types | Gregorian `Date` validation (`YYYY-MM-DD`, v3 `YYYY/MM/DD`, leap years) | Complete | Rejects `2026-02-29`, `1900-02-29`, `04-31`, etc. |
| Directives | `Transaction`, `Open`, `Close`, `Commodity`, `Balance`, `Pad`, `Price`, `Event` | Complete | Full parity with `beancount-parser 2.6.0` |
| Directives | `Note`, `Document`, `Query`, `Custom` | Complete | Full Beancount v2/v3 specification |
| Controls | `option`, `include`, `pushtag`, `poptag`, `plugin`, `pushmeta`, `popmeta` | Complete | Stack scoping + directive metadata override |
| Postings | Flags, elided amount, `{...}` / `{{...}}` / lot label / `{*}`, `@` / `@@`, metadata | Complete | All 8 metadata value types supported |
| Streaming | `BeancountStreamIter` + `TagLinkIter` + `CurrencyListIter` + `CustomValueIter` | Complete | Proven `@budget(max_heap_allocs: 0)` |
| Ledger | Double-entry verification, auto-elision, `Pad`, `Balance` assertions, `compute_balances` | Complete | `std.SecureMap`, chronological same-day ordering |
| Writer | Canonical `BeancountWriter` / `format_file` | Complete | Round-trips through `beancount` & `beancount-parser 2.6.0` |
| I/O | Recursive filesystem `include` loading (`read_files`) | Out of scope | Pure library (`caps: []`); callers resolve `file.includes` |
| Booking | Lot-level FIFO/LIFO/HIFO capital-gains lot matching engine | Phase 2 | Cost basis weights and booking methods parsed & validated |

## Verification

```bash
blood check
blood lint
blood test --engine vm
blood test --engine native
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `beancount-parser` 2.6.0 + `rust_decimal` 1 using identical fixtures, identical FNV-1a 64-bit output checksums (`6634198255969499752`), ABBA interleaving, and `5×` liveness gates. Full harness and all 212 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 210-beancount Benchmark Workload (Beancount Double-Entry Accounting Ledger Parsing)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.389 ms/call | 2.301 ms/call | **Blood 5.92× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1956 KiB | 4428 KiB | -56% |
| **Native ELF binary** (stripped release) | 207.0 KiB | 428.8 KiB | -52% |
| **Release build time** (cold) | 2.0s | 9.5s | 4.8× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.521 ms/call | 3.250 ms/call | **Blood 6.24× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 75.8 KiB / **23.1 KiB** | 153.7 KiB / 57.1 KiB | -60% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 48.7 KiB / **18.8 KiB** | 135.1 KiB / 57.2 KiB | -67% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=31 executed=31 passed=31 failed=0 skipped=0 refused=0` (1.06s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 5.92× faster natively** (`0.389 ms` vs `2.301 ms`) and **Blood is 6.24× faster in WASM32** (-67% `Oz` gz), with `0 unsafe`, `caps: []`, -52% native ELF, and -56% Peak RSS.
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

## License

MIT — see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md).
