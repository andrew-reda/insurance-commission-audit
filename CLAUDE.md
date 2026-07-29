# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A standalone commission-audit toolkit for an insurance agency (Medicare Advantage / MAPD-type plans). It checks whether agents were paid commissions within an expected min/max range per carrier and flags underpaid or out-of-range policies. There is no package manager, test suite, or build step — just flat pandas scripts run directly against CSV files in this folder.

## Running the audit

```
py audit_2026.py   # audits current-year effective policies against grid_2026.csv
py audit_2025.py   # audits prior-year effective policies against grid_2025.csv
```

Requires `pandas` and `numpy` (confirmed installed: pandas 2.3.1, numpy 2.3.2). Use the `py` launcher, not `python` (bare `python` is not on PATH in this environment).

Each script reads `running_statement.csv`, `grid_<year>.csv`, and `roster.csv` from the working directory and writes `audit_output.csv` (flagged policies) and `unmatched_carriers.csv` (carriers present in the statement but missing from the grid) back into the same directory, overwriting prior output.

## Architecture / data flow

The two `audit_*.py` scripts are near-duplicates (differ only in which grid file/year they filter to) — when fixing a bug or changing logic in one, mirror the change in the other unless the fix is year-specific.

Pipeline, in order:

1. **Load** `running_statement.csv` (raw commission ledger — one row per payment/chargeback: Agent, Carrier, Policy Holder, Amount, Post/Pay Out/Effective/Term dates, Agency, Pay Type, Notes), `grid_<year>.csv` (per-carrier commission rules: `street_loa_diff` plus min/max admin fees, each with a boolean "prorated" flag), and `roster.csv` (Agent → Contract type, e.g. "Street" vs "LOA").
2. **Clean**: parse dates, coerce Amount/grid fee columns to numeric, standardize known misspelled agent names and carrier name variants (hardcoded `.str.contains` substitutions near the top of the script — extend this list if new spelling variants show up in the statement), title-case names.
3. **Feature engineering**: `has_chargeback` (Amount < 0), `has_ignored` (Notes match certain keywords), and per-(Agent, Policy Holder) consistency flags for carrier/effective date/policy number.
4. **Filter** to LHG/URH agency rows, non-renewal (`REN`) pay types, and effective dates in the target year; drop "Supp" (supplement) carrier rows before carrier-name standardization runs.
5. **Merge** with `grid` (on Carrier) and `roster` (on Agent) — both inner joins, so unmatched carriers/agents silently drop out here (which is why unmatched carriers/agents are reported/exported *before* the merge). Then filter to LOA-contract agents only.
6. **Aggregate**: group by (Agent, Policy Holder, Carrier), sum Amount, take min Effective Date, OR the chargeback/ignored flags.
7. **Proration**: `prorate_fraction` is based on effective month (full year back from that month); applied to `street_loa_diff` and admin fees only where the grid's corresponding `*_prorated` flag is true, via `apply_proration`.
8. **Accept range & status**: `min_accept`/`max_accept` = prorated diff + prorated min/max admin fee; `get_status` classifies each row as `Good`, `Between min & max`, or `Less than min` by comparing `Amount` against that range. `min_missing`/`max_missing` are the shortfall amounts, with negative `min_missing` zeroed out (per the known constraint in `READ ME.txt`: min missing should never be negative).
9. **Output**: drop non-`Good`/zero-amount rows, reorder and rename columns for readability (renamed columns get `\n` in the header for Excel wrapping), round numerics to 2 decimals (to avoid Excel's ~15-significant-digit text fallback), sort by `min_missing` descending, export to `audit_output.csv`. Prints total tested policy count and counts by status to stdout.

## Known issue tracking

`READ ME.txt` records outstanding correctness notes (currently: min missing must never be negative). Check it before/after modifying the min/max acceptable-range logic, and update it if you fix or add a note.
