<div align="center">

# 📈 Yubi Bond Engine

**A deterministic, high-precision bond pricing engine** — feed it a term sheet and a quote, and get back the cash-flow schedule, clean/dirty price, accrued interest, yield, duration, convexity, DV01, Z-spread and price elasticity of demand. Verified against QuantLib to 1e-10, and fast enough to reprice millions of bonds per second.

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](#-tech-stack)
[![NumPy](https://img.shields.io/badge/NumPy-2.2.1-013243?logo=numpy&logoColor=white)](#-tech-stack)
[![Tests](https://img.shields.io/badge/tests-320%20passing-10b981)](#-tests-320-passing)
[![QuantLib](https://img.shields.io/badge/QuantLib-1e--10%20parity-0ea5e9)](#-tests-320-passing)
[![Docker](https://img.shields.io/badge/Docker-hash--locked-2496ED?logo=docker&logoColor=white)](#-reproducibility)
[![Hypothesis](https://img.shields.io/badge/Hypothesis-property%20tests-f59e0b)](#-tests-320-passing)

[**📄 Technical write-up**](./SUBMISSION.md) · [Benchmarks](./bench/results.md) · [Repository](https://github.com/mittalsaks/yubi-challenge-bond-engine)

</div>

<br/>

> **Yubi Engineering Campus Challenge — Problem 1: High-Precision Bond Pricing Engine.**

---

## 📖 Table of Contents

- [What this is](#-what-this-is)
- [Features](#-features)
- [Run it: one command](#-run-it-one-command)
- [Architecture](#-architecture)
- [Two Engines, One Truth](#-two-engines-one-truth)
- [The Maths](#-the-maths)
- [Input Format](#-input-format)
- [CLI Reference](#-cli-reference)
- [Key Design Decisions](#-key-design-decisions)
- [Performance](#-performance)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Configuration](#-configuration)
- [Data Model](#-data-model)
- [Reproducibility](#-reproducibility)
- [Tests: 320 passing](#-tests-320-passing)
- [Known Limitations](#-known-limitations)
- [Deployment](#-deployment)

---

## 🧭 What this is

Pricing a bond correctly is mostly about **conventions**: which day-count rule measures the accrued interest, whether a coupon falling on a Sunday is paid on Monday, whether the yield compounds twice a year or once. Get one convention wrong and the price is off by cents per 100 — which is real money across a book.

This engine takes a bond's term sheet and a market quote and does everything from schedule generation to risk numbers, with **exact, reproducible results**: the same input gives bit-identical output regardless of run, order or worker count.

A quote is either a **yield** (the engine computes the price) or a **clean price** (the engine solves for the yield). The brief's "price elasticity" is answered two ways: how price reacts to yield (duration, DV01, yield elasticity), and how *demand* reacts to price (a log-log fit of observed price/quantity).

---

## ✨ Features

<table>
<tr><td width="33%" valign="top">

### 🗓️ Term Sheet Conventions
- **6 day-counts**: 30/360, 30E/360, ACT/360, ACT/365F, ACT/ACT-ISDA, ACT/ACT-ICMA
- Coupon dates generated **backward from maturity**, with short front stubs and end-of-month rule
- Business-day rules: FOLLOWING, MODIFIED_FOLLOWING, PRECEDING, UNADJUSTED
- Holiday calendars; cash is discounted on the **adjusted payment date**

</td><td width="33%" valign="top">

### 💹 Pricing & Risk
- Dirty / clean price, accrued interest
- Yield from price (safe bracketed Newton + bisection)
- Macaulay & modified duration, convexity, DV01 (all analytic)
- Yield elasticity, separate yield-compounding frequency
- **Z-spread** over a zero curve, with rich/cheap signal

</td><td width="33%" valign="top">

### ⚡ Throughput
- Scalar engine: the precision reference (`math.fsum`)
- **Vectorized engine**: whole book in one pass with NumPy
- ~**2.4 million bonds/sec** price, ~1.4M risk, ~130k yield solve
- Parallel setup, chunked streaming for 1M+ books
- Bitwise deterministic

</td></tr>
<tr><td colspan="3" valign="top">

### 📉 Price Elasticity of Demand
- Arc and constant-elasticity (log-log) fit of observed `(price, quantity)` per bond
- Chained to yield elasticity: `dlnQ/dlny = (dlnQ/dlnP) × (dlnP/dlny)`
- Recovers a planted elasticity to 1e-9 in tests

</td></tr>
</table>

**Robust input** — Excel BOMs, CRLF, header case and common synonyms (`ISIN`, `Par`, `YTM`, `Qty` ...) are accepted, but **values are never guessed**: percent-style coupons, bad dates, NaN and reversed dates fail loudly with `file:line`.

---

## 🚀 Run it: one command

```bash
make run
```

This runs the full test suite, prices the sample quotes, shows Z-spreads and demand elasticity, and runs a 20k-bond benchmark, end to end in about **20 seconds**. Needs Python 3.11+ and `pip install -r requirements-dev.txt` first. No local setup:

```bash
docker build -t yubi-bond-engine . && docker run --rm yubi-bond-engine
```

**Run on your own (out-of-sample) data:**

```bash
make run BONDS=path/to/bonds.csv QUOTES=path/to/quotes.csv      # optionally ENGINE=vectorized CURVE=.. DEMAND=..
docker run --rm -v "$PWD/eval:/data" -e BONDS=/data/bonds.csv -e QUOTES=/data/quotes.csv yubi-bond-engine
make stress N=100000 SEED=7      # generate a never-seen random book and price it
```

Example output (prices per 100 face):

```
bond                 settle     in        YTM %      clean   accrued      dirty  MacDur  ModDur   Convex    DV01
UST-2031             2026-12-07 yield   4.30000   99.33030   1.27785  100.60815   3.842   3.761   16.828  0.0378
GSEC-2035-EOM        2026-12-07 price   6.97094   99.85000   1.89368  101.74368   6.564   6.343   51.271  0.0645
```

---

## 🏗️ Architecture

```mermaid
flowchart TD
    classDef input fill:#0c4a6e,stroke:#38bdf8,stroke-width:2px,color:#f0f9ff
    classDef conv fill:#3b0764,stroke:#a78bfa,stroke-width:2px,color:#faf5ff
    classDef core fill:#1e293b,stroke:#94a3b8,stroke-width:2px,color:#f1f5f9
    classDef fast fill:#78350f,stroke:#fbbf24,stroke-width:2px,color:#fffbeb
    classDef out fill:#064e3b,stroke:#34d399,stroke-width:2px,color:#ecfdf5

    CSV["📄 bonds.csv · quotes.csv<br/>curve.csv · demand.csv"]:::input
    LOAD["🛡️ csvio + loader<br/>tolerant headers, strict values<br/>errors cite file:line"]:::core
    BOND["Bond<br/>validated, immutable"]:::core

    DC["📐 daycount<br/>6 conventions"]:::conv
    CAL["📅 calendar<br/>holidays + roll rules"]:::conv
    SCH["🗓️ schedule<br/>backward from maturity, stubs, EOM"]:::core

    CTX["🧱 PricingContext<br/>built once per bond + settlement"]:::core
    PR["pricer<br/>yield → price"]:::core
    SOL["solver<br/>price → yield"]:::core
    RISK["risk<br/>duration, convexity, DV01"]:::core
    CURVE["curve<br/>Z-spread, rich/cheap"]:::core
    DEM["demand<br/>elasticity of demand"]:::core

    BATCH["⚡ batch.BatchBook<br/>flat NumPy arrays, whole book per pass"]:::fast
    OUT["🖥️ CLI table / JSON"]:::out

    CSV --> LOAD --> BOND --> SCH
    DC --> SCH
    CAL --> SCH
    SCH --> CTX
    CTX --> PR
    CTX --> SOL
    CTX --> RISK
    CTX --> CURVE
    PR --> OUT
    SOL --> OUT
    RISK --> OUT
    CURVE --> OUT
    CSV --> DEM --> OUT
    CTX ==>|"many contexts"| BATCH ==> OUT
```

**How to read it:** the heavy, yield-independent work (dates, schedules, discount times) is done **once** per bond and settlement date and stored in a `PricingContext`. Pricing, solving and risk then only redo cheap discounting — which is why repricing a whole book is fast.

| Module | Responsibility |
|---|---|
| `daycount.py` | Year fraction between two dates for 6 conventions (ISDA 2006 §4.16, ICMA Rule 251) |
| `calendar.py` | Weekend/holiday calendars; FOLLOWING, MODIFIED_FOLLOWING, PRECEDING, UNADJUSTED |
| `instrument.py` | `Bond` dataclass; rejects bad input at the boundary, reporting all errors at once |
| `schedule.py` | Coupon dates generated backward from maturity, short front stubs, end-of-month rule, payment-date adjustment |
| `pricer.py` | Dirty price, accrued interest, clean price; cash-flow times from day-count year fractions |
| `solver.py` | Yield from price: bracketed Newton-Raphson with bisection fallback |
| `risk.py` | Macaulay/modified duration, convexity, DV01, yield elasticity (all analytic) |
| `quotes.py` | Values a quote given as either a yield or a price (scalar or vectorized); settlement check |
| `curve.py` | Zero curve, curve pricing, Z-spread solver, rich/cheap |
| `demand.py` | Arc and constant-elasticity (log-log) price elasticity of demand, chained to yield |
| `batch.py` | Vectorized engine: flat (ragged) cash-flow arrays, batch price/risk/yield solve, parallel setup |
| `synthetic.py` | Deterministic random bond book (fixed seed) for benchmarks and stress tests |
| `csvio.py` | Tolerant CSV header matching (BOM, case, synonyms) shared by all loaders |
| `loader.py`, `cli.py` | CSV input with `file:line` errors; table/JSON output |

---

## 🧠 Two Engines, One Truth

> **The scalar engine is the precision reference. The vectorized engine is the speed engine. They must agree on every bond.**

```mermaid
flowchart LR
    classDef ref fill:#0f172a,stroke:#38bdf8,color:#e2e8f0,stroke-width:2px
    classDef fast fill:#0f172a,stroke:#fbbf24,color:#e2e8f0,stroke-width:2px
    classDef test fill:#0f172a,stroke:#a78bfa,color:#e2e8f0,stroke-width:2px
    classDef ok fill:#065f46,stroke:#10b981,color:#ffffff,stroke-width:2px

    S["🎯 Scalar engine<br/>math.fsum, exactly rounded sums<br/>50-digit decimal + QuantLib checked"]:::ref
    V["⚡ Vectorized engine<br/>NumPy, flat arrays, whole book"]:::fast
    T["🧪 Tests<br/>3,000 synthetic bonds + random Hypothesis books"]:::test
    R(["✅ max difference 6e-14 per 100 face<br/>bitwise deterministic"]):::ok

    S --> T
    V --> T
    T --> R
```

The scalar engine is checked against a 50-digit decimal reference (1e-12) and against **QuantLib** (1e-10). The vectorized engine is then checked against the scalar one for thousands of bonds, so speed never costs accuracy. Results do not depend on book order, chunking or worker count.

---

## 📐 The Maths

```
dirty = Σ CF_k / (1 + y/g)^(g·T_k)        g = yield compounding per year (default: coupon frequency)
T_k   = yf(settlement → first pay date) + Σ yf(pay date j-1 → pay date j), in the bond's day count
clean = dirty − accrued
```

| Measure | Formula | Meaning |
|---|---|---|
| Macaulay duration | Σ (t_k/f)·PV_k / P | PV-weighted average time to cash flows (years) |
| Modified duration | Mac / (1 + y/f) | % price change per unit change in yield |
| Convexity | Σ PV_k·t_k(t_k+1)/f² / (P(1+y/f)²) | curvature; corrects duration for large moves |
| DV01 | ModDur × P × 0.0001 | price change for a 1 basis-point move |
| Yield elasticity | −ModDur × y | (dP/P)/(dy/y); equals 0 at y = 0, so read it with duration, not alone |
| Z-spread | s such that Σ CF_k·e^(−(z(t_k)+s)·t_k) = dirty | constant spread over the zero curve; rich/cheap vs the curve |
| Demand elasticity | dlnQ/dlnP | log-log fit of observed (price, quantity); × yield elasticity gives dlnQ/dlny |

---

## 🧾 Input Format

Headers are matched leniently: an Excel UTF-8 BOM, CRLF line endings, blank lines, header case/spaces and common synonyms (`ISIN`, `Par`, `Coupon`, `Maturity`, `YTM`, `Price`, `Qty` ...) are accepted (see `csvio.py`). **Values are never guessed:** every value is still validated and errors cite `file:line`.

**`bonds.csv`** — one row per bond; columns after `day_count` are optional:

| Column | Example | Notes |
|---|---|---|
| `bond_id` | `GSEC-2030` | unique |
| `face_value` | `100` | > 0 |
| `coupon_rate` | `0.0718` | annual, **decimal** (7.18% = 0.0718); `7.18` is rejected |
| `frequency` | `2` or `Semiannual` | 1, 2, 4, 12 |
| `issue_date`, `maturity_date` | `2025-07-24` | ISO dates |
| `day_count` | `30/360`, `ACT/ACT-ICMA`, `Actual/365 Fixed` … | 6 conventions, common spellings accepted |
| `business_day` | `FOLLOWING` | default FOLLOWING; also MODIFIED_FOLLOWING, PRECEDING, UNADJUSTED |
| `calendar` | `INDIA_SAMPLE` | default WEEKENDS_ONLY |
| `redemption` | `100` | % of face repaid; default 100 |
| `yield_frequency` | `1` | yield compounding per year; default = coupon frequency |
| `coupon_basis` | `FIXED` | `FIXED` = C/f each regular period, `ACCRUAL` = rate × year fraction; default `AUTO` = ACCRUAL for ACT/360, FIXED otherwise |
| `discount_on` | `PAYMENT` | `PAYMENT` = business-day-adjusted pay dates (default); `SCHEDULED` = coupon dates |

**`quotes.csv`** — `bond_id, settlement_date, yield, clean_price`. Give **exactly one** of `yield` (decimal) or `clean_price` (per 100 face) per row. A settlement on a weekend or holiday prints a warning; `--strict-settlement` rejects it.

**`curve.csv`** — `tenor_years, zero_rate` (continuously compounded, decimal; linear interpolation, flat beyond the ends).

**`demand.csv`** — `bond_id, price, quantity` (two or more distinct price levels per bond).

---

## 🖥️ CLI Reference

Run as `python -m bondengine <command>` (or `bondengine <command>` once installed). Every command takes `--json` for machine-readable output.

<details>
<summary><strong><code>schedule</code></strong> — cash-flow schedules</summary>

| Argument | Description |
|---|---|
| `csv` | Bonds CSV |
| `--bond ID` | Only this `bond_id` |
| `--json` | Machine-readable output |

</details>

<details>
<summary><strong><code>price</code></strong> — price quotes with risk measures</summary>

| Argument | Description |
|---|---|
| `bonds`, `quotes` | Term sheet CSV and quotes CSV |
| `--engine scalar\|vectorized` | Precision reference (default) or the fast batch engine |
| `--strict-settlement` | Reject a non-business-day settlement instead of warning |
| `--json` | Machine-readable output |

</details>

<details>
<summary><strong><code>zspread</code></strong> — Z-spread and rich/cheap vs a zero curve</summary>

| Argument | Description |
|---|---|
| `bonds`, `quotes`, `curve` | Bonds, quotes and zero-curve CSVs |
| `--strict-settlement`, `--json` | As above |

</details>

<details>
<summary><strong><code>demand</code></strong> — price elasticity of demand</summary>

| Argument | Description |
|---|---|
| `demand` | `bond_id, price, quantity` CSV |
| `--bonds B --quotes Q` | Optional: also chain to yield elasticity |
| `--json` | Machine-readable output |

</details>

<details>
<summary><strong><code>generate</code></strong> — random out-of-sample book</summary>

| Argument | Description |
|---|---|
| `--n N` | Number of bonds (default 10,000) |
| `--seed S` | Seed (default 2026); same seed gives the same book |
| `--out DIR` | Output directory (default `out/stress`) |

</details>

**Make targets**

| Command | What it does |
|---|---|
| `make run` | Tests → price sample quotes → Z-spread/demand → quick benchmark (~20 s) |
| `make test` | 320 tests: unit, edge-case, Hypothesis invariants, QuantLib cross-check |
| `make price` / `make schedule` | Pricing table / cash-flow schedules for `BONDS`, `QUOTES` |
| `make bench` / `make bench-full` | 20k quick / 100k full benchmark (only the full run writes `bench/results.md`) |
| `make stress` | Random unseen book (`N`, `SEED`), priced with the vectorized engine |
| `make check-submission` | Pre-submission gate: placeholders, 800-word limit, benchmark consistency |
| `make docker-build` / `make docker-run` | Build and run the container |

---

## 🧩 Key Design Decisions

1. **Backward generation, anchored to maturity.** Each coupon date is `maturity − k × step`, never `previous − step`. Stepping drifts (31 Aug → 28 Feb → 28 Aug); anchoring keeps month-end bonds on month-ends.
2. **Accrual dates unadjusted, payment dates adjusted, and cash is discounted where it lands.** A weekend roll changes *when* cash moves, so it changes the price (3 cents per 100 on a 5-year 6% bond with weekend coupons). `discount_on=SCHEDULED` gives the old behaviour.
3. **Coupon amount follows the term sheet.** Regular periods pay exactly C/f (`FIXED`), except ACT/360, which pays face × rate × days/360. `coupon_basis=ACCRUAL` forces rate × year fraction (QuantLib's default).
4. **Accrued interest is linear in day-count time within the period.** At the period end it equals the full coupon, so the clean price doesn't jump across coupon dates. This is tested.
5. **The `PricingContext` separates yield-independent work.** Schedules and discount times are built once; the solver's ~5 iterations only redo cheap discounting. Times are the sum of each period's day-count year fraction (QuantLib's rule), not "whole periods + a fraction" — that is what makes month-end 30/360 and every ACT/x convention match QuantLib.
6. **Solver safety.** Price is strictly decreasing in yield, so we bracket the root first, then take Newton steps and fall back to bisection if a step leaves the bracket. It converges for any positive price (tested from 1 to 400) and any starting guess, typically in 3–5 iterations.
7. **Precision.** Sums use `math.fsum` (exactly rounded), discounting uses `log1p`/`exp`, and overflow near y → −f is caught and treated as infinity.
8. **Pure standard-library core.** The scalar engine uses only the standard library. NumPy powers the batch engine, and QuantLib is used only in tests.
9. **Split static from dynamic work.** Term sheets change rarely; yields change every tick. Schedules are built once per settlement date, then the whole book is repriced with array maths — which is why repricing runs at millions of bonds/sec while setup is ~2.8k bonds/sec.
10. **Flat ("ragged") layout, not a padded matrix.** All cash flows of all bonds sit in one array and `np.add.reduceat` sums each bond's slice. A padded 2-D matrix forced every row to 360 columns because of one 30-year monthly bond and was only 2× faster than the scalar loop; the flat layout made it 16×.
11. **Two engines, one truth.** See [above](#-two-engines-one-truth).

---

## 📊 Performance

100,000 synthetic bonds (seed 42, mixed conventions/frequencies/business-day rules, 0.5–30 years; 4.2 million cash flows), Python 3.12.3, NumPy 2.2.1, 1 CPU, Linux x86_64. Full table in [`bench/results.md`](./bench/results.md); reproduce with `make bench-full`. Re-run it on your own machine or in the Docker image before quoting numbers.

| Stage | Bonds/sec | vs scalar |
|---|---:|---:|
| Price from yield, vectorized | **2.4 million** | ×16 |
| Risk (duration, convexity, DV01), vectorized | **1.4 million** | ×20 |
| Yield from price, vectorized | **130,000** | ×10 |
| Setup (schedules), 1 process | 2,800 | one-off per settlement date |

| Single-bond latency | p50 | p99 |
|---|---:|---:|
| Price, prebuilt context | 0.81 µs | 1.7 µs |
| Price, from a never-seen term sheet | 198 µs | 1.7 ms (30-year monthly bonds) |

Accuracy at that speed: the max vectorized-vs-scalar price difference is 5.7e-14, and the max yield round-trip error is 2.2e-14.

**What breaks at 10× scale (1M+ bonds):**

- **Setup is the bottleneck** (pure-Python date maths). It is embarrassingly parallel, so `build_contexts(workers=N)` scales with cores (not measured on a 1-CPU run), and schedules only change when the settlement date does, so they can be cached across a day. A native extension (Rust/Numba) for schedule generation would be the next step.
- **Memory:** about 8 bytes × 4 arrays per cash flow, so 1M bonds × 50 flows ≈ 1.6 GB. `price_book_chunked` bounds this by streaming the book in chunks.
- **Solver lockstep:** the vectorized solver runs all rows together, so one slow-converging bond keeps the loop going (at most ~12 iterations observed). Compacting active rows would help.

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.11+ (pinned to 3.12.8 in Docker) |
| Core engine | Python standard library only (`math.fsum`, `datetime`, `csv`) |
| Batch engine | NumPy 2.2.1 (flat arrays, `np.add.reduceat`) |
| Reference checks | QuantLib 1.36 (tests only), 50-digit decimal arithmetic |
| Testing | pytest 8.3.4, Hypothesis 6.122.3 (derandomized property tests) |
| Packaging | setuptools 75.6.0, `requirements.lock` with SHA-256 hashes |
| Container | Docker, non-root user, hash-locked install |

---

## 📁 Project Structure

```
yubi-challenge-bond-engine/
├── src/bondengine/
│   ├── daycount.py  calendar.py  schedule.py     # conventions and cash-flow dates
│   ├── instrument.py  loader.py  csvio.py        # validated Bond, CSV input
│   ├── pricer.py  solver.py  risk.py             # price, yield, duration/convexity/DV01
│   ├── quotes.py  curve.py  demand.py            # quotes, Z-spread, elasticity of demand
│   ├── batch.py  synthetic.py                    # vectorized engine, random books
│   └── cli.py  __main__.py                       # command line
├── tests/                                        # 17 test modules, 320 tests
├── bench/                                        # benchmark.py, results.md / results.json
├── data/                                         # sample bonds, quotes, curve, demand
├── scripts/                                      # run.sh, check_submission.py, pin_base_image.sh
├── Dockerfile  Makefile  pyproject.toml
├── requirements.lock  requirements-dev.txt
├── README.md  SUBMISSION.md
```

---

## 🛠️ Getting Started

### Prerequisites
- Python 3.11+ (or just Docker)
- `make` (on Windows without `make`, use `sh scripts/run.sh` and `python -m pytest`)

### 1. Install and run

```bash
pip install -r requirements-dev.txt
make run
```

### 2. Price your own data

```bash
python -m bondengine price bonds.csv quotes.csv --engine vectorized
python -m bondengine schedule bonds.csv --bond GSEC-2030
python -m bondengine zspread bonds.csv quotes.csv curve.csv
python -m bondengine demand demand.csv --bonds bonds.csv --quotes quotes.csv
```

### 3. Stress it with an unseen book

```bash
make stress N=100000 SEED=7
```

### 4. Tests and benchmarks

```bash
make test           # 320 tests
make bench-full     # 100k-bond benchmark, writes bench/results.md
```

---

## 🔐 Configuration

`make run` and the Docker image are configured through environment variables.

| Variable | Default | Description |
|---|---|---|
| `BONDS` | `data/sample_bonds.csv` | Bonds CSV to price |
| `QUOTES` | `data/sample_quotes.csv` | Quotes CSV |
| `CURVE` | `data/sample_curve.csv` | Zero curve for the Z-spread step |
| `DEMAND` | `data/sample_demand.csv` | Price/quantity observations for the demand step |
| `ENGINE` | `scalar` | `scalar` (reference) or `vectorized` (fast) |
| `N`, `SEED` | `10000`, `2026` | Size and seed for `make stress` |
| `PY` | `python3` | Python interpreter |

---

## 🗄️ Data Model

```mermaid
erDiagram
    BOND ||--o{ QUOTE : "is quoted by"
    BOND ||--o{ CASHFLOW : generates
    BOND ||--o{ DEMAND_OBS : "observed demand"
    CURVE ||--o{ CURVE_POINT : contains
    QUOTE ||--|| PRICING_RESULT : produces

    BOND {
        string bond_id
        number face_value
        number coupon_rate "decimal"
        int frequency "1 2 4 12"
        date issue_date
        date maturity_date
        string day_count "6 conventions"
        string business_day
        string calendar
    }
    QUOTE {
        string bond_id
        date settlement_date
        number yield "OR"
        number clean_price "exactly one"
    }
    CASHFLOW {
        date accrual_date
        date payment_date "business-day adjusted"
        number amount
        number year_fraction
    }
    CURVE_POINT {
        number tenor_years
        number zero_rate "continuous"
    }
    DEMAND_OBS {
        string bond_id
        number price
        number quantity
    }
    PRICING_RESULT {
        number clean
        number accrued
        number dirty
        number ytm
        number duration
        number convexity
        number dv01
    }
```

---

## 🔁 Reproducibility

- `requirements.lock`: every dependency, including transitive ones, pinned **and SHA-256 hash-locked** for Linux x86_64 and arm64; Docker installs with `--require-hashes --only-binary=:all:`.
- The base image is pinned to an exact Python patch version (`scripts/pin_base_image.sh` adds the immutable digest).
- Hypothesis runs derandomized, benchmarks use fixed seeds, `PYTHONHASHSEED=0`, and the container runs as a non-root user.
- The quick benchmark writes to a git-ignored `out/bench/`, so `make run` never overwrites the committed `bench/results.md`.

---

## ✅ Tests: 320 passing

- **Worked examples:** ISDA ACT/ACT example, hand-calculated accrued interest for 3 conventions, a 50-digit decimal reference price, par bond = 100, zero-coupon closed form.
- **QuantLib cross-check:** 7 unadjusted ICMA/30-360 bonds, plus 11 bonds covering all 6 day counts, month-end, weekend/holiday-adjusted payment dates under all 3 roll rules, stubs, negative yield and a separate yield compounding frequency. Dirty, clean, accrued, both durations, convexity and yield agree to 1e-10 (1e-7 for convexity).
- **Curve and demand:** a flat curve reproduces the yield price exactly at every compounding frequency; Z-spread round trips to 1e-12; the demand fit recovers a planted constant elasticity to 1e-9.
- **Out-of-sample:** random unseen books (3 seeds) priced by both engines; quoted prices are reproduced exactly by the solved yields.
- **CSV robustness:** Excel BOM, CRLF, header case and synonyms are accepted; hostile rows (percent coupons, bad dates, NaN, reversed dates, duplicate columns) fail with `file:line`.
- **Batch vs scalar:** 3,000 synthetic bonds plus random Hypothesis books. Prices, risk and solved yields all agree. Results are bitwise deterministic, independent of book order, chunking or worker count.
- **Hypothesis property tests** on hundreds of random bonds, settlement dates and yields (fixed seed):
  - dirty = clean + accrued
  - price strictly decreases and is convex in yield
  - yield → price → yield round trip within 1e-9
  - analytic duration matches a finite-difference bump
  - pricing and schedules are fully deterministic
  - schedules chain without gaps, only the first period can be a stub, and payment dates are business days
- **Edge cases:** leap years, Feb 29, month-ends, stubs, holidays after weekends, negative yields, extreme prices, impossible yields, invalid input.

---

## ⚠️ Known Limitations

- Only short *front* stubs are supported; long stubs and back stubs are not.
- No ex-coupon / record-date handling (for example India's 15-day record date): a buyer settling just before a coupon date is treated as receiving it.
- ACT/ACT-ICMA with adjusted payment dates is not QuantLib-verified (QuantLib's ISMA counter rejects payment dates past the reference period); it uses a linear day ratio.
- The sample zero curve and demand data are illustrative, not market data. The sample book mixes INR, USD and EUR-style bonds against one curve, so the USD/EUR names show large negative Z-spreads by construction.
- `INDIA_SAMPLE` is an illustrative holiday list, not the official RBI/NSE calendar.
- Fixed-rate bullet bonds only: no floaters, callables or amortising bonds.
- Under 30/360, settling on the 30th with the final payment on the 31st leaves zero days to discount, so the yield is mathematically undefined. The solver reports this explicitly.

---

## ☁️ Deployment

This is a **command-line engine shipped as a Docker image**, not a long-running web service.

```bash
docker build -t yubi-bond-engine .
docker run --rm yubi-bond-engine
```

The container runs the tests, prices the sample data and exits. Mount your own files to evaluate other data (see [Run it](#-run-it-one-command)). To run it as a hosted service, add a small HTTP layer on top of `bondengine.cli`'s functions and start that from the Dockerfile's `CMD`.
