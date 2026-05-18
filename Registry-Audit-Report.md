# Phase 1 — Complete registry-driven data audit

**Generated:** 2026-05-18 18:44 UTC  
**Data directory:** `backend/oeps/data/tables/`  
**Registry directory:** `backend/oeps/registry/variables/`  

---

## Table of contents

1. [Purpose](#purpose)
2. [How this audit was performed](#how-this-audit-was-performed)
3. [Semantic classification rules](#semantic-classification-rules)
4. [Quality assurance rules by semantic kind](#quality-assurance-rules-by-semantic-kind)
5. [Roll-up consistency check](#roll-up-consistency-check)
6. [Scope and limitations](#scope-and-limitations)
7. [Executive summary](#executive-summary)
8. [Recommended removal (FAIL only)](#recommended-removal-fail-only)
9. [Complete column inventory by table source](#complete-column-inventory-by-table-source)
10. [Detailed audit results by table source](#detailed-audit-results-by-table-source)

---

## Purpose

This report documents a **Phase 1** review of OEPS **county**, **state**, and **tract** table CSV files. The goal is to identify columns whose stored values are inconsistent with their **registry definitions** (title, description, and type), especially access and tract-aggregation metrics.

This audit does **not** use the variable list from GitHub issue #239. Instead, each column is evaluated using metadata from `backend/oeps/registry/variables/<name>.json` when that file exists.

---

## How this audit was performed

### Step 1 — Enumerate table sources

Every file matching `county-*.csv`, `state-*.csv`, and `tract-*.csv` under `backend/oeps/data/tables/` was included. **Geo ID columns** (`HEROP_ID`, and `FIPS` or `ZCTA5` where present) are listed in the inventory but are **not** run through numeric QA.

### Step 2 — Load registry definitions

All `*.json` files in `backend/oeps/registry/variables/` were loaded. For each variable, the audit recorded: `name`, `title`, `description`, `type`, `metadata`, and `table_sources`.

### Step 3 — Classify semantic kind (per registry text)

Each registered variable was assigned one semantic **kind** using rules in [Semantic classification rules](#semantic-classification-rules). Classification uses **registry title and description first**; variable name patterns are used only when the registry text is ambiguous.

### Step 4 — Compute column statistics

For each numeric column on each table, the audit computed:

- non-null count, null count
- minimum, median, maximum
- for percent kinds: count of values **> 100**
- example row at maximum value (`FIPS`, `HEROP_ID` when available)

### Step 5 — Apply QA rules

Rules depend on the semantic kind; see [Quality assurance rules](#quality-assurance-rules-by-semantic-kind). Each column received a status: **PASS**, **WARN**, **FAIL**, **EMPTY**, or **SKIP**.

### Step 6 — Roll-up check (county and state only)

For percent variables whose names pair with a tract-count column (e.g. `BupTmDrP` with `BupCtTmDr`), rows were compared to `100 × count / TotTracts` when `TotTracts` exists on the same table. See [Roll-up consistency check](#roll-up-consistency-check).


---

## Semantic classification rules

| Kind | Detection (registry `title` + `description`, then name) |
| --- | --- |
| `percent` | `%` appears in **title**, or “percent” / “% tract” in title+description |
| `tract_count` | “count” / “number of tract” and `CtTm` / `Cnt` in name |
| `tract_total` | total tract count wording (e.g. `TotTracts`) |
| `time_minutes` | “time” and minutes in text |
| `distance_miles` | “distance” and miles in text |
| `count` | other count fields |
| `integer` | registry `type` = integer, no stronger rule |
| `other` | no rule matched |
| `unregistered` | column on CSV but no `variables/<name>.json` |

---

## Quality assurance rules by semantic kind

| Kind | FAIL | WARN | PASS |
| --- | --- | --- | --- |
| `percent` | Any value **> 100**; any negative | All values in (0, 1] while title implies percent 0–100 | Values in [0, 100] (or all null) |
| `tract_count` | Negative; value **> `TotTracts`** on same row (county/state) | Max > 500,000 | Otherwise |
| `tract_total` | Negative | — | Non-negative |
| `time_minutes` | Negative | Max > 1,440 minutes (24 h) | Otherwise |
| `distance_miles` | Negative | Max > 500 miles | Otherwise |
| `count` / `integer` | Negative | Very large max | Otherwise |
| `other` / `unregistered` | Negative only | — | No FAIL unless negative |

---

## Roll-up consistency check

On **county** and **state** tables only, when all three exist on the same row:

- percent column `P` (kind = `percent`)
- tract count column `C` (paired name, e.g. `BupCtTmDr` for `BupTmDrP`)
- `TotTracts`

Expected: `P ≈ 100 × C / TotTracts` (using 0–100 scale; if `P` is stored as 0–1, multiply by 100 first).

**FAIL** if both:

- absolute difference **> 5** percentage points, and
- relative difference **> 25%** of expected

Pairing uses suffix mapping: `TmDrP`↔`CtTmDr`, `TmDrP2`↔`CtTmDr2`, `TmBkP`↔`CtTmBk`, etc.

---

## Scope and limitations

- Columns **without** a registry JSON file are listed in the inventory but receive only generic checks (e.g. negative values).
- The audit does **not** re-run the upstream GIS / aggregation pipeline; it only inspects published CSVs.
- **WARN** (e.g. 0–1 scale on a 2020 percent field) does not automatically mean removal.
- **FAIL** columns are candidates for Phase 2 removal or regeneration; human review is still advised.

---

## Executive summary

| Metric | Value |
| --- | ---: |
| Table sources scanned | 50 |
| Total data columns audited (excl. HEROP_ID/FIPS/ZCTA5) | 1879 |
| **FAIL** | 85 |
| **WARN** | 140 |
| **PASS** | 1580 |
| **EMPTY** | 74 |
| **SKIP** | 0 |

### FAIL counts by table (top 15)

| Table source | FAIL columns |
| --- | ---: |
| `county-2025` | 27 |
| `county-2018` | 6 |
| `state-2018` | 6 |
| `tract-1990` | 5 |
| `tract-2000` | 5 |
| `tract-2018` | 4 |
| `tract-sdoh-2014` | 4 |
| `county-2000` | 3 |
| `tract-1980` | 3 |
| `tract-2023` | 3 |
| `county-1980` | 2 |
| `county-1990` | 2 |
| `county-2023` | 2 |
| `state-1980` | 2 |
| `state-1990` | 2 |

---

## Recommended removal (FAIL only)

Columns that **failed** automated QA (not a policy list from any GitHub issue).

### `county-1980` (2 columns)

```text
Age15_44, Ovr65
```
**Recommended:** Remove and re-calculate. Liking an estimate not a percentage. Need to establish issue for Age15_44 and Ovr65 across multiple time periods.

### `county-1990` (2 columns)

```text
Age15_44, Ovr65
```
**Recommended:** Remove and re-calculate. Liking an estimate not a percentage. Need to establish issue for Age15_44 and Ovr65 across multiple time periods.

### `county-2000` (3 columns)

```text
Age15_44, DisbP, Ovr65
```
**Recommended:** Remove and re-calculate. Liking an estimate not a percentage. Need to establish issue for Age15_44 and Ovr65 across multiple time periods.

### `county-2010` (1 columns)

```text
Age15_44
```
**Recommended:** Remove and re-calculate. Liking an estimate not a percentage. Need to establish issue for Age15_44 and Ovr65 across multiple time periods.

### `county-2018` (6 columns)

```text
Age15_44, EssnWrkE, OtherE, Ovr65, TotUnits, TotWrkE
```
**Recommended:** Remove and re-calculate. Likely an estimate not a percentage. Need to establish issue for Age15_44 and Ovr65 across multiple time periods. Need to resolve remaining measures as a separate issue. Inspect if TotUnits is okay (should be a large number).

### `county-2020` (1 columns)

```text
RentalP
```
**Recommended:** Remove and re-calculate. Need to resolve remaining measures as a separate issue.

### `county-2023` (2 columns)

```text
Ovr65, RentalP
```
**Recommended:** Remove and re-calculate. Likely an estimate not a percentage. Need to establish issue for Age15_44 and Ovr65 across multiple time periods. Need to resolve remaining measures as a separate issue.

### `county-2025` (27 columns)

```text
BupCtTmBk, BupCtTmDr, BupCtTmWk, BupTmBkP, BupTmDrP, BupTmWkP, MetCtTmBk, MetCtTmDr, MetCtTmWk, MetTmBkP, MetTmDrP, MetTmWkP, NaltCtTmBk, NaltCtTmDr, NaltCtTmWk, NaltTmBkP, NaltTmDrP, NaltTmWkP, OtpTmDrP, TlBupCtTmBk30, TlBupCtTmDr30, TlBupCtTmDr60, TlBupCtTmWk30, TlBupTmBk30P, TlBupTmDr30P, TlBupTmDr60P, TlBupTmWk30P
```
**Recommended:** Remove and re-calculate. Currently set up as 2 separate issues: [#371](https://github.com/healthyregions/oeps/issues/371) & [#372](https://github.com/healthyregions/oeps/issues/372).

### `state-1980` (2 columns)

```text
Age15_44, Ovr65
```
**Recommended:** Remove and re-calculate. Likely an estimate not a percentage. Need to establish issue for Age15_44 and Ovr65 across multiple time periods.

### `state-1990` (2 columns)

```text
Age15_44, Ovr65
```
**Recommended:** Remove and re-calculate. Likely an estimate not a percentage. Need to establish issue for Age15_44 and Ovr65 across multiple time periods.

### `state-2000` (2 columns)

```text
Age15_44, Ovr65
```
**Recommended:** Remove and re-calculate. Likely an estimate not a percentage. Need to establish issue for Age15_44 and Ovr65 across multiple time periods.

### `state-2010` (1 columns)

```text
Age15_44
```
**Recommended:** Remove and re-calculate. Likely an estimate not a percentage. Need to establish issue for Age15_44 and Ovr65 across multiple time periods.

### `state-2018` (6 columns)

```text
Age15_44, EssnWrkE, OtherE, Ovr65, TotUnits, TotWrkE
```
**Recommended:** Remove and re-calculate. Likely an estimate not a percentage. Need to establish issue for Age15_44 and Ovr65 across multiple time periods. Need to resolve remaining measures as a separate issue.

### `state-2022` (1 columns)

```text
AvFlHcvD
```
**Recommended:** Inspect

### `state-2023` (1 columns)

```text
Ovr65
```
**Recommended:** Inspect

### `tract-1980` (3 columns)

```text
Age15_44, ChildrenP, Ovr65
```

**Recommended:** Remove and re-calculate. Likely an estimate not a percentage. Need to establish issue for Age15_44 and Ovr65 across multiple time periods. Need to resolve remaining measures as a separate issue.

### `tract-1990` (5 columns)

```text
Age15_44, ChildrenP, EduNoHsP, OtherP, Ovr65
```

**Recommended:** Remove and re-calculate. Likely an estimate not a percentage. Need to establish issue for Age15_44 and Ovr65 across multiple time periods. Need to resolve remaining measures as a separate issue.

### `tract-2000` (5 columns)

```text
Age15_44, ChildrenP, DisbP, OtherP, Ovr65
```
**Recommended:** Remove and re-calculate. Likely an estimate not a percentage. Need to establish issue for Age15_44 and Ovr65 across multiple time periods. Need to resolve remaining measures as a separate issue.

### `tract-2010` (1 columns)

```text
Age15_44
```

**Recommended:** Remove and re-calculate. Likely an estimate not a percentage. Need to establish issue for Age15_44 and Ovr65 across multiple time periods. 

### `tract-2018` (4 columns)

```text
Age15_44, Ndvi, Ovr65, SocCapInd
```
**Recommended:** Remove and re-calculate. Likely an estimate not a percentage. Need to establish issue for Age15_44 and Ovr65 across multiple time periods. Inspect NDVI and SocCapInd: may be okay if they have negative values.

### `tract-2020` (1 columns)

```text
RentalP
```
**Recommended:** Inspect.

### `tract-2023` (3 columns)

```text
Ovr65, RentalP, SocCapInd
```
**Recommended:** Remove and re-calculate. Likely an estimate not a percentage. Need to establish issue for Age15_44 and Ovr65 across multiple time periods. Inspect NDVI and SocCapInd: may be okay if they have negative values.

### `tract-sdoh-2014` (4 columns)

```text
LimMobInd, MicaInd, SocEcAdvIn, UrbCoreInd
```

**Recommended:** This one is fine, no change. These measures have negative values..
---

## Complete column inventory by table source

For each table: **all column names** in file order, column index, whether a registry definition exists, and quick audit status for data columns.

### `county-1980`

- **File:** `backend/oeps/data/tables/county-1980.csv`
- **Rows:** 3143
- **Columns:** 40

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `TotPop` | Yes | WARN |
| 4 | `TotUnits` | Yes | WARN |
| 5 | `Age15_44` | Yes | FAIL |
| 6 | `Ovr65P` | Yes | PASS |
| 7 | `WhiteP` | Yes | PASS |
| 8 | `BlackP` | Yes | PASS |
| 9 | `HispP` | Yes | PASS |
| 10 | `AmIndP` | Yes | PASS |
| 11 | `AsianP` | Yes | PASS |
| 12 | `PacIsP` | Yes | PASS |
| 13 | `OtherP` | Yes | PASS |
| 14 | `PovP` | Yes | PASS |
| 15 | `UnempP` | Yes | PASS |
| 16 | `VacantP` | Yes | PASS |
| 17 | `Ovr16P` | Yes | PASS |
| 18 | `Ovr18P` | Yes | PASS |
| 19 | `Ovr21P` | Yes | PASS |
| 20 | `Age15_44P` | Yes | PASS |
| 21 | `WhiteE` | Yes | PASS |
| 22 | `BlackE` | Yes | PASS |
| 23 | `MaleP` | Yes | PASS |
| 24 | `FemP` | Yes | PASS |
| 25 | `SRatio` | Yes | PASS |
| 26 | `SRatio18` | Yes | PASS |
| 27 | `SRatio65` | Yes | PASS |
| 28 | `HisE` | Yes | PASS |
| 29 | `HisP` | Yes | PASS |
| 30 | `AmIndE` | Yes | PASS |
| 31 | `AsianE` | Yes | PASS |
| 32 | `PacIsE` | Yes | PASS |
| 33 | `EduHsP` | Yes | PASS |
| 34 | `EduNoHsP` | Yes | PASS |
| 35 | `SomeCollegeP` | Yes | PASS |
| 36 | `ChildrenP` | Yes | PASS |
| 37 | `Ovr16` | Yes | PASS |
| 38 | `Ovr18` | Yes | PASS |
| 39 | `Ovr21` | Yes | PASS |
| 40 | `Ovr65` | Yes | FAIL |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, TotPop, TotUnits, Age15_44, Ovr65P, WhiteP, BlackP, HispP, AmIndP, AsianP, PacIsP, OtherP, PovP, UnempP, VacantP, Ovr16P, Ovr18P, Ovr21P, Age15_44P, WhiteE, BlackE, MaleP, FemP, SRatio, SRatio18, SRatio65, HisE, HisP, AmIndE, AsianE, PacIsE, EduHsP, EduNoHsP, SomeCollegeP, ChildrenP, Ovr16, Ovr18, Ovr21, Ovr65
```

---

### `county-1990`

- **File:** `backend/oeps/data/tables/county-1990.csv`
- **Rows:** 3143
- **Columns:** 42

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `TotPop` | Yes | WARN |
| 4 | `TotUnits` | Yes | WARN |
| 5 | `Age15_44` | Yes | FAIL |
| 6 | `Ovr65P` | Yes | PASS |
| 7 | `WhiteP` | Yes | PASS |
| 8 | `BlackP` | Yes | PASS |
| 9 | `HispP` | Yes | PASS |
| 10 | `AmIndP` | Yes | PASS |
| 11 | `AsianP` | Yes | PASS |
| 12 | `PacIsP` | Yes | PASS |
| 13 | `OtherP` | Yes | PASS |
| 14 | `PovP` | Yes | PASS |
| 15 | `UnempP` | Yes | PASS |
| 16 | `VacantP` | Yes | PASS |
| 17 | `Ovr16P` | Yes | PASS |
| 18 | `Ovr18P` | Yes | PASS |
| 19 | `Ovr21P` | Yes | PASS |
| 20 | `Age15_44P` | Yes | PASS |
| 21 | `WhiteE` | Yes | PASS |
| 22 | `BlackE` | Yes | PASS |
| 23 | `MaleP` | Yes | PASS |
| 24 | `FemP` | Yes | PASS |
| 25 | `SRatio` | Yes | PASS |
| 26 | `SRatio18` | Yes | PASS |
| 27 | `SRatio65` | Yes | PASS |
| 28 | `HisE` | Yes | PASS |
| 29 | `HisP` | Yes | PASS |
| 30 | `AmIndE` | Yes | PASS |
| 31 | `AsianE` | Yes | PASS |
| 32 | `PacIsE` | Yes | PASS |
| 33 | `EduHsP` | Yes | PASS |
| 34 | `EduNoHsP` | Yes | PASS |
| 35 | `BachelorsP` | Yes | PASS |
| 36 | `GradSclP` | Yes | PASS |
| 37 | `SomeCollegeP` | Yes | PASS |
| 38 | `ChildrenP` | Yes | PASS |
| 39 | `Ovr16` | Yes | PASS |
| 40 | `Ovr18` | Yes | PASS |
| 41 | `Ovr21` | Yes | PASS |
| 42 | `Ovr65` | Yes | FAIL |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, TotPop, TotUnits, Age15_44, Ovr65P, WhiteP, BlackP, HispP, AmIndP, AsianP, PacIsP, OtherP, PovP, UnempP, VacantP, Ovr16P, Ovr18P, Ovr21P, Age15_44P, WhiteE, BlackE, MaleP, FemP, SRatio, SRatio18, SRatio65, HisE, HisP, AmIndE, AsianE, PacIsE, EduHsP, EduNoHsP, BachelorsP, GradSclP, SomeCollegeP, ChildrenP, Ovr16, Ovr18, Ovr21, Ovr65
```

---

### `county-2000`

- **File:** `backend/oeps/data/tables/county-2000.csv`
- **Rows:** 3140
- **Columns:** 44

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `DmyBlckBlt` | Yes | PASS |
| 4 | `TotPop` | Yes | WARN |
| 5 | `TotUnits` | Yes | WARN |
| 6 | `Age15_44` | Yes | FAIL |
| 7 | `Ovr65P` | Yes | PASS |
| 8 | `WhiteP` | Yes | PASS |
| 9 | `BlackP` | Yes | PASS |
| 10 | `HispP` | Yes | PASS |
| 11 | `AmIndP` | Yes | PASS |
| 12 | `AsianP` | Yes | PASS |
| 13 | `PacIsP` | Yes | PASS |
| 14 | `OtherP` | Yes | PASS |
| 15 | `DisbP` | Yes | FAIL |
| 16 | `PovP` | Yes | PASS |
| 17 | `UnempP` | Yes | PASS |
| 18 | `VacantP` | Yes | PASS |
| 19 | `Ovr16P` | Yes | PASS |
| 20 | `Ovr18P` | Yes | PASS |
| 21 | `Ovr21P` | Yes | PASS |
| 22 | `Age15_44P` | Yes | PASS |
| 23 | `WhiteE` | Yes | PASS |
| 24 | `BlackE` | Yes | PASS |
| 25 | `MaleP` | Yes | PASS |
| 26 | `FemP` | Yes | PASS |
| 27 | `SRatio` | Yes | PASS |
| 28 | `SRatio18` | Yes | PASS |
| 29 | `SRatio65` | Yes | PASS |
| 30 | `HisE` | Yes | PASS |
| 31 | `HisP` | Yes | PASS |
| 32 | `AmIndE` | Yes | PASS |
| 33 | `AsianE` | Yes | PASS |
| 34 | `PacIsE` | Yes | PASS |
| 35 | `EduHsP` | Yes | PASS |
| 36 | `EduNoHsP` | Yes | PASS |
| 37 | `BachelorsP` | Yes | PASS |
| 38 | `GradSclP` | Yes | PASS |
| 39 | `SomeCollegeP` | Yes | PASS |
| 40 | `ChildrenP` | Yes | PASS |
| 41 | `Ovr16` | Yes | PASS |
| 42 | `Ovr18` | Yes | PASS |
| 43 | `Ovr21` | Yes | PASS |
| 44 | `Ovr65` | Yes | FAIL |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, DmyBlckBlt, TotPop, TotUnits, Age15_44, Ovr65P, WhiteP, BlackP, HispP, AmIndP, AsianP, PacIsP, OtherP, DisbP, PovP, UnempP, VacantP, Ovr16P, Ovr18P, Ovr21P, Age15_44P, WhiteE, BlackE, MaleP, FemP, SRatio, SRatio18, SRatio65, HisE, HisP, AmIndE, AsianE, PacIsE, EduHsP, EduNoHsP, BachelorsP, GradSclP, SomeCollegeP, ChildrenP, Ovr16, Ovr18, Ovr21, Ovr65
```

---

### `county-2010`

- **File:** `backend/oeps/data/tables/county-2010.csv`
- **Rows:** 3140
- **Columns:** 46

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `TotPop` | Yes | WARN |
| 4 | `TotVetPop` | Yes | PASS |
| 5 | `TotUnits` | Yes | WARN |
| 6 | `WhiteP` | Yes | PASS |
| 7 | `BlackP` | Yes | PASS |
| 8 | `AmIndP` | Yes | PASS |
| 9 | `AsianP` | Yes | PASS |
| 10 | `PacIsP` | Yes | PASS |
| 11 | `OtherP` | Yes | PASS |
| 12 | `HispP` | Yes | PASS |
| 13 | `Ovr65P` | Yes | PASS |
| 14 | `Age15_44` | Yes | FAIL |
| 15 | `DisbP` | Yes | PASS |
| 16 | `VetP` | Yes | PASS |
| 17 | `UnempP` | Yes | PASS |
| 18 | `PovP` | Yes | PASS |
| 19 | `MedInc` | Yes | PASS |
| 20 | `PciE` | Yes | PASS |
| 21 | `GiniCoeff` | Yes | PASS |
| 22 | `VacantP` | Yes | PASS |
| 23 | `SomeCollegeP` | Yes | PASS |
| 24 | `EduNoHsP` | Yes | PASS |
| 25 | `EduHsP` | Yes | PASS |
| 26 | `BachelorsP` | Yes | PASS |
| 27 | `GradSclP` | Yes | PASS |
| 28 | `Ovr16P` | Yes | PASS |
| 29 | `Ovr18P` | Yes | PASS |
| 30 | `Ovr21P` | Yes | PASS |
| 31 | `SRatio` | Yes | PASS |
| 32 | `SRatio18` | Yes | PASS |
| 33 | `SRatio65` | Yes | PASS |
| 34 | `FemP` | Yes | PASS |
| 35 | `MaleP` | Yes | PASS |
| 36 | `WhiteE` | Yes | PASS |
| 37 | `BlackE` | Yes | PASS |
| 38 | `AmIndE` | Yes | PASS |
| 39 | `AsianE` | Yes | PASS |
| 40 | `PacIsE` | Yes | PASS |
| 41 | `OtherE` | Yes | WARN |
| 42 | `TwoRaceP` | Yes | PASS |
| 43 | `TwoRaceE` | Yes | PASS |
| 44 | `HisE` | Yes | PASS |
| 45 | `ChildrenP` | Yes | PASS |
| 46 | `Age15_44P` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, TotPop, TotVetPop, TotUnits, WhiteP, BlackP, AmIndP, AsianP, PacIsP, OtherP, HispP, Ovr65P, Age15_44, DisbP, VetP, UnempP, PovP, MedInc, PciE, GiniCoeff, VacantP, SomeCollegeP, EduNoHsP, EduHsP, BachelorsP, GradSclP, Ovr16P, Ovr18P, Ovr21P, SRatio, SRatio18, SRatio65, FemP, MaleP, WhiteE, BlackE, AmIndE, AsianE, PacIsE, OtherE, TwoRaceP, TwoRaceE, HisE, ChildrenP, Age15_44P
```

---

### `county-2014`

- **File:** `backend/oeps/data/tables/county-2014.csv`
- **Rows:** 3142
- **Columns:** 3

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `OdMortRt` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, OdMortRt
```

---

### `county-2015`

- **File:** `backend/oeps/data/tables/county-2015.csv`
- **Rows:** 3142
- **Columns:** 4

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `DmySgrg` | Yes | PASS |
| 4 | `OdMortRt` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, DmySgrg, OdMortRt
```

---

### `county-2016`

- **File:** `backend/oeps/data/tables/county-2016.csv`
- **Rows:** 3142
- **Columns:** 7

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `TtlPrPpr` | Yes | PASS |
| 4 | `TtlPrAPpr` | Yes | PASS |
| 5 | `TtlPrPp` | Yes | PASS |
| 6 | `TtlPrAPp` | Yes | PASS |
| 7 | `OdMortRt` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, TtlPrPpr, TtlPrAPpr, TtlPrPp, TtlPrAPp, OdMortRt
```

---

### `county-2017`

- **File:** `backend/oeps/data/tables/county-2017.csv`
- **Rows:** 3142
- **Columns:** 10

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `PrcNtvRsrv` | Yes | WARN |
| 4 | `TtlJlPpr` | Yes | PASS |
| 5 | `TtlJlAdmr` | Yes | PASS |
| 6 | `TtlJlPrtr` | Yes | PASS |
| 7 | `TtlJlPp` | Yes | PASS |
| 8 | `TtlJlAdm` | Yes | PASS |
| 9 | `TtlJlPrt` | Yes | PASS |
| 10 | `OdMortRt` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, PrcNtvRsrv, TtlJlPpr, TtlJlAdmr, TtlJlPrtr, TtlJlPp, TtlJlAdm, TtlJlPrt, OdMortRt
```

---

### `county-2018`

- **File:** `backend/oeps/data/tables/county-2018.csv`
- **Rows:** 3140
- **Columns:** 91

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `TotTracts` | Yes | PASS |
| 4 | `AreaSqMi` | Yes | PASS |
| 5 | `TotPop` | Yes | WARN |
| 6 | `Age15_44` | Yes | FAIL |
| 7 | `Ovr65P` | Yes | PASS |
| 8 | `TotPopHh` | Yes | WARN |
| 9 | `NonRelFhhP` | Yes | PASS |
| 10 | `NonRelNfhhP` | Yes | PASS |
| 11 | `DisbP` | Yes | PASS |
| 12 | `WhiteP` | Yes | PASS |
| 13 | `BlackP` | Yes | PASS |
| 14 | `HispP` | Yes | PASS |
| 15 | `AmIndP` | Yes | PASS |
| 16 | `AsianP` | Yes | PASS |
| 17 | `PacIsP` | Yes | PASS |
| 18 | `OtherP` | Yes | PASS |
| 19 | `DsmBlk` | Yes | PASS |
| 20 | `IntrBlkWht` | Yes | PASS |
| 21 | `IsoBlk` | Yes | PASS |
| 22 | `DsmHsp` | Yes | PASS |
| 23 | `IntrHspWht` | Yes | PASS |
| 24 | `IsoHsp` | Yes | PASS |
| 25 | `DsmAs` | Yes | PASS |
| 26 | `IntrAsWht` | Yes | PASS |
| 27 | `IsoAs` | Yes | PASS |
| 28 | `TotVetPop` | Yes | PASS |
| 29 | `VetP` | Yes | PASS |
| 30 | `AlcTot` | Yes | PASS |
| 31 | `AlcDens` | Yes | PASS |
| 32 | `AlcPerCap` | Yes | PASS |
| 33 | `TotUnits` | Yes | FAIL |
| 34 | `VacantP` | Yes | PASS |
| 35 | `MobileP` | Yes | PASS |
| 36 | `LngTermP` | Yes | PASS |
| 37 | `RentalP` | Yes | PASS |
| 38 | `UnitDens` | Yes | PASS |
| 39 | `Ndvi` | Yes | PASS |
| 40 | `PovP` | Yes | PASS |
| 41 | `UnempP` | Yes | PASS |
| 42 | `MedInc` | Yes | PASS |
| 43 | `PciE` | Yes | PASS |
| 44 | `ForDqP` | Yes | PASS |
| 45 | `ForDqTot` | Yes | PASS |
| 46 | `GiniCoeff` | Yes | PASS |
| 47 | `TotWrkE` | Yes | FAIL |
| 48 | `HghRskP` | Yes | PASS |
| 49 | `HltCrP` | Yes | PASS |
| 50 | `RetailP` | Yes | PASS |
| 51 | `EssnWrkE` | Yes | FAIL |
| 52 | `EssnWrkP` | Yes | PASS |
| 53 | `OdMortRt` | Yes | PASS |
| 54 | `SviTh1` | Yes | PASS |
| 55 | `SviTh2` | Yes | PASS |
| 56 | `SviTh3` | Yes | PASS |
| 57 | `SviTh4` | Yes | PASS |
| 58 | `SviSmryRnk` | Yes | PASS |
| 59 | `MaleP` | Yes | PASS |
| 60 | `FemP` | Yes | PASS |
| 61 | `Ovr16P` | Yes | PASS |
| 62 | `Ovr18P` | Yes | PASS |
| 63 | `Ovr21P` | Yes | PASS |
| 64 | `SRatio` | Yes | PASS |
| 65 | `SRatio18` | Yes | PASS |
| 66 | `SRatio65` | Yes | PASS |
| 67 | `WhiteE` | Yes | PASS |
| 68 | `AsianE` | Yes | PASS |
| 69 | `PacIsE` | Yes | PASS |
| 70 | `HisE` | Yes | PASS |
| 71 | `AmIndE` | Yes | PASS |
| 72 | `TwoRaceE` | Yes | PASS |
| 73 | `OtherE` | Yes | FAIL |
| 74 | `SomeCollegeP` | Yes | PASS |
| 75 | `EduNoHsP` | Yes | PASS |
| 76 | `EduHsP` | Yes | PASS |
| 77 | `BachelorsP` | Yes | PASS |
| 78 | `GradSclP` | Yes | PASS |
| 79 | `ChildrenP` | Yes | WARN |
| 80 | `Ovr16` | Yes | PASS |
| 81 | `Ovr18` | Yes | PASS |
| 82 | `Ovr21` | Yes | PASS |
| 83 | `Ovr65` | Yes | FAIL |
| 84 | `Age15_44P` | Yes | PASS |
| 85 | `BlackE` | Yes | PASS |
| 86 | `EngProf` | Yes | PASS |
| 87 | `RcaUrbanP` | Yes | WARN |
| 88 | `RcaSubrbP` | Yes | WARN |
| 89 | `RcaRuralP` | Yes | WARN |
| 90 | `CenFlags` | Yes | PASS |
| 91 | `RspRt` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, TotTracts, AreaSqMi, TotPop, Age15_44, Ovr65P, TotPopHh, NonRelFhhP, NonRelNfhhP, DisbP, WhiteP, BlackP, HispP, AmIndP, AsianP, PacIsP, OtherP, DsmBlk, IntrBlkWht, IsoBlk, DsmHsp, IntrHspWht, IsoHsp, DsmAs, IntrAsWht, IsoAs, TotVetPop, VetP, AlcTot, AlcDens, AlcPerCap, TotUnits, VacantP, MobileP, LngTermP, RentalP, UnitDens, Ndvi, PovP, UnempP, MedInc, PciE, ForDqP, ForDqTot, GiniCoeff, TotWrkE, HghRskP, HltCrP, RetailP, EssnWrkE, EssnWrkP, OdMortRt, SviTh1, SviTh2, SviTh3, SviTh4, SviSmryRnk, MaleP, FemP, Ovr16P, Ovr18P, Ovr21P, SRatio, SRatio18, SRatio65, WhiteE, AsianE, PacIsE, HisE, AmIndE, TwoRaceE, OtherE, SomeCollegeP, EduNoHsP, EduHsP, BachelorsP, GradSclP, ChildrenP, Ovr16, Ovr18, Ovr21, Ovr65, Age15_44P, BlackE, EngProf, RcaUrbanP, RcaSubrbP, RcaRuralP, CenFlags, RspRt
```

---

### `county-2019`

- **File:** `backend/oeps/data/tables/county-2019.csv`
- **Rows:** 3142
- **Columns:** 11

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `RxCtTmDr` | Yes | PASS |
| 4 | `RxAvTmDr` | Yes | WARN |
| 5 | `RxTmDrP` | Yes | WARN |
| 6 | `NoIntP` | Yes | PASS |
| 7 | `OdMortRt` | Yes | PASS |
| 8 | `TtlPrPpr` | Yes | PASS |
| 9 | `TtlPrAPpr` | Yes | PASS |
| 10 | `TtlPrPp` | Yes | PASS |
| 11 | `TtlPrAPp` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, RxCtTmDr, RxAvTmDr, RxTmDrP, NoIntP, OdMortRt, TtlPrPpr, TtlPrAPpr, TtlPrPp, TtlPrAPp
```

---

### `county-2020`

- **File:** `backend/oeps/data/tables/county-2020.csv`
- **Rows:** 3221
- **Columns:** 116

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `TotUnits` | Yes | WARN |
| 4 | `VacantP` | Yes | PASS |
| 5 | `RentalP` | Yes | FAIL |
| 6 | `MobileP` | Yes | PASS |
| 7 | `LngTermP` | Yes | PASS |
| 8 | `UnitDens` | Yes | PASS |
| 9 | `TotWrkE` | Yes | WARN |
| 10 | `EssnWrkP` | Yes | PASS |
| 11 | `HghRskP` | Yes | PASS |
| 12 | `HltCrP` | Yes | PASS |
| 13 | `RetailP` | Yes | PASS |
| 14 | `UnempP` | Yes | PASS |
| 15 | `PovP` | Yes | PASS |
| 16 | `MedInc` | Yes | PASS |
| 17 | `PciE` | Yes | PASS |
| 18 | `GiniCoeff` | Yes | PASS |
| 19 | `TotPop` | Yes | WARN |
| 20 | `Ovr65P` | Yes | PASS |
| 21 | `WhiteP` | Yes | PASS |
| 22 | `BlackP` | Yes | PASS |
| 23 | `AmIndP` | Yes | PASS |
| 24 | `PacIsP` | Yes | PASS |
| 25 | `OtherP` | Yes | PASS |
| 26 | `TotVetPop` | Yes | WARN |
| 27 | `VetP` | Yes | PASS |
| 28 | `DisbP` | Yes | PASS |
| 29 | `TotPopHh` | Yes | WARN |
| 30 | `NonRelFhhP` | Yes | PASS |
| 31 | `NonRelNfhhP` | Yes | PASS |
| 32 | `FqhcCtTmDr` | Yes | PASS |
| 33 | `FqhcAvTmDr` | Yes | PASS |
| 34 | `FqhcTmDrP` | Yes | WARN |
| 35 | `BupCtTmDr` | Yes | PASS |
| 36 | `BupCtTmBk` | Yes | PASS |
| 37 | `BupCtTmWk` | Yes | PASS |
| 38 | `MetCtTmDr` | Yes | PASS |
| 39 | `MetCtTmBk` | Yes | PASS |
| 40 | `MetCtTmWk` | Yes | PASS |
| 41 | `NaltCtTmDr` | Yes | PASS |
| 42 | `NaltCtTmBk` | Yes | PASS |
| 43 | `NaltCtTmWk` | Yes | PASS |
| 44 | `BupAvTmDr` | Yes | PASS |
| 45 | `BupAvTmBk` | Yes | PASS |
| 46 | `BupAvTmWk` | Yes | WARN |
| 47 | `MetAvTmDr` | Yes | PASS |
| 48 | `MetAvTmBk` | Yes | PASS |
| 49 | `MetAvTmWk` | Yes | WARN |
| 50 | `NaltAvTmDr` | Yes | PASS |
| 51 | `NaltAvTmBk` | Yes | WARN |
| 52 | `NaltAvTmWk` | Yes | WARN |
| 53 | `BupTmDrP` | Yes | WARN |
| 54 | `BupTmBkP` | Yes | WARN |
| 55 | `BupTmWkP` | Yes | WARN |
| 56 | `MetTmDrP` | Yes | WARN |
| 57 | `MetTmBkP` | Yes | WARN |
| 58 | `MetTmWkP` | Yes | WARN |
| 59 | `NaltTmDrP` | Yes | WARN |
| 60 | `NaltTmBkP` | Yes | WARN |
| 61 | `NaltTmWkP` | Yes | WARN |
| 62 | `MhCtTmDr` | Yes | PASS |
| 63 | `MhAvTmDr` | Yes | PASS |
| 64 | `MhTmDrP` | Yes | WARN |
| 65 | `SutpCtTmDr` | Yes | PASS |
| 66 | `SutpAvTmDr` | Yes | WARN |
| 67 | `SutpTmDrP` | Yes | WARN |
| 68 | `HospCtTmDr` | Yes | PASS |
| 69 | `HospAvTmDr` | Yes | WARN |
| 70 | `HospTmDrP` | Yes | WARN |
| 71 | `OpRxRt` | Yes | PASS |
| 72 | `OdMortRt` | Yes | PASS |
| 73 | `OdMortRtAv` | Yes | PASS |
| 74 | `OccupantP` | Yes | PASS |
| 75 | `CrowdHsng` | Yes | PASS |
| 76 | `HsdTot` | Yes | PASS |
| 77 | `HsdTypM` | Yes | PASS |
| 78 | `HsdTypMC` | Yes | EMPTY |
| 79 | `HsdTypCo` | Yes | PASS |
| 80 | `HHSize` | Yes | PASS |
| 81 | `FamSize` | Yes | PASS |
| 82 | `NvMrrdP` | Yes | PASS |
| 83 | `MrrdP` | Yes | PASS |
| 84 | `DivrcdP` | Yes | PASS |
| 85 | `SepartedP` | Yes | PASS |
| 86 | `WidwdP` | Yes | PASS |
| 87 | `HhldFC` | Yes | EMPTY |
| 88 | `HhldFA` | Yes | PASS |
| 89 | `HhldFS` | Yes | PASS |
| 90 | `HhldMC` | Yes | EMPTY |
| 91 | `HhldMA` | Yes | PASS |
| 92 | `HhldMS` | Yes | PASS |
| 93 | `EngProf` | Yes | PASS |
| 94 | `MaleP` | Yes | PASS |
| 95 | `FemP` | Yes | PASS |
| 96 | `SRatio` | Yes | PASS |
| 97 | `SRatio18` | Yes | PASS |
| 98 | `SRatio65` | Yes | PASS |
| 99 | `Ovr16P` | Yes | PASS |
| 100 | `Und18P` | Yes | PASS |
| 101 | `Ovr18P` | Yes | PASS |
| 102 | `Ovr21P` | Yes | PASS |
| 103 | `Ovr62P` | Yes | PASS |
| 104 | `MedAge` | Yes | PASS |
| 105 | `HisP` | Yes | PASS |
| 106 | `TwoRaceP` | Yes | PASS |
| 107 | `EduNoHsP` | Yes | PASS |
| 108 | `EduHsP` | Yes | PASS |
| 109 | `SomeCollegeP` | Yes | PASS |
| 110 | `BachelorsP` | Yes | PASS |
| 111 | `GradSclP` | Yes | PASS |
| 112 | `SviTh1` | Yes | PASS |
| 113 | `SviTh2` | Yes | PASS |
| 114 | `SviTh3` | Yes | PASS |
| 115 | `SviTh4` | Yes | PASS |
| 116 | `SviSmryRnk` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, TotUnits, VacantP, RentalP, MobileP, LngTermP, UnitDens, TotWrkE, EssnWrkP, HghRskP, HltCrP, RetailP, UnempP, PovP, MedInc, PciE, GiniCoeff, TotPop, Ovr65P, WhiteP, BlackP, AmIndP, PacIsP, OtherP, TotVetPop, VetP, DisbP, TotPopHh, NonRelFhhP, NonRelNfhhP, FqhcCtTmDr, FqhcAvTmDr, FqhcTmDrP, BupCtTmDr, BupCtTmBk, BupCtTmWk, MetCtTmDr, MetCtTmBk, MetCtTmWk, NaltCtTmDr, NaltCtTmBk, NaltCtTmWk, BupAvTmDr, BupAvTmBk, BupAvTmWk, MetAvTmDr, MetAvTmBk, MetAvTmWk, NaltAvTmDr, NaltAvTmBk, NaltAvTmWk, BupTmDrP, BupTmBkP, BupTmWkP, MetTmDrP, MetTmBkP, MetTmWkP, NaltTmDrP, NaltTmBkP, NaltTmWkP, MhCtTmDr, MhAvTmDr, MhTmDrP, SutpCtTmDr, SutpAvTmDr, SutpTmDrP, HospCtTmDr, HospAvTmDr, HospTmDrP, OpRxRt, OdMortRt, OdMortRtAv, OccupantP, CrowdHsng, HsdTot, HsdTypM, HsdTypMC, HsdTypCo, HHSize, FamSize, NvMrrdP, MrrdP, DivrcdP, SepartedP, WidwdP, HhldFC, HhldFA, HhldFS, HhldMC, HhldMA, HhldMS, EngProf, MaleP, FemP, SRatio, SRatio18, SRatio65, Ovr16P, Und18P, Ovr18P, Ovr21P, Ovr62P, MedAge, HisP, TwoRaceP, EduNoHsP, EduHsP, SomeCollegeP, BachelorsP, GradSclP, SviTh1, SviTh2, SviTh3, SviTh4, SviSmryRnk
```

---

### `county-2021`

- **File:** `backend/oeps/data/tables/county-2021.csv`
- **Rows:** 3222
- **Columns:** 6

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `OtpCtTmDr` | Yes | PASS |
| 4 | `OtpAvTmDr` | Yes | PASS |
| 5 | `OtpTmDrP` | Yes | WARN |
| 6 | `OdMortRt` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, OtpCtTmDr, OtpAvTmDr, OtpTmDrP, OdMortRt
```

---

### `county-2022`

- **File:** `backend/oeps/data/tables/county-2022.csv`
- **Rows:** 3243
- **Columns:** 8

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `OpRxRt` | Yes | PASS |
| 4 | `SviTh1` | Yes | PASS |
| 5 | `SviTh2` | Yes | PASS |
| 6 | `SviTh3` | Yes | PASS |
| 7 | `SviTh4` | Yes | PASS |
| 8 | `SviSmryRnk` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, OpRxRt, SviTh1, SviTh2, SviTh3, SviTh4, SviSmryRnk
```

---

### `county-2023`

- **File:** `backend/oeps/data/tables/county-2023.csv`
- **Rows:** 3144
- **Columns:** 115

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `TotUnits` | Yes | WARN |
| 4 | `OccupantP` | Yes | PASS |
| 5 | `VacantP` | Yes | PASS |
| 6 | `RentalP` | Yes | FAIL |
| 7 | `MobileP` | Yes | PASS |
| 8 | `LngTermP` | Yes | PASS |
| 9 | `CrowdHsng` | Yes | PASS |
| 10 | `UnitDens` | Yes | PASS |
| 11 | `TotWrkE` | Yes | WARN |
| 12 | `EssnWrkP` | Yes | PASS |
| 13 | `HghRskP` | Yes | PASS |
| 14 | `HltCrP` | Yes | PASS |
| 15 | `RetailP` | Yes | PASS |
| 16 | `UnempP` | Yes | PASS |
| 17 | `PovP` | Yes | PASS |
| 18 | `MedInc` | Yes | PASS |
| 19 | `PciE` | Yes | PASS |
| 20 | `GiniCoeff` | Yes | PASS |
| 21 | `HsdTot` | Yes | PASS |
| 22 | `HsdTypM` | Yes | PASS |
| 23 | `HsdTypMC` | Yes | PASS |
| 24 | `HsdTypCo` | Yes | PASS |
| 25 | `HHSize` | Yes | PASS |
| 26 | `FamSize` | Yes | PASS |
| 27 | `NvMrrdP` | Yes | PASS |
| 28 | `MrrdP` | Yes | PASS |
| 29 | `DivrcdP` | Yes | PASS |
| 30 | `SepartedP` | Yes | PASS |
| 31 | `WidwdP` | Yes | PASS |
| 32 | `HhldFC` | Yes | PASS |
| 33 | `HhldFA` | Yes | PASS |
| 34 | `HhldFS` | Yes | PASS |
| 35 | `HhldMC` | Yes | PASS |
| 36 | `HhldMA` | Yes | PASS |
| 37 | `HhldMS` | Yes | PASS |
| 38 | `EngProf` | Yes | PASS |
| 39 | `TotPop` | Yes | WARN |
| 40 | `MaleP` | Yes | PASS |
| 41 | `FemP` | Yes | PASS |
| 42 | `SRatio` | Yes | PASS |
| 43 | `SRatio18` | Yes | PASS |
| 44 | `SRatio65` | Yes | PASS |
| 45 | `Ovr16P` | Yes | PASS |
| 46 | `Und18P` | Yes | PASS |
| 47 | `Ovr18P` | Yes | PASS |
| 48 | `Ovr21P` | Yes | PASS |
| 49 | `Ovr62P` | Yes | PASS |
| 50 | `Ovr65P` | Yes | PASS |
| 51 | `MedAge` | Yes | PASS |
| 52 | `WhiteP` | Yes | PASS |
| 53 | `BlackP` | Yes | PASS |
| 54 | `HisP` | Yes | PASS |
| 55 | `AmIndP` | Yes | PASS |
| 56 | `PacIsP` | Yes | PASS |
| 57 | `OtherP` | Yes | PASS |
| 58 | `TwoRaceP` | Yes | PASS |
| 59 | `EduNoHsP` | Yes | PASS |
| 60 | `EduHsP` | Yes | PASS |
| 61 | `SomeCollegeP` | Yes | PASS |
| 62 | `BachelorsP` | Yes | PASS |
| 63 | `GradSclP` | Yes | PASS |
| 64 | `TotVetPop` | Yes | WARN |
| 65 | `VetP` | Yes | PASS |
| 66 | `DisbP` | Yes | PASS |
| 67 | `TotPopHh` | Yes | WARN |
| 68 | `NonRelFhhP` | Yes | PASS |
| 69 | `NonRelNfhhP` | Yes | PASS |
| 70 | `WhiteE` | Yes | PASS |
| 71 | `AsianE` | Yes | PASS |
| 72 | `PacIsE` | Yes | PASS |
| 73 | `HisE` | Yes | PASS |
| 74 | `AmIndE` | Yes | PASS |
| 75 | `TwoRaceE` | Yes | PASS |
| 76 | `OtherE` | Yes | WARN |
| 77 | `Ovr16` | Yes | PASS |
| 78 | `Ovr18` | Yes | PASS |
| 79 | `Ovr21` | Yes | PASS |
| 80 | `Ovr65` | Yes | FAIL |
| 81 | `BlackE` | Yes | PASS |
| 82 | `DsmBlk` | Yes | PASS |
| 83 | `IntrBlkWht` | Yes | PASS |
| 84 | `IsoBlk` | Yes | PASS |
| 85 | `DsmHsp` | Yes | PASS |
| 86 | `IntrHspWht` | Yes | PASS |
| 87 | `IsoHsp` | Yes | PASS |
| 88 | `DsmAs` | Yes | PASS |
| 89 | `IntrAsWht` | Yes | PASS |
| 90 | `IsoAs` | Yes | PASS |
| 91 | `RspRt` | Yes | PASS |
| 92 | `TtlJlPprQ1` | Yes | PASS |
| 93 | `TtlJlPprQ2` | Yes | PASS |
| 94 | `TtlJlPprQ3` | Yes | PASS |
| 95 | `TtlJlPprQ4` | Yes | PASS |
| 96 | `TtlJlAdmrQ1` | Yes | PASS |
| 97 | `TtlJlAdmrQ2` | Yes | PASS |
| 98 | `TtlJlAdmrQ3` | Yes | PASS |
| 99 | `TtlJlAdmrQ4` | Yes | PASS |
| 100 | `TtlJlPrtrQ1` | Yes | PASS |
| 101 | `TtlJlPrtrQ2` | Yes | PASS |
| 102 | `TtlJlPrtrQ3` | Yes | PASS |
| 103 | `TtlJlPrtrQ4` | Yes | PASS |
| 104 | `TtlJlPpQ1` | Yes | PASS |
| 105 | `TtlJlPpQ2` | Yes | PASS |
| 106 | `TtlJlPpQ3` | Yes | PASS |
| 107 | `TtlJlPpQ4` | Yes | PASS |
| 108 | `TtlJlAdmQ1` | Yes | PASS |
| 109 | `TtlJlAdmQ2` | Yes | PASS |
| 110 | `TtlJlAdmQ3` | Yes | PASS |
| 111 | `TtlJlAdmQ4` | Yes | PASS |
| 112 | `TtlJlPrtQ1` | Yes | PASS |
| 113 | `TtlJlPrtQ2` | Yes | PASS |
| 114 | `TtlJlPrtQ3` | Yes | PASS |
| 115 | `TtlJlPrtQ4` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, TotUnits, OccupantP, VacantP, RentalP, MobileP, LngTermP, CrowdHsng, UnitDens, TotWrkE, EssnWrkP, HghRskP, HltCrP, RetailP, UnempP, PovP, MedInc, PciE, GiniCoeff, HsdTot, HsdTypM, HsdTypMC, HsdTypCo, HHSize, FamSize, NvMrrdP, MrrdP, DivrcdP, SepartedP, WidwdP, HhldFC, HhldFA, HhldFS, HhldMC, HhldMA, HhldMS, EngProf, TotPop, MaleP, FemP, SRatio, SRatio18, SRatio65, Ovr16P, Und18P, Ovr18P, Ovr21P, Ovr62P, Ovr65P, MedAge, WhiteP, BlackP, HisP, AmIndP, PacIsP, OtherP, TwoRaceP, EduNoHsP, EduHsP, SomeCollegeP, BachelorsP, GradSclP, TotVetPop, VetP, DisbP, TotPopHh, NonRelFhhP, NonRelNfhhP, WhiteE, AsianE, PacIsE, HisE, AmIndE, TwoRaceE, OtherE, Ovr16, Ovr18, Ovr21, Ovr65, BlackE, DsmBlk, IntrBlkWht, IsoBlk, DsmHsp, IntrHspWht, IsoHsp, DsmAs, IntrAsWht, IsoAs, RspRt, TtlJlPprQ1, TtlJlPprQ2, TtlJlPprQ3, TtlJlPprQ4, TtlJlAdmrQ1, TtlJlAdmrQ2, TtlJlAdmrQ3, TtlJlAdmrQ4, TtlJlPrtrQ1, TtlJlPrtrQ2, TtlJlPrtrQ3, TtlJlPrtrQ4, TtlJlPpQ1, TtlJlPpQ2, TtlJlPpQ3, TtlJlPpQ4, TtlJlAdmQ1, TtlJlAdmQ2, TtlJlAdmQ3, TtlJlAdmQ4, TtlJlPrtQ1, TtlJlPrtQ2, TtlJlPrtQ3, TtlJlPrtQ4
```

---

### `county-2024`

- **File:** `backend/oeps/data/tables/county-2024.csv`
- **Rows:** 3234
- **Columns:** 8

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `TtlJlPpr` | Yes | PASS |
| 4 | `TtlJlAdmr` | Yes | PASS |
| 5 | `TtlJlPrtr` | Yes | PASS |
| 6 | `TtlJlPp` | Yes | PASS |
| 7 | `TtlJlAdm` | Yes | PASS |
| 8 | `TtlJlPrt` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, TtlJlPpr, TtlJlAdmr, TtlJlPrtr, TtlJlPp, TtlJlAdm, TtlJlPrt
```

---

### `county-2025`

- **File:** `backend/oeps/data/tables/county-2025.csv`
- **Rows:** 3597
- **Columns:** 82

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `BupCtTmDr` | Yes | FAIL |
| 4 | `BupCtTmBk` | Yes | FAIL |
| 5 | `BupCtTmWk` | Yes | FAIL |
| 6 | `MetCtTmDr` | Yes | FAIL |
| 7 | `MetCtTmBk` | Yes | FAIL |
| 8 | `MetCtTmWk` | Yes | FAIL |
| 9 | `NaltCtTmDr` | Yes | FAIL |
| 10 | `NaltCtTmBk` | Yes | FAIL |
| 11 | `NaltCtTmWk` | Yes | FAIL |
| 12 | `BupTmDr` | Yes | PASS |
| 13 | `BupTmBk` | Yes | PASS |
| 14 | `BupTmWk` | Yes | PASS |
| 15 | `MetTmDr` | Yes | PASS |
| 16 | `MetTmBk` | Yes | PASS |
| 17 | `MetTmWk` | Yes | PASS |
| 18 | `NaltTmDr` | Yes | PASS |
| 19 | `NaltTmBk` | Yes | PASS |
| 20 | `NaltTmWk` | Yes | PASS |
| 21 | `BupTmDrP` | Yes | FAIL |
| 22 | `BupTmBkP` | Yes | FAIL |
| 23 | `BupTmWkP` | Yes | FAIL |
| 24 | `MetTmDrP` | Yes | FAIL |
| 25 | `MetTmBkP` | Yes | FAIL |
| 26 | `MetTmWkP` | Yes | FAIL |
| 27 | `NaltTmDrP` | Yes | FAIL |
| 28 | `NaltTmBkP` | Yes | FAIL |
| 29 | `NaltTmWkP` | Yes | FAIL |
| 30 | `TlBupCtTmWk30` | Yes | FAIL |
| 31 | `TlBupCtTmBk30` | Yes | FAIL |
| 32 | `TlBupCtTmDr30` | Yes | FAIL |
| 33 | `TlBupCtTmDr60` | Yes | FAIL |
| 34 | `TlBupTmWk` | Yes | PASS |
| 35 | `TlBupTmBk` | Yes | PASS |
| 36 | `TlBupTmDr` | Yes | PASS |
| 37 | `TlBupMinDis` | Yes | WARN |
| 38 | `TlBupTmWk30P` | Yes | FAIL |
| 39 | `TlBupTmBk30P` | Yes | FAIL |
| 40 | `TlBupTmDr30P` | Yes | FAIL |
| 41 | `TlBupTmDr60P` | Yes | FAIL |
| 42 | `OtpCtTmDr` | Yes | PASS |
| 43 | `OtpAvTmDr` | Yes | PASS |
| 44 | `OtpTmDrP` | Yes | FAIL |
| 45 | `FqhcCtTmDr` | Yes | PASS |
| 46 | `FqhcCtTmDr2` | Yes | PASS |
| 47 | `FqhcTmDrP` | Yes | PASS |
| 48 | `FqhcTmDrP2` | Yes | PASS |
| 49 | `FqhcAvTmDr` | Yes | PASS |
| 50 | `FqhcAvTmDr2` | Yes | PASS |
| 51 | `HospCtTmDr` | Yes | PASS |
| 52 | `HospCtTmDr2` | Yes | PASS |
| 53 | `HospTmDrP` | Yes | PASS |
| 54 | `HospTmDrP2` | Yes | PASS |
| 55 | `HospAvTmDr` | Yes | PASS |
| 56 | `HospAvTmDr2` | Yes | PASS |
| 57 | `RxCtTmDr` | Yes | PASS |
| 58 | `RxCtTmDr2` | Yes | PASS |
| 59 | `RxTmDrP` | Yes | PASS |
| 60 | `RxTmDrP2` | Yes | PASS |
| 61 | `RxAvTmDr` | Yes | PASS |
| 62 | `RxAvTmDr2` | Yes | PASS |
| 63 | `HivCtTmDr` | Yes | PASS |
| 64 | `HivCtTmDr2` | Yes | PASS |
| 65 | `HivTmDrP` | Yes | PASS |
| 66 | `HivTmDrP2` | Yes | PASS |
| 67 | `HivAvTmDr` | Yes | PASS |
| 68 | `HivAvTmDr2` | Yes | PASS |
| 69 | `HcvCtTmDr` | Yes | PASS |
| 70 | `HcvCtTmDr2` | Yes | PASS |
| 71 | `HcvTmDrP` | Yes | PASS |
| 72 | `HcvTmDrP2` | Yes | PASS |
| 73 | `HcvAvTmDr` | Yes | PASS |
| 74 | `HcvAvTmDr2` | Yes | PASS |
| 75 | `TotTracts` | Yes | PASS |
| 76 | `MhCtTmDr` | Yes | PASS |
| 77 | `MhCtTmDr2` | Yes | PASS |
| 78 | `MhTmDrP` | Yes | PASS |
| 79 | `MhTmDrP2` | Yes | PASS |
| 80 | `MhAvTmDr` | Yes | PASS |
| 81 | `MhAvTmDr2` | Yes | PASS |
| 82 | `SmokeP` | Yes | WARN |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, BupCtTmDr, BupCtTmBk, BupCtTmWk, MetCtTmDr, MetCtTmBk, MetCtTmWk, NaltCtTmDr, NaltCtTmBk, NaltCtTmWk, BupTmDr, BupTmBk, BupTmWk, MetTmDr, MetTmBk, MetTmWk, NaltTmDr, NaltTmBk, NaltTmWk, BupTmDrP, BupTmBkP, BupTmWkP, MetTmDrP, MetTmBkP, MetTmWkP, NaltTmDrP, NaltTmBkP, NaltTmWkP, TlBupCtTmWk30, TlBupCtTmBk30, TlBupCtTmDr30, TlBupCtTmDr60, TlBupTmWk, TlBupTmBk, TlBupTmDr, TlBupMinDis, TlBupTmWk30P, TlBupTmBk30P, TlBupTmDr30P, TlBupTmDr60P, OtpCtTmDr, OtpAvTmDr, OtpTmDrP, FqhcCtTmDr, FqhcCtTmDr2, FqhcTmDrP, FqhcTmDrP2, FqhcAvTmDr, FqhcAvTmDr2, HospCtTmDr, HospCtTmDr2, HospTmDrP, HospTmDrP2, HospAvTmDr, HospAvTmDr2, RxCtTmDr, RxCtTmDr2, RxTmDrP, RxTmDrP2, RxAvTmDr, RxAvTmDr2, HivCtTmDr, HivCtTmDr2, HivTmDrP, HivTmDrP2, HivAvTmDr, HivAvTmDr2, HcvCtTmDr, HcvCtTmDr2, HcvTmDrP, HcvTmDrP2, HcvAvTmDr, HcvAvTmDr2, TotTracts, MhCtTmDr, MhCtTmDr2, MhTmDrP, MhTmDrP2, MhAvTmDr, MhAvTmDr2, SmokeP
```

---

### `county-providers-2010`

- **File:** `backend/oeps/data/tables/county-providers-2010.csv`
- **Rows:** 3233
- **Columns:** 6

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `PcpPer100k` | Yes | PASS |
| 4 | `TotSp` | Yes | PASS |
| 5 | `TotPcp` | Yes | PASS |
| 6 | `SpPer100k` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, PcpPer100k, TotSp, TotPcp, SpPer100k
```

---

### `state-1980`

- **File:** `backend/oeps/data/tables/state-1980.csv`
- **Rows:** 51
- **Columns:** 40

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `TotPop` | Yes | WARN |
| 4 | `TotUnits` | Yes | WARN |
| 5 | `Age15_44` | Yes | FAIL |
| 6 | `Ovr65P` | Yes | PASS |
| 7 | `WhiteP` | Yes | PASS |
| 8 | `BlackP` | Yes | PASS |
| 9 | `HispP` | Yes | PASS |
| 10 | `AmIndP` | Yes | PASS |
| 11 | `AsianP` | Yes | PASS |
| 12 | `PacIsP` | Yes | PASS |
| 13 | `OtherP` | Yes | PASS |
| 14 | `PovP` | Yes | PASS |
| 15 | `UnempP` | Yes | PASS |
| 16 | `VacantP` | Yes | PASS |
| 17 | `Ovr16P` | Yes | PASS |
| 18 | `Ovr18P` | Yes | PASS |
| 19 | `Ovr21P` | Yes | PASS |
| 20 | `Age15_44P` | Yes | PASS |
| 21 | `WhiteE` | Yes | PASS |
| 22 | `BlackE` | Yes | PASS |
| 23 | `MaleP` | Yes | PASS |
| 24 | `FemP` | Yes | PASS |
| 25 | `SRatio` | Yes | PASS |
| 26 | `SRatio18` | Yes | PASS |
| 27 | `SRatio65` | Yes | PASS |
| 28 | `HisE` | Yes | PASS |
| 29 | `HisP` | Yes | PASS |
| 30 | `AmIndE` | Yes | PASS |
| 31 | `AsianE` | Yes | PASS |
| 32 | `PacIsE` | Yes | PASS |
| 33 | `EduHsP` | Yes | PASS |
| 34 | `EduNoHsP` | Yes | PASS |
| 35 | `SomeCollegeP` | Yes | PASS |
| 36 | `ChildrenP` | Yes | PASS |
| 37 | `Ovr16` | Yes | PASS |
| 38 | `Ovr18` | Yes | PASS |
| 39 | `Ovr21` | Yes | PASS |
| 40 | `Ovr65` | Yes | FAIL |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, TotPop, TotUnits, Age15_44, Ovr65P, WhiteP, BlackP, HispP, AmIndP, AsianP, PacIsP, OtherP, PovP, UnempP, VacantP, Ovr16P, Ovr18P, Ovr21P, Age15_44P, WhiteE, BlackE, MaleP, FemP, SRatio, SRatio18, SRatio65, HisE, HisP, AmIndE, AsianE, PacIsE, EduHsP, EduNoHsP, SomeCollegeP, ChildrenP, Ovr16, Ovr18, Ovr21, Ovr65
```

---

### `state-1990`

- **File:** `backend/oeps/data/tables/state-1990.csv`
- **Rows:** 51
- **Columns:** 42

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `TotPop` | Yes | WARN |
| 4 | `TotUnits` | Yes | WARN |
| 5 | `Age15_44` | Yes | FAIL |
| 6 | `Ovr65P` | Yes | PASS |
| 7 | `WhiteP` | Yes | PASS |
| 8 | `BlackP` | Yes | PASS |
| 9 | `HispP` | Yes | PASS |
| 10 | `AmIndP` | Yes | PASS |
| 11 | `AsianP` | Yes | PASS |
| 12 | `PacIsP` | Yes | PASS |
| 13 | `OtherP` | Yes | PASS |
| 14 | `PovP` | Yes | PASS |
| 15 | `UnempP` | Yes | PASS |
| 16 | `VacantP` | Yes | PASS |
| 17 | `Ovr16P` | Yes | PASS |
| 18 | `Ovr18P` | Yes | PASS |
| 19 | `Ovr21P` | Yes | PASS |
| 20 | `Age15_44P` | Yes | PASS |
| 21 | `WhiteE` | Yes | PASS |
| 22 | `BlackE` | Yes | PASS |
| 23 | `MaleP` | Yes | PASS |
| 24 | `FemP` | Yes | PASS |
| 25 | `SRatio` | Yes | PASS |
| 26 | `SRatio18` | Yes | PASS |
| 27 | `SRatio65` | Yes | PASS |
| 28 | `HisE` | Yes | PASS |
| 29 | `HisP` | Yes | PASS |
| 30 | `AmIndE` | Yes | PASS |
| 31 | `AsianE` | Yes | PASS |
| 32 | `PacIsE` | Yes | PASS |
| 33 | `EduHsP` | Yes | PASS |
| 34 | `EduNoHsP` | Yes | PASS |
| 35 | `BachelorsP` | Yes | PASS |
| 36 | `GradSclP` | Yes | PASS |
| 37 | `SomeCollegeP` | Yes | PASS |
| 38 | `ChildrenP` | Yes | PASS |
| 39 | `Ovr16` | Yes | PASS |
| 40 | `Ovr18` | Yes | PASS |
| 41 | `Ovr21` | Yes | PASS |
| 42 | `Ovr65` | Yes | FAIL |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, TotPop, TotUnits, Age15_44, Ovr65P, WhiteP, BlackP, HispP, AmIndP, AsianP, PacIsP, OtherP, PovP, UnempP, VacantP, Ovr16P, Ovr18P, Ovr21P, Age15_44P, WhiteE, BlackE, MaleP, FemP, SRatio, SRatio18, SRatio65, HisE, HisP, AmIndE, AsianE, PacIsE, EduHsP, EduNoHsP, BachelorsP, GradSclP, SomeCollegeP, ChildrenP, Ovr16, Ovr18, Ovr21, Ovr65
```

---

### `state-2000`

- **File:** `backend/oeps/data/tables/state-2000.csv`
- **Rows:** 51
- **Columns:** 43

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `TotPop` | Yes | WARN |
| 4 | `TotUnits` | Yes | WARN |
| 5 | `Age15_44` | Yes | FAIL |
| 6 | `Ovr65P` | Yes | PASS |
| 7 | `WhiteP` | Yes | PASS |
| 8 | `BlackP` | Yes | PASS |
| 9 | `HispP` | Yes | PASS |
| 10 | `AmIndP` | Yes | PASS |
| 11 | `AsianP` | Yes | PASS |
| 12 | `PacIsP` | Yes | PASS |
| 13 | `OtherP` | Yes | PASS |
| 14 | `DisbP` | Yes | PASS |
| 15 | `PovP` | Yes | PASS |
| 16 | `UnempP` | Yes | PASS |
| 17 | `VacantP` | Yes | PASS |
| 18 | `Ovr16P` | Yes | PASS |
| 19 | `Ovr18P` | Yes | PASS |
| 20 | `Ovr21P` | Yes | PASS |
| 21 | `Age15_44P` | Yes | PASS |
| 22 | `WhiteE` | Yes | PASS |
| 23 | `BlackE` | Yes | PASS |
| 24 | `MaleP` | Yes | PASS |
| 25 | `FemP` | Yes | PASS |
| 26 | `SRatio` | Yes | PASS |
| 27 | `SRatio18` | Yes | PASS |
| 28 | `SRatio65` | Yes | PASS |
| 29 | `HisE` | Yes | PASS |
| 30 | `HisP` | Yes | PASS |
| 31 | `AmIndE` | Yes | PASS |
| 32 | `AsianE` | Yes | PASS |
| 33 | `PacIsE` | Yes | PASS |
| 34 | `EduHsP` | Yes | PASS |
| 35 | `EduNoHsP` | Yes | PASS |
| 36 | `BachelorsP` | Yes | PASS |
| 37 | `GradSclP` | Yes | PASS |
| 38 | `SomeCollegeP` | Yes | PASS |
| 39 | `ChildrenP` | Yes | PASS |
| 40 | `Ovr16` | Yes | PASS |
| 41 | `Ovr18` | Yes | PASS |
| 42 | `Ovr21` | Yes | PASS |
| 43 | `Ovr65` | Yes | FAIL |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, TotPop, TotUnits, Age15_44, Ovr65P, WhiteP, BlackP, HispP, AmIndP, AsianP, PacIsP, OtherP, DisbP, PovP, UnempP, VacantP, Ovr16P, Ovr18P, Ovr21P, Age15_44P, WhiteE, BlackE, MaleP, FemP, SRatio, SRatio18, SRatio65, HisE, HisP, AmIndE, AsianE, PacIsE, EduHsP, EduNoHsP, BachelorsP, GradSclP, SomeCollegeP, ChildrenP, Ovr16, Ovr18, Ovr21, Ovr65
```

---

### `state-2010`

- **File:** `backend/oeps/data/tables/state-2010.csv`
- **Rows:** 51
- **Columns:** 45

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `TotPop` | Yes | WARN |
| 4 | `TotVetPop` | Yes | WARN |
| 5 | `TotUnits` | Yes | WARN |
| 6 | `WhiteP` | Yes | PASS |
| 7 | `BlackP` | Yes | PASS |
| 8 | `AmIndP` | Yes | PASS |
| 9 | `AsianP` | Yes | PASS |
| 10 | `PacIsP` | Yes | PASS |
| 11 | `OtherP` | Yes | PASS |
| 12 | `HispP` | Yes | PASS |
| 13 | `Age15_44` | Yes | FAIL |
| 14 | `Ovr65P` | Yes | PASS |
| 15 | `DisbP` | Yes | PASS |
| 16 | `VetP` | Yes | PASS |
| 17 | `UnempP` | Yes | PASS |
| 18 | `PovP` | Yes | PASS |
| 19 | `PciE` | Yes | PASS |
| 20 | `MedInc` | Yes | PASS |
| 21 | `GiniCoeff` | Yes | PASS |
| 22 | `VacantP` | Yes | PASS |
| 23 | `SomeCollegeP` | Yes | PASS |
| 24 | `EduNoHsP` | Yes | PASS |
| 25 | `EduHsP` | Yes | PASS |
| 26 | `BachelorsP` | Yes | PASS |
| 27 | `GradSclP` | Yes | PASS |
| 28 | `Ovr16P` | Yes | PASS |
| 29 | `Ovr18P` | Yes | PASS |
| 30 | `Ovr21P` | Yes | PASS |
| 31 | `SRatio` | Yes | PASS |
| 32 | `SRatio18` | Yes | PASS |
| 33 | `SRatio65` | Yes | PASS |
| 34 | `FemP` | Yes | PASS |
| 35 | `MaleP` | Yes | PASS |
| 36 | `WhiteE` | Yes | PASS |
| 37 | `BlackE` | Yes | PASS |
| 38 | `AmIndE` | Yes | PASS |
| 39 | `AsianE` | Yes | PASS |
| 40 | `PacIsE` | Yes | PASS |
| 41 | `OtherE` | Yes | WARN |
| 42 | `TwoRaceP` | Yes | PASS |
| 43 | `TwoRaceE` | Yes | PASS |
| 44 | `HisE` | Yes | PASS |
| 45 | `Age15_44P` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, TotPop, TotVetPop, TotUnits, WhiteP, BlackP, AmIndP, AsianP, PacIsP, OtherP, HispP, Age15_44, Ovr65P, DisbP, VetP, UnempP, PovP, PciE, MedInc, GiniCoeff, VacantP, SomeCollegeP, EduNoHsP, EduHsP, BachelorsP, GradSclP, Ovr16P, Ovr18P, Ovr21P, SRatio, SRatio18, SRatio65, FemP, MaleP, WhiteE, BlackE, AmIndE, AsianE, PacIsE, OtherE, TwoRaceP, TwoRaceE, HisE, Age15_44P
```

---

### `state-2013`

- **File:** `backend/oeps/data/tables/state-2013.csv`
- **Rows:** 51
- **Columns:** 12

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `HcvD` | Yes | PASS |
| 4 | `MlHcvD` | Yes | PASS |
| 5 | `FlHcvD` | Yes | PASS |
| 6 | `AmInHcvD` | Yes | PASS |
| 7 | `AsPiHcvD` | Yes | PASS |
| 8 | `BlkHcvD` | Yes | PASS |
| 9 | `HspHcvD` | Yes | PASS |
| 10 | `U50HcvD` | Yes | PASS |
| 11 | `A50_74HcvD` | Yes | PASS |
| 12 | `O75HcvD` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, HcvD, MlHcvD, FlHcvD, AmInHcvD, AsPiHcvD, BlkHcvD, HspHcvD, U50HcvD, A50_74HcvD, O75HcvD
```

---

### `state-2014`

- **File:** `backend/oeps/data/tables/state-2014.csv`
- **Rows:** 51
- **Columns:** 14

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `HcvD` | Yes | PASS |
| 4 | `MlHcvD` | Yes | PASS |
| 5 | `FlHcvD` | Yes | PASS |
| 6 | `AmInHcvD` | Yes | PASS |
| 7 | `AsPiHcvD` | Yes | PASS |
| 8 | `BlkHcvD` | Yes | PASS |
| 9 | `HspHcvD` | Yes | PASS |
| 10 | `U50HcvD` | Yes | PASS |
| 11 | `A50_74HcvD` | Yes | PASS |
| 12 | `O75HcvD` | Yes | PASS |
| 13 | `OdMortRt` | Yes | PASS |
| 14 | `MedPolProp` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, HcvD, MlHcvD, FlHcvD, AmInHcvD, AsPiHcvD, BlkHcvD, HspHcvD, U50HcvD, A50_74HcvD, O75HcvD, OdMortRt, MedPolProp
```

---

### `state-2015`

- **File:** `backend/oeps/data/tables/state-2015.csv`
- **Rows:** 51
- **Columns:** 14

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `HcvD` | Yes | PASS |
| 4 | `MlHcvD` | Yes | PASS |
| 5 | `FlHcvD` | Yes | PASS |
| 6 | `AmInHcvD` | Yes | PASS |
| 7 | `AsPiHcvD` | Yes | PASS |
| 8 | `BlkHcvD` | Yes | PASS |
| 9 | `HspHcvD` | Yes | PASS |
| 10 | `U50HcvD` | Yes | PASS |
| 11 | `A50_74HcvD` | Yes | PASS |
| 12 | `O75HcvD` | Yes | PASS |
| 13 | `OdMortRt` | Yes | PASS |
| 14 | `MedPolProp` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, HcvD, MlHcvD, FlHcvD, AmInHcvD, AsPiHcvD, BlkHcvD, HspHcvD, U50HcvD, A50_74HcvD, O75HcvD, OdMortRt, MedPolProp
```

---

### `state-2016`

- **File:** `backend/oeps/data/tables/state-2016.csv`
- **Rows:** 51
- **Columns:** 14

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `HcvD` | Yes | PASS |
| 4 | `MlHcvD` | Yes | PASS |
| 5 | `FlHcvD` | Yes | PASS |
| 6 | `AmInHcvD` | Yes | PASS |
| 7 | `AsPiHcvD` | Yes | PASS |
| 8 | `BlkHcvD` | Yes | PASS |
| 9 | `HspHcvD` | Yes | PASS |
| 10 | `U50HcvD` | Yes | PASS |
| 11 | `A50_74HcvD` | Yes | PASS |
| 12 | `O75HcvD` | Yes | PASS |
| 13 | `OdMortRt` | Yes | PASS |
| 14 | `MedPolProp` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, HcvD, MlHcvD, FlHcvD, AmInHcvD, AsPiHcvD, BlkHcvD, HspHcvD, U50HcvD, A50_74HcvD, O75HcvD, OdMortRt, MedPolProp
```

---

### `state-2017`

- **File:** `backend/oeps/data/tables/state-2017.csv`
- **Rows:** 51
- **Columns:** 53

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `AnyGslDt` | Yes | EMPTY |
| 4 | `GslArrDt` | Yes | EMPTY |
| 5 | `AnyGslFr` | Yes | PASS |
| 6 | `GslArrFr` | Yes | PASS |
| 7 | `MdMarijLaw` | Yes | PASS |
| 8 | `AnyNalxDt` | Yes | EMPTY |
| 9 | `NalxPrStDt` | Yes | EMPTY |
| 10 | `NalxPresDt` | Yes | EMPTY |
| 11 | `AnyNalxFr` | Yes | PASS |
| 12 | `NalxPrStFr` | Yes | PASS |
| 13 | `NalxPresFr` | Yes | PASS |
| 14 | `AnyPdmpFr` | Yes | PASS |
| 15 | `AnyPdmphFr` | Yes | PASS |
| 16 | `OpPdmpFr` | Yes | PASS |
| 17 | `MsAcPdmpFr` | Yes | PASS |
| 18 | `ElcPdmpFr` | Yes | PASS |
| 19 | `AnyPdmpDt` | Yes | EMPTY |
| 20 | `AnyPdmphDt` | Yes | EMPTY |
| 21 | `OpPdmpDt` | Yes | EMPTY |
| 22 | `MsAcPdmpDt` | Yes | EMPTY |
| 23 | `ElcPdmpDt` | Yes | EMPTY |
| 24 | `TotHcv` | Yes | PASS |
| 25 | `MlHcv` | Yes | PASS |
| 26 | `FmHcv` | Yes | PASS |
| 27 | `Un50Hcv` | Yes | PASS |
| 28 | `A50_74Hcv` | Yes | PASS |
| 29 | `Ov75Hcv` | Yes | PASS |
| 30 | `BlkHcv` | Yes | PASS |
| 31 | `NonBlkHcv` | Yes | PASS |
| 32 | `HcvD` | Yes | PASS |
| 33 | `MlHcvD` | Yes | PASS |
| 34 | `FlHcvD` | Yes | PASS |
| 35 | `AmInHcvD` | Yes | PASS |
| 36 | `AsPiHcvD` | Yes | PASS |
| 37 | `BlkHcvD` | Yes | PASS |
| 38 | `HspHcvD` | Yes | PASS |
| 39 | `U50HcvD` | Yes | PASS |
| 40 | `A50_74HcvD` | Yes | PASS |
| 41 | `O75HcvD` | Yes | PASS |
| 42 | `AvHcvD` | Yes | PASS |
| 43 | `AvMlHcvD` | Yes | PASS |
| 44 | `AvFlHcvD` | Yes | PASS |
| 45 | `AvAmInHcvD` | Yes | PASS |
| 46 | `AvAsPiHcvD` | Yes | PASS |
| 47 | `AvBlkHcvD` | Yes | PASS |
| 48 | `AvHspHcvD` | Yes | PASS |
| 49 | `AvU50HcvD` | Yes | PASS |
| 50 | `AvA50_74HcvD` | Yes | PASS |
| 51 | `AvO75HcvD` | Yes | PASS |
| 52 | `OdMortRt` | Yes | PASS |
| 53 | `MedPolProp` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, AnyGslDt, GslArrDt, AnyGslFr, GslArrFr, MdMarijLaw, AnyNalxDt, NalxPrStDt, NalxPresDt, AnyNalxFr, NalxPrStFr, NalxPresFr, AnyPdmpFr, AnyPdmphFr, OpPdmpFr, MsAcPdmpFr, ElcPdmpFr, AnyPdmpDt, AnyPdmphDt, OpPdmpDt, MsAcPdmpDt, ElcPdmpDt, TotHcv, MlHcv, FmHcv, Un50Hcv, A50_74Hcv, Ov75Hcv, BlkHcv, NonBlkHcv, HcvD, MlHcvD, FlHcvD, AmInHcvD, AsPiHcvD, BlkHcvD, HspHcvD, U50HcvD, A50_74HcvD, O75HcvD, AvHcvD, AvMlHcvD, AvFlHcvD, AvAmInHcvD, AvAsPiHcvD, AvBlkHcvD, AvHspHcvD, AvU50HcvD, AvA50_74HcvD, AvO75HcvD, OdMortRt, MedPolProp
```

---

### `state-2018`

- **File:** `backend/oeps/data/tables/state-2018.csv`
- **Rows:** 51
- **Columns:** 120

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `TotTracts` | Yes | PASS |
| 4 | `AreaSqMi` | Yes | PASS |
| 5 | `StateArea` | Yes | PASS |
| 6 | `TotPop` | Yes | WARN |
| 7 | `Age15_44` | Yes | FAIL |
| 8 | `Ovr65P` | Yes | PASS |
| 9 | `TotPopHh` | Yes | WARN |
| 10 | `NonRelFhhP` | Yes | PASS |
| 11 | `NonRelNfhhP` | Yes | PASS |
| 12 | `DisbP` | Yes | PASS |
| 13 | `WhiteP` | Yes | PASS |
| 14 | `BlackP` | Yes | PASS |
| 15 | `HispP` | Yes | PASS |
| 16 | `AmIndP` | Yes | PASS |
| 17 | `AsianP` | Yes | PASS |
| 18 | `PacIsP` | Yes | PASS |
| 19 | `OtherP` | Yes | PASS |
| 20 | `DsmBlk` | Yes | PASS |
| 21 | `IntrBlkWht` | Yes | PASS |
| 22 | `IsoBlk` | Yes | PASS |
| 23 | `DsmHsp` | Yes | PASS |
| 24 | `IntrHspWht` | Yes | PASS |
| 25 | `IsoHsp` | Yes | PASS |
| 26 | `DsmAs` | Yes | PASS |
| 27 | `IntrAsWht` | Yes | PASS |
| 28 | `IsoAs` | Yes | PASS |
| 29 | `TotVetPop` | Yes | WARN |
| 30 | `VetP` | Yes | PASS |
| 31 | `AlcTot` | Yes | PASS |
| 32 | `AlcDens` | Yes | PASS |
| 33 | `AlcPerCap` | Yes | PASS |
| 34 | `TotUnits` | Yes | FAIL |
| 35 | `VacantP` | Yes | PASS |
| 36 | `MobileP` | Yes | PASS |
| 37 | `LngTermP` | Yes | PASS |
| 38 | `RentalP` | Yes | PASS |
| 39 | `UnitDens` | Yes | PASS |
| 40 | `Ndvi` | Yes | PASS |
| 41 | `PovP` | Yes | PASS |
| 42 | `UnempP` | Yes | PASS |
| 43 | `MedInc` | Yes | PASS |
| 44 | `PciE` | Yes | PASS |
| 45 | `ForDqP` | Yes | PASS |
| 46 | `ForDqTot` | Yes | PASS |
| 47 | `GiniCoeff` | Yes | PASS |
| 48 | `TotWrkE` | Yes | FAIL |
| 49 | `HghRskP` | Yes | PASS |
| 50 | `HltCrP` | Yes | PASS |
| 51 | `RetailP` | Yes | PASS |
| 52 | `EssnWrkE` | Yes | FAIL |
| 53 | `EssnWrkP` | Yes | PASS |
| 54 | `MedcdExp` | Yes | WARN |
| 55 | `TradFedExp` | Yes | WARN |
| 56 | `TradSttExp` | Yes | WARN |
| 57 | `ExpnFedExp` | Yes | WARN |
| 58 | `ExpnSttExp` | Yes | WARN |
| 59 | `OdMortRt` | Yes | PASS |
| 60 | `HcvD` | Yes | PASS |
| 61 | `MlHcvD` | Yes | PASS |
| 62 | `FlHcvD` | Yes | PASS |
| 63 | `U50HcvD` | Yes | PASS |
| 64 | `A50_74HcvD` | Yes | PASS |
| 65 | `O75HcvD` | Yes | PASS |
| 66 | `AmInHcvD` | Yes | PASS |
| 67 | `AsHcvD` | Yes | PASS |
| 68 | `NhPiHcvD` | Yes | PASS |
| 69 | `BlkHcvD` | Yes | PASS |
| 70 | `WhtHcvD` | Yes | PASS |
| 71 | `MulHcvD` | Yes | PASS |
| 72 | `HspHcvD` | Yes | PASS |
| 73 | `MdMarijLaw` | Yes | PASS |
| 74 | `AnyNalxDt` | Yes | EMPTY |
| 75 | `NalxPrStDt` | Yes | EMPTY |
| 76 | `NalxPresDt` | Yes | EMPTY |
| 77 | `AnyNalxFr` | Yes | PASS |
| 78 | `NalxPrStFr` | Yes | PASS |
| 79 | `NalxPresFr` | Yes | PASS |
| 80 | `AnyPdmpFr` | Yes | PASS |
| 81 | `AnyPdmphFr` | Yes | PASS |
| 82 | `OpPdmpFr` | Yes | PASS |
| 83 | `MsAcPdmpFr` | Yes | PASS |
| 84 | `ElcPdmpFr` | Yes | PASS |
| 85 | `AnyPdmpDt` | Yes | EMPTY |
| 86 | `AnyPdmphDt` | Yes | EMPTY |
| 87 | `OpPdmpDt` | Yes | EMPTY |
| 88 | `MsAcPdmpDt` | Yes | EMPTY |
| 89 | `ElcPdmpDt` | Yes | EMPTY |
| 90 | `MaleP` | Yes | PASS |
| 91 | `FemP` | Yes | PASS |
| 92 | `Ovr16P` | Yes | PASS |
| 93 | `Ovr18P` | Yes | PASS |
| 94 | `Ovr21P` | Yes | PASS |
| 95 | `SRatio` | Yes | PASS |
| 96 | `SRatio18` | Yes | PASS |
| 97 | `SRatio65` | Yes | PASS |
| 98 | `WhiteE` | Yes | PASS |
| 99 | `AsianE` | Yes | PASS |
| 100 | `PacIsE` | Yes | PASS |
| 101 | `HisE` | Yes | PASS |
| 102 | `AmIndE` | Yes | PASS |
| 103 | `TwoRaceE` | Yes | PASS |
| 104 | `OtherE` | Yes | FAIL |
| 105 | `SomeCollegeP` | Yes | PASS |
| 106 | `EduNoHsP` | Yes | PASS |
| 107 | `EduHsP` | Yes | PASS |
| 108 | `BachelorsP` | Yes | PASS |
| 109 | `GradSclP` | Yes | PASS |
| 110 | `ChildrenP` | Yes | PASS |
| 111 | `Ovr16` | Yes | PASS |
| 112 | `Ovr18` | Yes | PASS |
| 113 | `Ovr21` | Yes | PASS |
| 114 | `Ovr65` | Yes | FAIL |
| 115 | `Age15_44P` | Yes | PASS |
| 116 | `BlackE` | Yes | PASS |
| 117 | `HisP` | Yes | PASS |
| 118 | `TwoRaceP` | Yes | PASS |
| 119 | `EngProf` | Yes | PASS |
| 120 | `MedPolProp` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, TotTracts, AreaSqMi, StateArea, TotPop, Age15_44, Ovr65P, TotPopHh, NonRelFhhP, NonRelNfhhP, DisbP, WhiteP, BlackP, HispP, AmIndP, AsianP, PacIsP, OtherP, DsmBlk, IntrBlkWht, IsoBlk, DsmHsp, IntrHspWht, IsoHsp, DsmAs, IntrAsWht, IsoAs, TotVetPop, VetP, AlcTot, AlcDens, AlcPerCap, TotUnits, VacantP, MobileP, LngTermP, RentalP, UnitDens, Ndvi, PovP, UnempP, MedInc, PciE, ForDqP, ForDqTot, GiniCoeff, TotWrkE, HghRskP, HltCrP, RetailP, EssnWrkE, EssnWrkP, MedcdExp, TradFedExp, TradSttExp, ExpnFedExp, ExpnSttExp, OdMortRt, HcvD, MlHcvD, FlHcvD, U50HcvD, A50_74HcvD, O75HcvD, AmInHcvD, AsHcvD, NhPiHcvD, BlkHcvD, WhtHcvD, MulHcvD, HspHcvD, MdMarijLaw, AnyNalxDt, NalxPrStDt, NalxPresDt, AnyNalxFr, NalxPrStFr, NalxPresFr, AnyPdmpFr, AnyPdmphFr, OpPdmpFr, MsAcPdmpFr, ElcPdmpFr, AnyPdmpDt, AnyPdmphDt, OpPdmpDt, MsAcPdmpDt, ElcPdmpDt, MaleP, FemP, Ovr16P, Ovr18P, Ovr21P, SRatio, SRatio18, SRatio65, WhiteE, AsianE, PacIsE, HisE, AmIndE, TwoRaceE, OtherE, SomeCollegeP, EduNoHsP, EduHsP, BachelorsP, GradSclP, ChildrenP, Ovr16, Ovr18, Ovr21, Ovr65, Age15_44P, BlackE, HisP, TwoRaceP, EngProf, MedPolProp
```

---

### `state-2019`

- **File:** `backend/oeps/data/tables/state-2019.csv`
- **Rows:** 51
- **Columns:** 54

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `RxCtTmDr` | Yes | PASS |
| 4 | `RxAvTmDr` | Yes | PASS |
| 5 | `RxTmDrP` | Yes | WARN |
| 6 | `NoIntP` | Yes | PASS |
| 7 | `MedcdExp` | Yes | WARN |
| 8 | `ExpSsp` | Yes | PASS |
| 9 | `NoPrphLw` | Yes | PASS |
| 10 | `NtPrFrDsSy` | Yes | PASS |
| 11 | `PrExcInj` | Yes | PASS |
| 12 | `PrNtRefInj` | Yes | PASS |
| 13 | `NoLwRmUnc` | Yes | PASS |
| 14 | `OdMortRt` | Yes | PASS |
| 15 | `AnyGslDt` | Yes | EMPTY |
| 16 | `GslArrDt` | Yes | EMPTY |
| 17 | `AnyGslFr` | Yes | PASS |
| 18 | `GslArrFr` | Yes | PASS |
| 19 | `HcvD` | Yes | PASS |
| 20 | `MlHcvD` | Yes | PASS |
| 21 | `FlHcvD` | Yes | PASS |
| 22 | `U50HcvD` | Yes | PASS |
| 23 | `A50_74HcvD` | Yes | PASS |
| 24 | `O75HcvD` | Yes | PASS |
| 25 | `AmInHcvD` | Yes | PASS |
| 26 | `AsHcvD` | Yes | PASS |
| 27 | `NhPiHcvD` | Yes | PASS |
| 28 | `BlkHcvD` | Yes | PASS |
| 29 | `WhtHcvD` | Yes | PASS |
| 30 | `MulHcvD` | Yes | PASS |
| 31 | `HspHcvD` | Yes | PASS |
| 32 | `MdMarijLaw` | Yes | PASS |
| 33 | `AnyNalxDt` | Yes | EMPTY |
| 34 | `NalxPrStDt` | Yes | EMPTY |
| 35 | `NalxPresDt` | Yes | EMPTY |
| 36 | `AnyNalxFr` | Yes | PASS |
| 37 | `NalxPrStFr` | Yes | PASS |
| 38 | `NalxPresFr` | Yes | PASS |
| 39 | `AnyPdmpFr` | Yes | PASS |
| 40 | `AnyPdmphFr` | Yes | PASS |
| 41 | `OpPdmpFr` | Yes | PASS |
| 42 | `MsAcPdmpFr` | Yes | PASS |
| 43 | `ElcPdmpFr` | Yes | PASS |
| 44 | `AnyPdmpDt` | Yes | EMPTY |
| 45 | `AnyPdmphDt` | Yes | EMPTY |
| 46 | `OpPdmpDt` | Yes | EMPTY |
| 47 | `MsAcPdmpDt` | Yes | EMPTY |
| 48 | `ElcPdmpDt` | Yes | EMPTY |
| 49 | `PlcFyrExp` | Yes | WARN |
| 50 | `CrrctExp` | Yes | WARN |
| 51 | `HlthExp` | Yes | WARN |
| 52 | `WlfrExp` | Yes | WARN |
| 53 | `MedPolProp` | Yes | PASS |
| 54 | `MedPolP5Yr` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, RxCtTmDr, RxAvTmDr, RxTmDrP, NoIntP, MedcdExp, ExpSsp, NoPrphLw, NtPrFrDsSy, PrExcInj, PrNtRefInj, NoLwRmUnc, OdMortRt, AnyGslDt, GslArrDt, AnyGslFr, GslArrFr, HcvD, MlHcvD, FlHcvD, U50HcvD, A50_74HcvD, O75HcvD, AmInHcvD, AsHcvD, NhPiHcvD, BlkHcvD, WhtHcvD, MulHcvD, HspHcvD, MdMarijLaw, AnyNalxDt, NalxPrStDt, NalxPresDt, AnyNalxFr, NalxPrStFr, NalxPresFr, AnyPdmpFr, AnyPdmphFr, OpPdmpFr, MsAcPdmpFr, ElcPdmpFr, AnyPdmpDt, AnyPdmphDt, OpPdmpDt, MsAcPdmpDt, ElcPdmpDt, PlcFyrExp, CrrctExp, HlthExp, WlfrExp, MedPolProp, MedPolP5Yr
```

---

### `state-2020`

- **File:** `backend/oeps/data/tables/state-2020.csv`
- **Rows:** 51
- **Columns:** 66

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `FqhcCtTmDr` | Yes | PASS |
| 4 | `FqhcAvTmDr` | Yes | PASS |
| 5 | `FqhcTmDrP` | Yes | WARN |
| 6 | `CntBupT` | Yes | PASS |
| 7 | `CntMetT` | Yes | PASS |
| 8 | `CntNaltT` | Yes | PASS |
| 9 | `AvBupTime` | Yes | PASS |
| 10 | `AvMetTime` | Yes | PASS |
| 11 | `AvNaltTime` | Yes | PASS |
| 12 | `PctBupT` | Yes | WARN |
| 13 | `PctMetT` | Yes | WARN |
| 14 | `PctNaltT` | Yes | WARN |
| 15 | `MhCtTmDr` | Yes | PASS |
| 16 | `MhAvTmDr` | Yes | PASS |
| 17 | `MhTmDrP` | Yes | WARN |
| 18 | `SutpCtTmDr` | Yes | PASS |
| 19 | `SutpAvTmDr` | Yes | PASS |
| 20 | `SutpTmDrP` | Yes | WARN |
| 21 | `HospCtTmDr` | Yes | PASS |
| 22 | `HospAvTmDr` | Yes | PASS |
| 23 | `HospTmDrP` | Yes | WARN |
| 24 | `OpRxRt` | Yes | PASS |
| 25 | `PrMsuseP` | Yes | PASS |
| 26 | `OdMortRt` | Yes | PASS |
| 27 | `OdMortRtAv` | Yes | PASS |
| 28 | `AnyGslDt` | Yes | EMPTY |
| 29 | `GslArrDt` | Yes | EMPTY |
| 30 | `AnyGslFr` | Yes | PASS |
| 31 | `GslArrFr` | Yes | PASS |
| 32 | `HcvD` | Yes | PASS |
| 33 | `MlHcvD` | Yes | PASS |
| 34 | `FlHcvD` | Yes | PASS |
| 35 | `U50HcvD` | Yes | PASS |
| 36 | `A50_74HcvD` | Yes | PASS |
| 37 | `O75HcvD` | Yes | PASS |
| 38 | `AmInHcvD` | Yes | PASS |
| 39 | `AsHcvD` | Yes | PASS |
| 40 | `NhPiHcvD` | Yes | PASS |
| 41 | `BlkHcvD` | Yes | PASS |
| 42 | `WhtHcvD` | Yes | PASS |
| 43 | `MulHcvD` | Yes | PASS |
| 44 | `HspHcvD` | Yes | PASS |
| 45 | `MdMarijLaw` | Yes | PASS |
| 46 | `AnyNalxDt` | Yes | EMPTY |
| 47 | `NalxPrStDt` | Yes | EMPTY |
| 48 | `NalxPresDt` | Yes | EMPTY |
| 49 | `AnyNalxFr` | Yes | PASS |
| 50 | `NalxPrStFr` | Yes | PASS |
| 51 | `NalxPresFr` | Yes | PASS |
| 52 | `AnyPdmpFr` | Yes | PASS |
| 53 | `AnyPdmphFr` | Yes | PASS |
| 54 | `OpPdmpFr` | Yes | PASS |
| 55 | `MsAcPdmpFr` | Yes | PASS |
| 56 | `ElcPdmpFr` | Yes | PASS |
| 57 | `AnyPdmpDt` | Yes | EMPTY |
| 58 | `AnyPdmphDt` | Yes | EMPTY |
| 59 | `OpPdmpDt` | Yes | EMPTY |
| 60 | `MsAcPdmpDt` | Yes | EMPTY |
| 61 | `ElcPdmpDt` | Yes | EMPTY |
| 62 | `PlcFyrExp` | Yes | WARN |
| 63 | `CrrctExp` | Yes | WARN |
| 64 | `HlthExp` | Yes | WARN |
| 65 | `WlfrExp` | Yes | WARN |
| 66 | `MedPolProp` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, FqhcCtTmDr, FqhcAvTmDr, FqhcTmDrP, CntBupT, CntMetT, CntNaltT, AvBupTime, AvMetTime, AvNaltTime, PctBupT, PctMetT, PctNaltT, MhCtTmDr, MhAvTmDr, MhTmDrP, SutpCtTmDr, SutpAvTmDr, SutpTmDrP, HospCtTmDr, HospAvTmDr, HospTmDrP, OpRxRt, PrMsuseP, OdMortRt, OdMortRtAv, AnyGslDt, GslArrDt, AnyGslFr, GslArrFr, HcvD, MlHcvD, FlHcvD, U50HcvD, A50_74HcvD, O75HcvD, AmInHcvD, AsHcvD, NhPiHcvD, BlkHcvD, WhtHcvD, MulHcvD, HspHcvD, MdMarijLaw, AnyNalxDt, NalxPrStDt, NalxPresDt, AnyNalxFr, NalxPrStFr, NalxPresFr, AnyPdmpFr, AnyPdmphFr, OpPdmpFr, MsAcPdmpFr, ElcPdmpFr, AnyPdmpDt, AnyPdmphDt, OpPdmpDt, MsAcPdmpDt, ElcPdmpDt, PlcFyrExp, CrrctExp, HlthExp, WlfrExp, MedPolProp
```

---

### `state-2021`

- **File:** `backend/oeps/data/tables/state-2021.csv`
- **Rows:** 51
- **Columns:** 45

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `OtpCtTmDr` | Yes | PASS |
| 4 | `OtpAvTmDr` | Yes | PASS |
| 5 | `OtpTmDrP` | Yes | WARN |
| 6 | `AnyGslDt` | Yes | EMPTY |
| 7 | `GslArrDt` | Yes | EMPTY |
| 8 | `AnyGslFr` | Yes | PASS |
| 9 | `GslArrFr` | Yes | PASS |
| 10 | `HcvD` | Yes | PASS |
| 11 | `MlHcvD` | Yes | PASS |
| 12 | `FlHcvD` | Yes | PASS |
| 13 | `U50HcvD` | Yes | PASS |
| 14 | `A50_74HcvD` | Yes | PASS |
| 15 | `O75HcvD` | Yes | PASS |
| 16 | `AmInHcvD` | Yes | PASS |
| 17 | `AsHcvD` | Yes | PASS |
| 18 | `NhPiHcvD` | Yes | PASS |
| 19 | `BlkHcvD` | Yes | PASS |
| 20 | `WhtHcvD` | Yes | PASS |
| 21 | `MulHcvD` | Yes | PASS |
| 22 | `HspHcvD` | Yes | PASS |
| 23 | `MdMarijLaw` | Yes | PASS |
| 24 | `AnyNalxDt` | Yes | EMPTY |
| 25 | `NalxPrStDt` | Yes | EMPTY |
| 26 | `NalxPresDt` | Yes | EMPTY |
| 27 | `AnyNalxFr` | Yes | PASS |
| 28 | `NalxPrStFr` | Yes | PASS |
| 29 | `NalxPresFr` | Yes | PASS |
| 30 | `OdMortRt` | Yes | PASS |
| 31 | `AnyPdmpFr` | Yes | PASS |
| 32 | `AnyPdmphFr` | Yes | PASS |
| 33 | `OpPdmpFr` | Yes | PASS |
| 34 | `MsAcPdmpFr` | Yes | PASS |
| 35 | `ElcPdmpFr` | Yes | PASS |
| 36 | `AnyPdmpDt` | Yes | EMPTY |
| 37 | `AnyPdmphDt` | Yes | EMPTY |
| 38 | `OpPdmpDt` | Yes | EMPTY |
| 39 | `MsAcPdmpDt` | Yes | EMPTY |
| 40 | `ElcPdmpDt` | Yes | EMPTY |
| 41 | `PlcFyrExp` | Yes | WARN |
| 42 | `CrrctExp` | Yes | WARN |
| 43 | `HlthExp` | Yes | WARN |
| 44 | `WlfrExp` | Yes | WARN |
| 45 | `MedPolProp` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, OtpCtTmDr, OtpAvTmDr, OtpTmDrP, AnyGslDt, GslArrDt, AnyGslFr, GslArrFr, HcvD, MlHcvD, FlHcvD, U50HcvD, A50_74HcvD, O75HcvD, AmInHcvD, AsHcvD, NhPiHcvD, BlkHcvD, WhtHcvD, MulHcvD, HspHcvD, MdMarijLaw, AnyNalxDt, NalxPrStDt, NalxPresDt, AnyNalxFr, NalxPrStFr, NalxPresFr, OdMortRt, AnyPdmpFr, AnyPdmphFr, OpPdmpFr, MsAcPdmpFr, ElcPdmpFr, AnyPdmpDt, AnyPdmphDt, OpPdmpDt, MsAcPdmpDt, ElcPdmpDt, PlcFyrExp, CrrctExp, HlthExp, WlfrExp, MedPolProp
```

---

### `state-2022`

- **File:** `backend/oeps/data/tables/state-2022.csv`
- **Rows:** 51
- **Columns:** 64

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `ParkArea` | Yes | PASS |
| 4 | `HcvD` | Yes | PASS |
| 5 | `MlHcvD` | Yes | PASS |
| 6 | `FlHcvD` | Yes | PASS |
| 7 | `U50HcvD` | Yes | PASS |
| 8 | `A50_74HcvD` | Yes | PASS |
| 9 | `O75HcvD` | Yes | PASS |
| 10 | `AmInHcvD` | Yes | PASS |
| 11 | `AsHcvD` | Yes | PASS |
| 12 | `NhPiHcvD` | Yes | PASS |
| 13 | `BlkHcvD` | Yes | PASS |
| 14 | `WhtHcvD` | Yes | PASS |
| 15 | `MulHcvD` | Yes | PASS |
| 16 | `HspHcvD` | Yes | PASS |
| 17 | `AvHcvD` | Yes | PASS |
| 18 | `AvMlHcvD` | Yes | PASS |
| 19 | `AvFlHcvD` | Yes | FAIL |
| 20 | `AvU50HcvD` | Yes | PASS |
| 21 | `AvA50_74HcvD` | Yes | PASS |
| 22 | `AvO75HcvD` | Yes | PASS |
| 23 | `AvAmInHcvD` | Yes | PASS |
| 24 | `AvAsHcvD` | Yes | PASS |
| 25 | `AvNhPiHcvD` | Yes | PASS |
| 26 | `AvBlkHcvD` | Yes | PASS |
| 27 | `AvWhHcvD` | Yes | PASS |
| 28 | `AvMulHcvD` | Yes | PASS |
| 29 | `AvHspHcvD` | Yes | PASS |
| 30 | `MdMarijLaw` | Yes | PASS |
| 31 | `AnyNalxDt` | Yes | EMPTY |
| 32 | `NalxPrStDt` | Yes | EMPTY |
| 33 | `NalxPresDt` | Yes | EMPTY |
| 34 | `AnyNalxFr` | Yes | PASS |
| 35 | `NalxPrStFr` | Yes | PASS |
| 36 | `NalxPresFr` | Yes | PASS |
| 37 | `OdMortRt` | Yes | PASS |
| 38 | `OpRxRt` | Yes | PASS |
| 39 | `PrMsuseP` | Yes | PASS |
| 40 | `AnyPdmpFr` | Yes | PASS |
| 41 | `AnyPdmphFr` | Yes | PASS |
| 42 | `OpPdmpFr` | Yes | PASS |
| 43 | `MsAcPdmpFr` | Yes | PASS |
| 44 | `ElcPdmpFr` | Yes | PASS |
| 45 | `AnyPdmpDt` | Yes | EMPTY |
| 46 | `AnyPdmphDt` | Yes | EMPTY |
| 47 | `OpPdmpDt` | Yes | EMPTY |
| 48 | `MsAcPdmpDt` | Yes | EMPTY |
| 49 | `ElcPdmpDt` | Yes | EMPTY |
| 50 | `PlcFyrExp` | Yes | WARN |
| 51 | `CrrctExp` | Yes | WARN |
| 52 | `HlthExp` | Yes | WARN |
| 53 | `WlfrExp` | Yes | WARN |
| 54 | `MedPolProp` | Yes | PASS |
| 55 | `TtlPrPpr` | Yes | PASS |
| 56 | `TtlPrAPpr` | Yes | PASS |
| 57 | `TtlPrPp` | Yes | PASS |
| 58 | `TtlPrAPp` | Yes | PASS |
| 59 | `TtlJlPpr` | Yes | PASS |
| 60 | `TtlJlAdmr` | Yes | PASS |
| 61 | `TtlJlPrtr` | Yes | PASS |
| 62 | `TtlJlPp` | Yes | PASS |
| 63 | `TtlJlAdm` | Yes | PASS |
| 64 | `TtlJlPrt` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, ParkArea, HcvD, MlHcvD, FlHcvD, U50HcvD, A50_74HcvD, O75HcvD, AmInHcvD, AsHcvD, NhPiHcvD, BlkHcvD, WhtHcvD, MulHcvD, HspHcvD, AvHcvD, AvMlHcvD, AvFlHcvD, AvU50HcvD, AvA50_74HcvD, AvO75HcvD, AvAmInHcvD, AvAsHcvD, AvNhPiHcvD, AvBlkHcvD, AvWhHcvD, AvMulHcvD, AvHspHcvD, MdMarijLaw, AnyNalxDt, NalxPrStDt, NalxPresDt, AnyNalxFr, NalxPrStFr, NalxPresFr, OdMortRt, OpRxRt, PrMsuseP, AnyPdmpFr, AnyPdmphFr, OpPdmpFr, MsAcPdmpFr, ElcPdmpFr, AnyPdmpDt, AnyPdmphDt, OpPdmpDt, MsAcPdmpDt, ElcPdmpDt, PlcFyrExp, CrrctExp, HlthExp, WlfrExp, MedPolProp, TtlPrPpr, TtlPrAPpr, TtlPrPp, TtlPrAPp, TtlJlPpr, TtlJlAdmr, TtlJlPrtr, TtlJlPp, TtlJlAdm, TtlJlPrt
```

---

### `state-2023`

- **File:** `backend/oeps/data/tables/state-2023.csv`
- **Rows:** 51
- **Columns:** 71

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `MdMarijLaw` | Yes | PASS |
| 4 | `AnyPdmpFr` | Yes | PASS |
| 5 | `AnyPdmphFr` | Yes | PASS |
| 6 | `OpPdmpFr` | Yes | PASS |
| 7 | `MsAcPdmpFr` | Yes | PASS |
| 8 | `ElcPdmpFr` | Yes | PASS |
| 9 | `AnyPdmpDt` | Yes | EMPTY |
| 10 | `AnyPdmphDt` | Yes | EMPTY |
| 11 | `OpPdmpDt` | Yes | EMPTY |
| 12 | `MsAcPdmpDt` | Yes | EMPTY |
| 13 | `ElcPdmpDt` | Yes | EMPTY |
| 14 | `ExpnFedExp` | Yes | WARN |
| 15 | `ExpnSttExp` | Yes | WARN |
| 16 | `TradFedExp` | Yes | WARN |
| 17 | `TradSttExp` | Yes | WARN |
| 18 | `MedcdExp` | Yes | WARN |
| 19 | `TotPop` | Yes | WARN |
| 20 | `MaleP` | Yes | PASS |
| 21 | `FemP` | Yes | PASS |
| 22 | `Ovr16P` | Yes | PASS |
| 23 | `Ovr18P` | Yes | PASS |
| 24 | `Ovr21P` | Yes | PASS |
| 25 | `Ovr65P` | Yes | PASS |
| 26 | `SRatio` | Yes | PASS |
| 27 | `SRatio18` | Yes | PASS |
| 28 | `SRatio65` | Yes | PASS |
| 29 | `WhiteE` | Yes | PASS |
| 30 | `AsianE` | Yes | PASS |
| 31 | `PacIsE` | Yes | PASS |
| 32 | `HisE` | Yes | PASS |
| 33 | `AmIndE` | Yes | PASS |
| 34 | `TwoRaceE` | Yes | PASS |
| 35 | `OtherE` | Yes | WARN |
| 36 | `SomeCollegeP` | Yes | PASS |
| 37 | `EduNoHsP` | Yes | PASS |
| 38 | `EduHsP` | Yes | PASS |
| 39 | `BachelorsP` | Yes | PASS |
| 40 | `GradSclP` | Yes | PASS |
| 41 | `Ovr16` | Yes | PASS |
| 42 | `Ovr18` | Yes | PASS |
| 43 | `Ovr21` | Yes | PASS |
| 44 | `Ovr65` | Yes | FAIL |
| 45 | `BlackE` | Yes | PASS |
| 46 | `WhiteP` | Yes | PASS |
| 47 | `BlackP` | Yes | PASS |
| 48 | `AsianP` | Yes | PASS |
| 49 | `PacIsP` | Yes | PASS |
| 50 | `HisP` | Yes | PASS |
| 51 | `AmIndP` | Yes | PASS |
| 52 | `TwoRaceP` | Yes | PASS |
| 53 | `OtherP` | Yes | PASS |
| 54 | `EngProf` | Yes | PASS |
| 55 | `DsmBlk` | Yes | PASS |
| 56 | `IntrBlkWht` | Yes | PASS |
| 57 | `IsoBlk` | Yes | PASS |
| 58 | `DsmHsp` | Yes | PASS |
| 59 | `IntrHspWht` | Yes | PASS |
| 60 | `IsoHsp` | Yes | PASS |
| 61 | `DsmAs` | Yes | PASS |
| 62 | `IntrAsWht` | Yes | PASS |
| 63 | `IsoAs` | Yes | PASS |
| 64 | `EdBupPolP` | Yes | PASS |
| 65 | `PerImpBupP` | Yes | EMPTY |
| 66 | `BupPolP` | Yes | PASS |
| 67 | `MedPolProp` | Yes | PASS |
| 68 | `TtlJlPpr` | Yes | PASS |
| 69 | `TtlJlPrtr` | Yes | PASS |
| 70 | `TtlJlPp` | Yes | PASS |
| 71 | `TtlJlPrt` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, MdMarijLaw, AnyPdmpFr, AnyPdmphFr, OpPdmpFr, MsAcPdmpFr, ElcPdmpFr, AnyPdmpDt, AnyPdmphDt, OpPdmpDt, MsAcPdmpDt, ElcPdmpDt, ExpnFedExp, ExpnSttExp, TradFedExp, TradSttExp, MedcdExp, TotPop, MaleP, FemP, Ovr16P, Ovr18P, Ovr21P, Ovr65P, SRatio, SRatio18, SRatio65, WhiteE, AsianE, PacIsE, HisE, AmIndE, TwoRaceE, OtherE, SomeCollegeP, EduNoHsP, EduHsP, BachelorsP, GradSclP, Ovr16, Ovr18, Ovr21, Ovr65, BlackE, WhiteP, BlackP, AsianP, PacIsP, HisP, AmIndP, TwoRaceP, OtherP, EngProf, DsmBlk, IntrBlkWht, IsoBlk, DsmHsp, IntrHspWht, IsoHsp, DsmAs, IntrAsWht, IsoAs, EdBupPolP, PerImpBupP, BupPolP, MedPolProp, TtlJlPpr, TtlJlPrtr, TtlJlPp, TtlJlPrt
```

---

### `state-2024`

- **File:** `backend/oeps/data/tables/state-2024.csv`
- **Rows:** 56
- **Columns:** 9

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `EdBupPolP` | Yes | PASS |
| 4 | `PerImpBupP` | Yes | EMPTY |
| 5 | `BupPolP` | Yes | PASS |
| 6 | `MedPolProp` | Yes | PASS |
| 7 | `MedPolP5Yr` | Yes | PASS |
| 8 | `TtlPrPpr` | Yes | PASS |
| 9 | `TtlPrPp` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, EdBupPolP, PerImpBupP, BupPolP, MedPolProp, MedPolP5Yr, TtlPrPpr, TtlPrPp
```

---

### `state-2025`

- **File:** `backend/oeps/data/tables/state-2025.csv`
- **Rows:** 60
- **Columns:** 36

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `TlBupTmWk` | Yes | PASS |
| 4 | `TlBupTmBk` | Yes | PASS |
| 5 | `SmokeP` | Yes | WARN |
| 6 | `TotTracts` | Yes | PASS |
| 7 | `MetCtTmDr` | Yes | PASS |
| 8 | `MetCtTmDr2` | Yes | PASS |
| 9 | `MetTmDrP` | Yes | PASS |
| 10 | `MetTmDrP2` | Yes | PASS |
| 11 | `MetAvTmDr` | Yes | PASS |
| 12 | `MetAvTmDr2` | Yes | PASS |
| 13 | `BupCtTmDr` | Yes | PASS |
| 14 | `BupCtTmDr2` | Yes | PASS |
| 15 | `BupTmDrP` | Yes | PASS |
| 16 | `BupTmDrP2` | Yes | PASS |
| 17 | `BupAvTmDr` | Yes | PASS |
| 18 | `BupAvTmDr2` | Yes | PASS |
| 19 | `NaltCtTmDr` | Yes | PASS |
| 20 | `NaltCtTmDr2` | Yes | PASS |
| 21 | `NaltTmDrP` | Yes | PASS |
| 22 | `NaltTmDrP2` | Yes | PASS |
| 23 | `NaltAvTmDr` | Yes | PASS |
| 24 | `NaltAvTmDr2` | Yes | PASS |
| 25 | `OtpCtTmDr` | Yes | PASS |
| 26 | `OtpCtTmDr2` | Yes | PASS |
| 27 | `OtpTmDrP` | Yes | PASS |
| 28 | `OtpTmDrP2` | Yes | PASS |
| 29 | `OtpAvTmDr` | Yes | PASS |
| 30 | `OtpAvTmDr2` | Yes | PASS |
| 31 | `SutCtTmDr` | Yes | PASS |
| 32 | `SutCtTmDr2` | Yes | PASS |
| 33 | `SutTmDrP` | Yes | PASS |
| 34 | `SutTmDrP2` | Yes | PASS |
| 35 | `SutAvTmDr` | Yes | PASS |
| 36 | `SutAvTmDr2` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, TlBupTmWk, TlBupTmBk, SmokeP, TotTracts, MetCtTmDr, MetCtTmDr2, MetTmDrP, MetTmDrP2, MetAvTmDr, MetAvTmDr2, BupCtTmDr, BupCtTmDr2, BupTmDrP, BupTmDrP2, BupAvTmDr, BupAvTmDr2, NaltCtTmDr, NaltCtTmDr2, NaltTmDrP, NaltTmDrP2, NaltAvTmDr, NaltAvTmDr2, OtpCtTmDr, OtpCtTmDr2, OtpTmDrP, OtpTmDrP2, OtpAvTmDr, OtpAvTmDr2, SutCtTmDr, SutCtTmDr2, SutTmDrP, SutTmDrP2, SutAvTmDr, SutAvTmDr2
```

---

### `state-providers-2010`

- **File:** `backend/oeps/data/tables/state-providers-2010.csv`
- **Rows:** 56
- **Columns:** 4

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `TotPcp` | Yes | PASS |
| 4 | `TotSp` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, TotPcp, TotSp
```

---

### `tract-1980`

- **File:** `backend/oeps/data/tables/tract-1980.csv`
- **Rows:** 59187
- **Columns:** 42

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `TotPop` | Yes | PASS |
| 4 | `TotUnits` | Yes | PASS |
| 5 | `Age15_44` | Yes | FAIL |
| 6 | `Ovr65P` | Yes | PASS |
| 7 | `WhiteP` | Yes | PASS |
| 8 | `BlackP` | Yes | PASS |
| 9 | `HispP` | Yes | PASS |
| 10 | `AmIndP` | Yes | PASS |
| 11 | `AsianP` | Yes | PASS |
| 12 | `PacIsP` | Yes | PASS |
| 13 | `OtherP` | Yes | PASS |
| 14 | `PovP` | Yes | PASS |
| 15 | `UnempP` | Yes | PASS |
| 16 | `VacantP` | Yes | PASS |
| 17 | `MetRm30` | Yes | PASS |
| 18 | `MetRm60` | Yes | PASS |
| 19 | `MetRm90` | Yes | PASS |
| 20 | `Ovr18P` | Yes | WARN |
| 21 | `Ovr16P` | Yes | PASS |
| 22 | `Ovr21P` | Yes | PASS |
| 23 | `Age15_44P` | Yes | PASS |
| 24 | `MaleP` | Yes | PASS |
| 25 | `FemP` | Yes | PASS |
| 26 | `SRatio` | Yes | PASS |
| 27 | `SRatio18` | Yes | PASS |
| 28 | `SRatio65` | Yes | PASS |
| 29 | `EduNoHsP` | Yes | PASS |
| 30 | `EduHsP` | Yes | PASS |
| 31 | `SomeCollegeP` | Yes | PASS |
| 32 | `HisE` | Yes | PASS |
| 33 | `AmIndE` | Yes | PASS |
| 34 | `AsianE` | Yes | PASS |
| 35 | `PacIsE` | Yes | PASS |
| 36 | `WhiteE` | Yes | PASS |
| 37 | `BlackE` | Yes | PASS |
| 38 | `ChildrenP` | Yes | FAIL |
| 39 | `Ovr18` | Yes | PASS |
| 40 | `Ovr16` | Yes | PASS |
| 41 | `Ovr21` | Yes | PASS |
| 42 | `Ovr65` | Yes | FAIL |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, TotPop, TotUnits, Age15_44, Ovr65P, WhiteP, BlackP, HispP, AmIndP, AsianP, PacIsP, OtherP, PovP, UnempP, VacantP, MetRm30, MetRm60, MetRm90, Ovr18P, Ovr16P, Ovr21P, Age15_44P, MaleP, FemP, SRatio, SRatio18, SRatio65, EduNoHsP, EduHsP, SomeCollegeP, HisE, AmIndE, AsianE, PacIsE, WhiteE, BlackE, ChildrenP, Ovr18, Ovr16, Ovr21, Ovr65
```

---

### `tract-1990`

- **File:** `backend/oeps/data/tables/tract-1990.csv`
- **Rows:** 72692
- **Columns:** 45

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `TotPop` | Yes | PASS |
| 4 | `TotUnits` | Yes | PASS |
| 5 | `Age15_44` | Yes | FAIL |
| 6 | `Ovr65P` | Yes | PASS |
| 7 | `WhiteP` | Yes | PASS |
| 8 | `BlackP` | Yes | PASS |
| 9 | `HispP` | Yes | PASS |
| 10 | `AmIndP` | Yes | PASS |
| 11 | `AsianP` | Yes | PASS |
| 12 | `PacIsP` | Yes | PASS |
| 13 | `OtherP` | Yes | FAIL |
| 14 | `PovP` | Yes | PASS |
| 15 | `UnempP` | Yes | PASS |
| 16 | `VacantP` | Yes | PASS |
| 17 | `MetRm30` | Yes | PASS |
| 18 | `MetRm60` | Yes | PASS |
| 19 | `MetRm90` | Yes | PASS |
| 20 | `Ovr16P` | Yes | PASS |
| 21 | `Ovr18P` | Yes | PASS |
| 22 | `Ovr21P` | Yes | PASS |
| 23 | `Age15_44P` | Yes | PASS |
| 24 | `WhiteE` | Yes | PASS |
| 25 | `BlackE` | Yes | PASS |
| 26 | `MaleP` | Yes | PASS |
| 27 | `FemP` | Yes | PASS |
| 28 | `SRatio` | Yes | PASS |
| 29 | `SRatio18` | Yes | PASS |
| 30 | `SRatio65` | Yes | PASS |
| 31 | `HisE` | Yes | PASS |
| 32 | `HisP` | Yes | PASS |
| 33 | `AmIndE` | Yes | PASS |
| 34 | `AsianE` | Yes | PASS |
| 35 | `PacIsE` | Yes | PASS |
| 36 | `EduHsP` | Yes | PASS |
| 37 | `EduNoHsP` | Yes | FAIL |
| 38 | `BachelorsP` | Yes | PASS |
| 39 | `GradSclP` | Yes | PASS |
| 40 | `SomeCollegeP` | Yes | PASS |
| 41 | `ChildrenP` | Yes | FAIL |
| 42 | `Ovr16` | Yes | PASS |
| 43 | `Ovr18` | Yes | PASS |
| 44 | `Ovr21` | Yes | PASS |
| 45 | `Ovr65` | Yes | FAIL |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, TotPop, TotUnits, Age15_44, Ovr65P, WhiteP, BlackP, HispP, AmIndP, AsianP, PacIsP, OtherP, PovP, UnempP, VacantP, MetRm30, MetRm60, MetRm90, Ovr16P, Ovr18P, Ovr21P, Age15_44P, WhiteE, BlackE, MaleP, FemP, SRatio, SRatio18, SRatio65, HisE, HisP, AmIndE, AsianE, PacIsE, EduHsP, EduNoHsP, BachelorsP, GradSclP, SomeCollegeP, ChildrenP, Ovr16, Ovr18, Ovr21, Ovr65
```

---

### `tract-2000`

- **File:** `backend/oeps/data/tables/tract-2000.csv`
- **Rows:** 72692
- **Columns:** 46

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `TotPop` | Yes | PASS |
| 4 | `TotUnits` | Yes | PASS |
| 5 | `Age15_44` | Yes | FAIL |
| 6 | `Ovr65P` | Yes | PASS |
| 7 | `WhiteP` | Yes | PASS |
| 8 | `BlackP` | Yes | PASS |
| 9 | `HispP` | Yes | PASS |
| 10 | `AmIndP` | Yes | PASS |
| 11 | `AsianP` | Yes | PASS |
| 12 | `PacIsP` | Yes | PASS |
| 13 | `OtherP` | Yes | FAIL |
| 14 | `DisbP` | Yes | FAIL |
| 15 | `PovP` | Yes | PASS |
| 16 | `UnempP` | Yes | PASS |
| 17 | `VacantP` | Yes | PASS |
| 18 | `MetRm30` | Yes | PASS |
| 19 | `MetRm60` | Yes | PASS |
| 20 | `MetRm90` | Yes | PASS |
| 21 | `Ovr16P` | Yes | PASS |
| 22 | `Ovr18P` | Yes | PASS |
| 23 | `Ovr21P` | Yes | PASS |
| 24 | `Age15_44P` | Yes | PASS |
| 25 | `WhiteE` | Yes | PASS |
| 26 | `BlackE` | Yes | PASS |
| 27 | `MaleP` | Yes | PASS |
| 28 | `FemP` | Yes | PASS |
| 29 | `SRatio` | Yes | PASS |
| 30 | `SRatio18` | Yes | PASS |
| 31 | `SRatio65` | Yes | PASS |
| 32 | `HisE` | Yes | PASS |
| 33 | `HisP` | Yes | PASS |
| 34 | `AmIndE` | Yes | PASS |
| 35 | `AsianE` | Yes | PASS |
| 36 | `PacIsE` | Yes | PASS |
| 37 | `EduHsP` | Yes | PASS |
| 38 | `EduNoHsP` | Yes | PASS |
| 39 | `BachelorsP` | Yes | PASS |
| 40 | `GradSclP` | Yes | PASS |
| 41 | `SomeCollegeP` | Yes | PASS |
| 42 | `ChildrenP` | Yes | FAIL |
| 43 | `Ovr16` | Yes | PASS |
| 44 | `Ovr18` | Yes | PASS |
| 45 | `Ovr21` | Yes | PASS |
| 46 | `Ovr65` | Yes | FAIL |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, TotPop, TotUnits, Age15_44, Ovr65P, WhiteP, BlackP, HispP, AmIndP, AsianP, PacIsP, OtherP, DisbP, PovP, UnempP, VacantP, MetRm30, MetRm60, MetRm90, Ovr16P, Ovr18P, Ovr21P, Age15_44P, WhiteE, BlackE, MaleP, FemP, SRatio, SRatio18, SRatio65, HisE, HisP, AmIndE, AsianE, PacIsE, EduHsP, EduNoHsP, BachelorsP, GradSclP, SomeCollegeP, ChildrenP, Ovr16, Ovr18, Ovr21, Ovr65
```

---

### `tract-2010`

- **File:** `backend/oeps/data/tables/tract-2010.csv`
- **Rows:** 72611
- **Columns:** 48

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `TotPop` | Yes | PASS |
| 4 | `TotVetPop` | Yes | PASS |
| 5 | `TotUnits` | Yes | PASS |
| 6 | `WhiteP` | Yes | PASS |
| 7 | `BlackP` | Yes | PASS |
| 8 | `AmIndP` | Yes | PASS |
| 9 | `AsianP` | Yes | PASS |
| 10 | `PacIsP` | Yes | PASS |
| 11 | `OtherP` | Yes | PASS |
| 12 | `HispP` | Yes | PASS |
| 13 | `Ovr65P` | Yes | PASS |
| 14 | `Age15_44` | Yes | FAIL |
| 15 | `DisbP` | Yes | PASS |
| 16 | `VetP` | Yes | PASS |
| 17 | `UnempP` | Yes | PASS |
| 18 | `PovP` | Yes | PASS |
| 19 | `MedInc` | Yes | PASS |
| 20 | `PciE` | Yes | PASS |
| 21 | `GiniCoeff` | Yes | PASS |
| 22 | `VacantP` | Yes | PASS |
| 23 | `MetRm30` | Yes | PASS |
| 24 | `MetRm60` | Yes | PASS |
| 25 | `MetRm90` | Yes | PASS |
| 26 | `SomeCollegeP` | Yes | PASS |
| 27 | `EduNoHsP` | Yes | PASS |
| 28 | `EduHsP` | Yes | PASS |
| 29 | `BachelorsP` | Yes | PASS |
| 30 | `GradSclP` | Yes | PASS |
| 31 | `Ovr16P` | Yes | PASS |
| 32 | `Ovr18P` | Yes | PASS |
| 33 | `Ovr21P` | Yes | PASS |
| 34 | `SRatio` | Yes | PASS |
| 35 | `SRatio18` | Yes | PASS |
| 36 | `SRatio65` | Yes | PASS |
| 37 | `FemP` | Yes | PASS |
| 38 | `MaleP` | Yes | PASS |
| 39 | `WhiteE` | Yes | PASS |
| 40 | `BlackE` | Yes | PASS |
| 41 | `AmIndE` | Yes | PASS |
| 42 | `AsianE` | Yes | PASS |
| 43 | `PacIsE` | Yes | PASS |
| 44 | `OtherE` | Yes | PASS |
| 45 | `TwoRaceP` | Yes | PASS |
| 46 | `TwoRaceE` | Yes | PASS |
| 47 | `HisE` | Yes | PASS |
| 48 | `Age15_44P` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, TotPop, TotVetPop, TotUnits, WhiteP, BlackP, AmIndP, AsianP, PacIsP, OtherP, HispP, Ovr65P, Age15_44, DisbP, VetP, UnempP, PovP, MedInc, PciE, GiniCoeff, VacantP, MetRm30, MetRm60, MetRm90, SomeCollegeP, EduNoHsP, EduHsP, BachelorsP, GradSclP, Ovr16P, Ovr18P, Ovr21P, SRatio, SRatio18, SRatio65, FemP, MaleP, WhiteE, BlackE, AmIndE, AsianE, PacIsE, OtherE, TwoRaceP, TwoRaceE, HisE, Age15_44P
```

---

### `tract-2014`

- **File:** `backend/oeps/data/tables/tract-2014.csv`
- **Rows:** 72615
- **Columns:** 2

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS
```

---

### `tract-2018`

- **File:** `backend/oeps/data/tables/tract-2018.csv`
- **Rows:** 72615
- **Columns:** 79

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `AreaSqMi` | Yes | PASS |
| 4 | `TotPop` | Yes | PASS |
| 5 | `Age15_44` | Yes | FAIL |
| 6 | `Ovr65P` | Yes | PASS |
| 7 | `TotPopHh` | Yes | PASS |
| 8 | `NonRelFhhP` | Yes | PASS |
| 9 | `NonRelNfhhP` | Yes | PASS |
| 10 | `DisbP` | Yes | PASS |
| 11 | `WhiteP` | Yes | PASS |
| 12 | `BlackP` | Yes | PASS |
| 13 | `HispP` | Yes | PASS |
| 14 | `AmIndP` | Yes | PASS |
| 15 | `AsianP` | Yes | PASS |
| 16 | `PacIsP` | Yes | PASS |
| 17 | `OtherP` | Yes | PASS |
| 18 | `TotVetPop` | Yes | PASS |
| 19 | `VetP` | Yes | PASS |
| 20 | `AlcTot` | Yes | PASS |
| 21 | `AlcDens` | Yes | PASS |
| 22 | `AlcPerCap` | Yes | PASS |
| 23 | `TotUnits` | Yes | PASS |
| 24 | `VacantP` | Yes | PASS |
| 25 | `MobileP` | Yes | PASS |
| 26 | `LngTermP` | Yes | PASS |
| 27 | `RentalP` | Yes | PASS |
| 28 | `UnitDens` | Yes | PASS |
| 29 | `Ndvi` | Yes | FAIL |
| 30 | `PovP` | Yes | PASS |
| 31 | `UnempP` | Yes | PASS |
| 32 | `MedInc` | Yes | PASS |
| 33 | `PciE` | Yes | PASS |
| 34 | `ForDqP` | Yes | PASS |
| 35 | `ForDqTot` | Yes | PASS |
| 36 | `GiniCoeff` | Yes | PASS |
| 37 | `TotWrkE` | Yes | PASS |
| 38 | `HghRskP` | Yes | PASS |
| 39 | `HltCrP` | Yes | PASS |
| 40 | `RetailP` | Yes | PASS |
| 41 | `EssnWrkE` | Yes | PASS |
| 42 | `EssnWrkP` | Yes | PASS |
| 43 | `SviTh1` | Yes | PASS |
| 44 | `SviTh2` | Yes | PASS |
| 45 | `SviTh3` | Yes | PASS |
| 46 | `SviTh4` | Yes | PASS |
| 47 | `SviSmryRnk` | Yes | PASS |
| 48 | `MaleP` | Yes | PASS |
| 49 | `FemP` | Yes | PASS |
| 50 | `Ovr16P` | Yes | PASS |
| 51 | `Ovr18P` | Yes | PASS |
| 52 | `Ovr21P` | Yes | PASS |
| 53 | `SRatio` | Yes | PASS |
| 54 | `SRatio18` | Yes | PASS |
| 55 | `SRatio65` | Yes | PASS |
| 56 | `WhiteE` | Yes | PASS |
| 57 | `AsianE` | Yes | PASS |
| 58 | `PacIsE` | Yes | PASS |
| 59 | `HisE` | Yes | PASS |
| 60 | `AmIndE` | Yes | PASS |
| 61 | `TwoRaceE` | Yes | PASS |
| 62 | `OtherE` | Yes | PASS |
| 63 | `SomeCollegeP` | Yes | PASS |
| 64 | `EduNoHsP` | Yes | PASS |
| 65 | `EduHsP` | Yes | PASS |
| 66 | `BachelorsP` | Yes | PASS |
| 67 | `GradSclP` | Yes | PASS |
| 68 | `ChildrenP` | Yes | WARN |
| 69 | `Ovr16` | Yes | PASS |
| 70 | `Ovr18` | Yes | PASS |
| 71 | `Ovr21` | Yes | PASS |
| 72 | `Ovr65` | Yes | FAIL |
| 73 | `Age15_44P` | Yes | PASS |
| 74 | `BlackE` | Yes | PASS |
| 75 | `EngProf` | Yes | PASS |
| 76 | `MedHsgTen` | Yes | EMPTY |
| 77 | `LibPerCap` | Yes | PASS |
| 78 | `RlgPerCap` | Yes | PASS |
| 79 | `SocCapInd` | Yes | FAIL |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, AreaSqMi, TotPop, Age15_44, Ovr65P, TotPopHh, NonRelFhhP, NonRelNfhhP, DisbP, WhiteP, BlackP, HispP, AmIndP, AsianP, PacIsP, OtherP, TotVetPop, VetP, AlcTot, AlcDens, AlcPerCap, TotUnits, VacantP, MobileP, LngTermP, RentalP, UnitDens, Ndvi, PovP, UnempP, MedInc, PciE, ForDqP, ForDqTot, GiniCoeff, TotWrkE, HghRskP, HltCrP, RetailP, EssnWrkE, EssnWrkP, SviTh1, SviTh2, SviTh3, SviTh4, SviSmryRnk, MaleP, FemP, Ovr16P, Ovr18P, Ovr21P, SRatio, SRatio18, SRatio65, WhiteE, AsianE, PacIsE, HisE, AmIndE, TwoRaceE, OtherE, SomeCollegeP, EduNoHsP, EduHsP, BachelorsP, GradSclP, ChildrenP, Ovr16, Ovr18, Ovr21, Ovr65, Age15_44P, BlackE, EngProf, MedHsgTen, LibPerCap, RlgPerCap, SocCapInd
```

---

### `tract-2019`

- **File:** `backend/oeps/data/tables/tract-2019.csv`
- **Rows:** 72615
- **Columns:** 6

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `RxMinDis` | Yes | WARN |
| 4 | `RxTmDr` | Yes | WARN |
| 5 | `RxCntDr` | Yes | PASS |
| 6 | `NoIntP` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, RxMinDis, RxTmDr, RxCntDr, NoIntP
```

---

### `tract-2020`

- **File:** `backend/oeps/data/tables/tract-2020.csv`
- **Rows:** 95820
- **Columns:** 123

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `MetRm30` | Yes | PASS |
| 4 | `MetRm60` | Yes | PASS |
| 5 | `MetRm90` | Yes | PASS |
| 6 | `NaltRm30` | Yes | PASS |
| 7 | `NaltRm60` | Yes | PASS |
| 8 | `NaltRm90` | Yes | PASS |
| 9 | `BupRm30` | Yes | PASS |
| 10 | `BupRm60` | Yes | PASS |
| 11 | `BupRm90` | Yes | PASS |
| 12 | `FqhcMinDis` | Yes | WARN |
| 13 | `FqhcTmDr` | Yes | PASS |
| 14 | `FqhcCntDr` | Yes | PASS |
| 15 | `MoudMinDis` | Yes | PASS |
| 16 | `BupMinDis` | Yes | PASS |
| 17 | `BupTmDr` | Yes | PASS |
| 18 | `BupCntDr30` | Yes | WARN |
| 19 | `MetMinDis` | Yes | PASS |
| 20 | `MetTmDr` | Yes | PASS |
| 21 | `MetCntDr30` | Yes | PASS |
| 22 | `NaltMinDis` | Yes | PASS |
| 23 | `NaltTmDr` | Yes | PASS |
| 24 | `NaltCntDr30` | Yes | PASS |
| 25 | `BupTmWk` | Yes | WARN |
| 26 | `BupCntWk60` | Yes | PASS |
| 27 | `BupCntWk30` | Yes | PASS |
| 28 | `MetTmWk` | Yes | WARN |
| 29 | `MetCntWk30` | Yes | PASS |
| 30 | `MetCntWk60` | Yes | PASS |
| 31 | `NaltTmWk` | Yes | WARN |
| 32 | `NaltCntWk60` | Yes | PASS |
| 33 | `NaltCntWk30` | Yes | PASS |
| 34 | `BupTmBk` | Yes | WARN |
| 35 | `BupCntBk60` | Yes | WARN |
| 36 | `BupCntBk30` | Yes | PASS |
| 37 | `MetTmBk` | Yes | WARN |
| 38 | `MetCntBk60` | Yes | PASS |
| 39 | `MetCntBk30` | Yes | PASS |
| 40 | `NaltTmBk` | Yes | WARN |
| 41 | `NaltCntBk60` | Yes | PASS |
| 42 | `NaltCntBk30` | Yes | PASS |
| 43 | `MhMinDis` | Yes | WARN |
| 44 | `MhTmDr` | Yes | WARN |
| 45 | `MhCntDr` | Yes | PASS |
| 46 | `SutMinDis` | Yes | PASS |
| 47 | `SutTmDr` | Yes | WARN |
| 48 | `SutCntDr` | Yes | PASS |
| 49 | `HospMinDis` | Yes | WARN |
| 50 | `HospTmDr` | Yes | WARN |
| 51 | `HospCntDr` | Yes | PASS |
| 52 | `TotUnits` | Yes | PASS |
| 53 | `OccupantP` | Yes | PASS |
| 54 | `VacantP` | Yes | PASS |
| 55 | `RentalP` | Yes | FAIL |
| 56 | `MobileP` | Yes | PASS |
| 57 | `LngTermP` | Yes | PASS |
| 58 | `CrowdHsng` | Yes | PASS |
| 59 | `UnitDens` | Yes | PASS |
| 60 | `TotWrkE` | Yes | PASS |
| 61 | `EssnWrkP` | Yes | PASS |
| 62 | `HghRskP` | Yes | PASS |
| 63 | `HltCrP` | Yes | PASS |
| 64 | `RetailP` | Yes | PASS |
| 65 | `UnempP` | Yes | PASS |
| 66 | `PovP` | Yes | PASS |
| 67 | `MedInc` | Yes | PASS |
| 68 | `PciE` | Yes | PASS |
| 69 | `GiniCoeff` | Yes | PASS |
| 70 | `HsdTot` | Yes | PASS |
| 71 | `HsdTypM` | Yes | PASS |
| 72 | `HsdTypMC` | Yes | EMPTY |
| 73 | `HsdTypCo` | Yes | PASS |
| 74 | `HHSize` | Yes | PASS |
| 75 | `FamSize` | Yes | PASS |
| 76 | `NvMrrdP` | Yes | PASS |
| 77 | `MrrdP` | Yes | PASS |
| 78 | `DivrcdP` | Yes | PASS |
| 79 | `SepartedP` | Yes | PASS |
| 80 | `WidwdP` | Yes | PASS |
| 81 | `HhldFC` | Yes | EMPTY |
| 82 | `HhldFA` | Yes | PASS |
| 83 | `HhldFS` | Yes | PASS |
| 84 | `HhldMC` | Yes | EMPTY |
| 85 | `HhldMA` | Yes | PASS |
| 86 | `HhldMS` | Yes | PASS |
| 87 | `EngProf` | Yes | PASS |
| 88 | `TotPop` | Yes | PASS |
| 89 | `MaleP` | Yes | PASS |
| 90 | `FemP` | Yes | PASS |
| 91 | `SRatio` | Yes | PASS |
| 92 | `SRatio18` | Yes | PASS |
| 93 | `SRatio65` | Yes | PASS |
| 94 | `Ovr16P` | Yes | PASS |
| 95 | `Und18P` | Yes | PASS |
| 96 | `Ovr18P` | Yes | PASS |
| 97 | `Ovr21P` | Yes | PASS |
| 98 | `Ovr62P` | Yes | PASS |
| 99 | `Ovr65P` | Yes | PASS |
| 100 | `MedAge` | Yes | PASS |
| 101 | `WhiteP` | Yes | PASS |
| 102 | `BlackP` | Yes | PASS |
| 103 | `HisP` | Yes | PASS |
| 104 | `AmIndP` | Yes | PASS |
| 105 | `PacIsP` | Yes | PASS |
| 106 | `OtherP` | Yes | PASS |
| 107 | `TwoRaceP` | Yes | PASS |
| 108 | `EduNoHsP` | Yes | PASS |
| 109 | `EduHsP` | Yes | PASS |
| 110 | `SomeCollegeP` | Yes | PASS |
| 111 | `BachelorsP` | Yes | PASS |
| 112 | `GradSclP` | Yes | PASS |
| 113 | `TotVetPop` | Yes | PASS |
| 114 | `VetP` | Yes | PASS |
| 115 | `DisbP` | Yes | PASS |
| 116 | `TotPopHh` | Yes | PASS |
| 117 | `NonRelFhhP` | Yes | PASS |
| 118 | `NonRelNfhhP` | Yes | PASS |
| 119 | `SviTh1` | Yes | PASS |
| 120 | `SviTh2` | Yes | PASS |
| 121 | `SviTh3` | Yes | PASS |
| 122 | `SviTh4` | Yes | PASS |
| 123 | `SviSmryRnk` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, MetRm30, MetRm60, MetRm90, NaltRm30, NaltRm60, NaltRm90, BupRm30, BupRm60, BupRm90, FqhcMinDis, FqhcTmDr, FqhcCntDr, MoudMinDis, BupMinDis, BupTmDr, BupCntDr30, MetMinDis, MetTmDr, MetCntDr30, NaltMinDis, NaltTmDr, NaltCntDr30, BupTmWk, BupCntWk60, BupCntWk30, MetTmWk, MetCntWk30, MetCntWk60, NaltTmWk, NaltCntWk60, NaltCntWk30, BupTmBk, BupCntBk60, BupCntBk30, MetTmBk, MetCntBk60, MetCntBk30, NaltTmBk, NaltCntBk60, NaltCntBk30, MhMinDis, MhTmDr, MhCntDr, SutMinDis, SutTmDr, SutCntDr, HospMinDis, HospTmDr, HospCntDr, TotUnits, OccupantP, VacantP, RentalP, MobileP, LngTermP, CrowdHsng, UnitDens, TotWrkE, EssnWrkP, HghRskP, HltCrP, RetailP, UnempP, PovP, MedInc, PciE, GiniCoeff, HsdTot, HsdTypM, HsdTypMC, HsdTypCo, HHSize, FamSize, NvMrrdP, MrrdP, DivrcdP, SepartedP, WidwdP, HhldFC, HhldFA, HhldFS, HhldMC, HhldMA, HhldMS, EngProf, TotPop, MaleP, FemP, SRatio, SRatio18, SRatio65, Ovr16P, Und18P, Ovr18P, Ovr21P, Ovr62P, Ovr65P, MedAge, WhiteP, BlackP, HisP, AmIndP, PacIsP, OtherP, TwoRaceP, EduNoHsP, EduHsP, SomeCollegeP, BachelorsP, GradSclP, TotVetPop, VetP, DisbP, TotPopHh, NonRelFhhP, NonRelNfhhP, SviTh1, SviTh2, SviTh3, SviTh4, SviSmryRnk
```

---

### `tract-2021`

- **File:** `backend/oeps/data/tables/tract-2021.csv`
- **Rows:** 72615
- **Columns:** 5

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `OtpMinDis` | Yes | WARN |
| 4 | `OtpTmDr` | Yes | PASS |
| 5 | `OtpCntDr` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, OtpMinDis, OtpTmDr, OtpCntDr
```

---

### `tract-2022`

- **File:** `backend/oeps/data/tables/tract-2022.csv`
- **Rows:** 86066
- **Columns:** 7

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `SviTh1` | Yes | PASS |
| 4 | `SviTh2` | Yes | PASS |
| 5 | `SviTh3` | Yes | PASS |
| 6 | `SviTh4` | Yes | PASS |
| 7 | `SviSmryRnk` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, SviTh1, SviTh2, SviTh3, SviTh4, SviSmryRnk
```

---

### `tract-2023`

- **File:** `backend/oeps/data/tables/tract-2023.csv`
- **Rows:** 84400
- **Columns:** 85

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `TotUnits` | Yes | PASS |
| 4 | `OccupantP` | Yes | PASS |
| 5 | `VacantP` | Yes | PASS |
| 6 | `RentalP` | Yes | FAIL |
| 7 | `MobileP` | Yes | PASS |
| 8 | `LngTermP` | Yes | PASS |
| 9 | `CrowdHsng` | Yes | PASS |
| 10 | `UnitDens` | Yes | PASS |
| 11 | `TotWrkE` | Yes | PASS |
| 12 | `EssnWrkP` | Yes | PASS |
| 13 | `HghRskP` | Yes | PASS |
| 14 | `HltCrP` | Yes | PASS |
| 15 | `RetailP` | Yes | PASS |
| 16 | `UnempP` | Yes | PASS |
| 17 | `PovP` | Yes | PASS |
| 18 | `MedInc` | Yes | PASS |
| 19 | `PciE` | Yes | WARN |
| 20 | `GiniCoeff` | Yes | PASS |
| 21 | `HsdTot` | Yes | PASS |
| 22 | `HsdTypM` | Yes | PASS |
| 23 | `HsdTypMC` | Yes | PASS |
| 24 | `HsdTypCo` | Yes | PASS |
| 25 | `HHSize` | Yes | PASS |
| 26 | `FamSize` | Yes | PASS |
| 27 | `NvMrrdP` | Yes | PASS |
| 28 | `MrrdP` | Yes | PASS |
| 29 | `DivrcdP` | Yes | PASS |
| 30 | `SepartedP` | Yes | PASS |
| 31 | `WidwdP` | Yes | PASS |
| 32 | `HhldFC` | Yes | PASS |
| 33 | `HhldFA` | Yes | PASS |
| 34 | `HhldFS` | Yes | PASS |
| 35 | `HhldMC` | Yes | PASS |
| 36 | `HhldMA` | Yes | PASS |
| 37 | `HhldMS` | Yes | PASS |
| 38 | `EngProf` | Yes | PASS |
| 39 | `TotPop` | Yes | PASS |
| 40 | `MaleP` | Yes | PASS |
| 41 | `FemP` | Yes | PASS |
| 42 | `SRatio` | Yes | PASS |
| 43 | `SRatio18` | Yes | PASS |
| 44 | `SRatio65` | Yes | PASS |
| 45 | `Ovr16P` | Yes | PASS |
| 46 | `Und18P` | Yes | PASS |
| 47 | `Ovr18P` | Yes | PASS |
| 48 | `Ovr21P` | Yes | PASS |
| 49 | `Ovr62P` | Yes | PASS |
| 50 | `Ovr65P` | Yes | PASS |
| 51 | `MedAge` | Yes | PASS |
| 52 | `WhiteP` | Yes | PASS |
| 53 | `BlackP` | Yes | PASS |
| 54 | `HisP` | Yes | PASS |
| 55 | `AmIndP` | Yes | PASS |
| 56 | `PacIsP` | Yes | PASS |
| 57 | `OtherP` | Yes | PASS |
| 58 | `TwoRaceP` | Yes | PASS |
| 59 | `EduNoHsP` | Yes | PASS |
| 60 | `EduHsP` | Yes | PASS |
| 61 | `SomeCollegeP` | Yes | PASS |
| 62 | `BachelorsP` | Yes | PASS |
| 63 | `GradSclP` | Yes | PASS |
| 64 | `TotVetPop` | Yes | PASS |
| 65 | `VetP` | Yes | PASS |
| 66 | `DisbP` | Yes | PASS |
| 67 | `TotPopHh` | Yes | PASS |
| 68 | `NonRelFhhP` | Yes | PASS |
| 69 | `NonRelNfhhP` | Yes | PASS |
| 70 | `WhiteE` | Yes | PASS |
| 71 | `AsianE` | Yes | PASS |
| 72 | `PacIsE` | Yes | PASS |
| 73 | `HisE` | Yes | PASS |
| 74 | `AmIndE` | Yes | PASS |
| 75 | `TwoRaceE` | Yes | PASS |
| 76 | `OtherE` | Yes | PASS |
| 77 | `Ovr16` | Yes | PASS |
| 78 | `Ovr18` | Yes | PASS |
| 79 | `Ovr21` | Yes | PASS |
| 80 | `Ovr65` | Yes | FAIL |
| 81 | `BlackE` | Yes | PASS |
| 82 | `MedHsgTen` | Yes | EMPTY |
| 83 | `LibPerCap` | Yes | PASS |
| 84 | `RlgPerCap` | Yes | PASS |
| 85 | `SocCapInd` | Yes | FAIL |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, TotUnits, OccupantP, VacantP, RentalP, MobileP, LngTermP, CrowdHsng, UnitDens, TotWrkE, EssnWrkP, HghRskP, HltCrP, RetailP, UnempP, PovP, MedInc, PciE, GiniCoeff, HsdTot, HsdTypM, HsdTypMC, HsdTypCo, HHSize, FamSize, NvMrrdP, MrrdP, DivrcdP, SepartedP, WidwdP, HhldFC, HhldFA, HhldFS, HhldMC, HhldMA, HhldMS, EngProf, TotPop, MaleP, FemP, SRatio, SRatio18, SRatio65, Ovr16P, Und18P, Ovr18P, Ovr21P, Ovr62P, Ovr65P, MedAge, WhiteP, BlackP, HisP, AmIndP, PacIsP, OtherP, TwoRaceP, EduNoHsP, EduHsP, SomeCollegeP, BachelorsP, GradSclP, TotVetPop, VetP, DisbP, TotPopHh, NonRelFhhP, NonRelNfhhP, WhiteE, AsianE, PacIsE, HisE, AmIndE, TwoRaceE, OtherE, Ovr16, Ovr18, Ovr21, Ovr65, BlackE, MedHsgTen, LibPerCap, RlgPerCap, SocCapInd
```

---

### `tract-2025`

- **File:** `backend/oeps/data/tables/tract-2025.csv`
- **Rows:** 93486
- **Columns:** 88

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `BupCntDr60` | Yes | PASS |
| 4 | `BupTmDr` | Yes | WARN |
| 5 | `BupCntDr30` | Yes | PASS |
| 6 | `NaltCntDr60` | Yes | PASS |
| 7 | `NaltTmDr` | Yes | WARN |
| 8 | `NaltCntDr30` | Yes | PASS |
| 9 | `MetCntDr60` | Yes | PASS |
| 10 | `MetTmDr` | Yes | PASS |
| 11 | `MetCntDr30` | Yes | PASS |
| 12 | `BupCntBk60` | Yes | PASS |
| 13 | `BupTmBk` | Yes | WARN |
| 14 | `BupCntBk30` | Yes | PASS |
| 15 | `MetCntBk30` | Yes | PASS |
| 16 | `MetTmBk` | Yes | WARN |
| 17 | `MetCntBk60` | Yes | PASS |
| 18 | `NaltCntBk30` | Yes | PASS |
| 19 | `NaltTmBk` | Yes | WARN |
| 20 | `NaltCntBk60` | Yes | PASS |
| 21 | `NaltCntWk60` | Yes | PASS |
| 22 | `NaltTmWk` | Yes | PASS |
| 23 | `NaltCntWk30` | Yes | PASS |
| 24 | `BupCntWk30` | Yes | PASS |
| 25 | `BupTmWk` | Yes | EMPTY |
| 26 | `BupCntWk60` | Yes | PASS |
| 27 | `MetCntWk30` | Yes | PASS |
| 28 | `MetTmWk` | Yes | EMPTY |
| 29 | `MetCntWk60` | Yes | PASS |
| 30 | `BupMinDis` | Yes | WARN |
| 31 | `MetMinDis` | Yes | WARN |
| 32 | `NaltMinDis` | Yes | WARN |
| 33 | `MoudMinDis` | Yes | WARN |
| 34 | `OtpCntDr` | Yes | PASS |
| 35 | `OtpTmDr` | Yes | PASS |
| 36 | `OtpMinDis` | Yes | WARN |
| 37 | `FqhcMinDis` | Yes | WARN |
| 38 | `HcvMinDis` | Yes | WARN |
| 39 | `HivMinDis` | Yes | WARN |
| 40 | `HospMinDis` | Yes | WARN |
| 41 | `MhMinDis` | Yes | WARN |
| 42 | `SutCntDr` | Yes | PASS |
| 43 | `SutTmDr` | Yes | PASS |
| 44 | `SutMinDis` | Yes | WARN |
| 45 | `TlBupCntWk30` | Yes | PASS |
| 46 | `TlBupTmWk` | Yes | PASS |
| 47 | `TlBupCntBk30` | Yes | PASS |
| 48 | `TlBupTmBk` | Yes | PASS |
| 49 | `TlBupCntDr30` | Yes | PASS |
| 50 | `TlBupCntDr60` | Yes | PASS |
| 51 | `TlBupTmDr` | Yes | PASS |
| 52 | `TlBupMinDis` | Yes | WARN |
| 53 | `FqhcCntDr` | Yes | PASS |
| 54 | `FqhcTmDr2` | Yes | PASS |
| 55 | `FqhcTmDr` | Yes | PASS |
| 56 | `HospCntDr` | Yes | PASS |
| 57 | `HospTmDr` | Yes | PASS |
| 58 | `HospTmDr2` | Yes | PASS |
| 59 | `RxCntDr` | Yes | PASS |
| 60 | `RxTmDr` | Yes | PASS |
| 61 | `RxTmDr2` | Yes | PASS |
| 62 | `HcvCntDr` | Yes | PASS |
| 63 | `HcvTmDr` | Yes | PASS |
| 64 | `HcvTmDr2` | Yes | PASS |
| 65 | `HivCntDr` | Yes | PASS |
| 66 | `HivTmDr` | Yes | PASS |
| 67 | `HivTmDr2` | Yes | PASS |
| 68 | `MetRm30` | Yes | PASS |
| 69 | `MetRm60` | Yes | PASS |
| 70 | `OtpRm30` | Yes | PASS |
| 71 | `OtpRm60` | Yes | PASS |
| 72 | `MhCntDr` | Yes | PASS |
| 73 | `MhTmDr` | Yes | PASS |
| 74 | `MhTmDr2` | Yes | PASS |
| 75 | `NaltRm30` | Yes | PASS |
| 76 | `NaltRm60` | Yes | PASS |
| 77 | `BupRm30` | Yes | PASS |
| 78 | `BupRm60` | Yes | PASS |
| 79 | `SspTmDr` | Yes | PASS |
| 80 | `SspTmDr2` | Yes | PASS |
| 81 | `NaltFca30` | Yes | PASS |
| 82 | `NaltFca60` | Yes | PASS |
| 83 | `BupFca30` | Yes | PASS |
| 84 | `BupFca60` | Yes | PASS |
| 85 | `MetFca30` | Yes | PASS |
| 86 | `MetFca60` | Yes | PASS |
| 87 | `OtpFca30` | Yes | PASS |
| 88 | `OtpFca60` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, BupCntDr60, BupTmDr, BupCntDr30, NaltCntDr60, NaltTmDr, NaltCntDr30, MetCntDr60, MetTmDr, MetCntDr30, BupCntBk60, BupTmBk, BupCntBk30, MetCntBk30, MetTmBk, MetCntBk60, NaltCntBk30, NaltTmBk, NaltCntBk60, NaltCntWk60, NaltTmWk, NaltCntWk30, BupCntWk30, BupTmWk, BupCntWk60, MetCntWk30, MetTmWk, MetCntWk60, BupMinDis, MetMinDis, NaltMinDis, MoudMinDis, OtpCntDr, OtpTmDr, OtpMinDis, FqhcMinDis, HcvMinDis, HivMinDis, HospMinDis, MhMinDis, SutCntDr, SutTmDr, SutMinDis, TlBupCntWk30, TlBupTmWk, TlBupCntBk30, TlBupTmBk, TlBupCntDr30, TlBupCntDr60, TlBupTmDr, TlBupMinDis, FqhcCntDr, FqhcTmDr2, FqhcTmDr, HospCntDr, HospTmDr, HospTmDr2, RxCntDr, RxTmDr, RxTmDr2, HcvCntDr, HcvTmDr, HcvTmDr2, HivCntDr, HivTmDr, HivTmDr2, MetRm30, MetRm60, OtpRm30, OtpRm60, MhCntDr, MhTmDr, MhTmDr2, NaltRm30, NaltRm60, BupRm30, BupRm60, SspTmDr, SspTmDr2, NaltFca30, NaltFca60, BupFca30, BupFca60, MetFca30, MetFca60, OtpFca30, OtpFca60
```

---

### `tract-providers-2010`

- **File:** `backend/oeps/data/tables/tract-providers-2010.csv`
- **Rows:** 73874
- **Columns:** 6

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `PcpPer100k` | Yes | PASS |
| 4 | `SpPer100k` | Yes | PASS |
| 5 | `TotPcp` | Yes | PASS |
| 6 | `TotSp` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, PcpPer100k, SpPer100k, TotPcp, TotSp
```

---

### `tract-ruca-2010`

- **File:** `backend/oeps/data/tables/tract-ruca-2010.csv`
- **Rows:** 73874
- **Columns:** 5

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `Rurality` | Yes | EMPTY |
| 4 | `Ruca1` | Yes | PASS |
| 5 | `Ruca2` | Yes | PASS |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, Rurality, Ruca1, Ruca2
```

---

### `tract-sdoh-2014`

- **File:** `backend/oeps/data/tables/tract-sdoh-2014.csv`
- **Rows:** 73874
- **Columns:** 7

#### All column names (file order)

| # | Column | In registry | Audit status |
| ---: | --- | --- | --- |
| 1 | `HEROP_ID` | geo id | (not audited) |
| 2 | `FIPS` | geo id | (not audited) |
| 3 | `LimMobInd` | Yes | FAIL |
| 4 | `MicaInd` | Yes | FAIL |
| 5 | `NeighbTyp` | Yes | PASS |
| 6 | `SocEcAdvIn` | Yes | FAIL |
| 7 | `UrbCoreInd` | Yes | FAIL |

#### Column names only (copy-paste)

```text
HEROP_ID, FIPS, LimMobInd, MicaInd, NeighbTyp, SocEcAdvIn, UrbCoreInd
```

---


## Detailed audit results by table source

Full statistics and registry text for every **audited data column** (excluding geo ids).

### `county-1980`

Audited columns: **38** | FAIL: **2**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `Age15_44` | `Demographic_Characteristics` | percent | **FAIL** | 3139 | 4 | 20 | 9213 | 3.629e+06 | 3137 | max 3.629e+06 > 100; rows > 100: 3137 | % Population: Age 15-44 | Total population between age 15-44 |
| `Ovr65` | `Demographic_Characteristics` | percent | **FAIL** | 3140 | 3 | 16 | 2876 | 7.43e+05 | 3117 | max 7.43e+05 > 100; rows > 100: 3117 | % Population: Age 65+ | Percentage of population between ages of 15 & 24 |
| `TotPop` | `Demographic_Characteristics` | integer | **WARN** | 3139 | 4 | 91 | 2.162e+04 | 7.478e+06 | — | very large max: 7.478e+06 | Total Population | Total population |
| `Ovr16` | `Demographic_Characteristics` | other | **PASS** | 3140 | 3 | 81 | 1.598e+04 | 5.707e+06 | — | — | Count persons over 16 years |  |
| `Ovr18` | `Demographic_Characteristics` | other | **PASS** | 3140 | 3 | 79 | 1.518e+04 | 5.446e+06 | — | — | Count persons over 18 years |  |
| `WhiteE` | `Race_Ethnicity` | other | **PASS** | 3140 | 3 | 23 | 1.874e+04 | 5.074e+06 | — | — | Count White Population | Count persons with race identified as white alone. Estimated count in non-decenn… |
| `Ovr21` | `Demographic_Characteristics` | other | **PASS** | 3140 | 3 | 73 | 1.398e+04 | 5.027e+06 | — | — | Count persons over 21 years |  |
| `TotUnits` | `Housing_Variables` | count | **WARN** | 3143 | 0 | 0 | 8333 | 2.854e+06 | — | very large max: 2.854e+06 | Total Occupied Housing Units | Count of total occupied housing units |
| `HisE` | `Race_Ethnicity` | other | **PASS** | 3140 | 3 | 0 | 204.5 | 2.066e+06 | — | — | Count Hispanic/Latinx Population | Count persons with ethnicity identified as of Hispanic or Latinx origin. Estimat… |
| `BlackE` | `Race_Ethnicity` | other | **PASS** | 3140 | 3 | 0 | 355.5 | 1.346e+06 | — | — | Count Black/African American Populationw | Count population with race identified as Black or African American alone. Estima… |
| `AsianE` | `Race_Ethnicity` | other | **PASS** | 3140 | 3 | 0 | 34 | 4.172e+05 | — | — | Count Asian Population | Count population with race identified as Asian alone. Estimated count in non-dec… |
| `PacIsE` | `Race_Ethnicity` | other | **PASS** | 3140 | 3 | 0 | 2 | 9.554e+04 | — | — | Count Native Hawaiian & Other PI Population | Count population with race identified as Native Hawaiian and Other Pacific Islan… |
| `AmIndE` | `Race_Ethnicity` | other | **PASS** | 3140 | 3 | 0 | 43 | 4.812e+04 | — | — | Count Native American/Alaska Native Population | Count population with race identified as Native American or Alaska Native alone.… |
| `SRatio18` | `Demographic_Characteristics` | other | **PASS** | 3140 | 3 | 64.03 | 92.31 | 346.9 | — | — | Sex ratio among adults aged 18 and older (males pe |  |
| `SRatio` | `Demographic_Characteristics` | other | **PASS** | 3140 | 3 | 69.97 | 95.91 | 260.6 | — | — | Sex ratio for the total population (males per 100  |  |
| `SRatio65` | `Demographic_Characteristics` | other | **PASS** | 3140 | 3 | 47.19 | 72.91 | 172.6 | — | — | Sex ratio among seniors aged 65 and older (males p |  |
| `Ovr16P` | `Demographic_Characteristics` | percent | **PASS** | 3140 | 3 | 57.37 | 74.58 | 100 | 0 | — | % Population over 16 years |  |
| `Ovr18P` | `Demographic_Characteristics` | percent | **PASS** | 3140 | 3 | 52.62 | 70.67 | 100 | 0 | — | % Population over 18 years |  |
| `Ovr21P` | `Demographic_Characteristics` | percent | **PASS** | 3140 | 3 | 44.11 | 65.22 | 100 | 0 | — | % Population over 21 years |  |
| `WhiteP` | `Race_Ethnicity` | percent | **PASS** | 3139 | 4 | 6.33 | 95.19 | 100 | 0 | — | % White Population | Percentage of population with race identified as white alone |
| `HisP` | `Race_Ethnicity` | percent | **PASS** | 3140 | 3 | 0 | 0.82 | 96.93 | 0 | — | % Population with ethnicity identified as of Hispa |  |
| `HispP` | `Race_Ethnicity` | percent | **PASS** | 3139 | 4 | 0 | 0.82 | 96.93 | 0 | — | % Hispanic/Latinx Population | Percentage of population with ethnicity identified as of Hispanic or Latinx orig… |
| `AmIndP` | `Race_Ethnicity` | percent | **PASS** | 3139 | 4 | 0 | 0.16 | 93.39 | 0 | — | % Native American/Alaska Native Population | Percentage of population with race identified as Native American or Alaska Nativ… |
| `BlackP` | `Race_Ethnicity` | percent | **PASS** | 3139 | 4 | 0 | 1.23 | 84.16 | 0 | — | % Black/African American Populationw | Percentage of population with race identified as Black or African American alone |
| `Age15_44P` | `Demographic_Characteristics` | percent | **PASS** | 3139 | 4 | 13.89 | 43.03 | 75.88 | 0 | — | % Population: Age 15-44 | Percentage of population below 45 years of age |
| `EduNoHsP` | `Educational_Characteristics` | percent | **PASS** | 3140 | 3 | 4.71 | 38.97 | 74.92 | 0 | — | % Population aged 25 years and over with less than |  |
| `MaleP` | `Demographic_Characteristics` | percent | **PASS** | 3140 | 3 | 41.16 | 48.96 | 72.27 | 0 | — | % Population that is Male |  |
| `VacantP` | `Housing_Variables` | percent | **PASS** | 3141 | 2 | 1.88 | 8.75 | 64.07 | 0 | — | Vacant Housing Units % | Percentage of vacant housing units |
| `FemP` | `Demographic_Characteristics` | percent | **PASS** | 3140 | 3 | 27.73 | 51.04 | 58.84 | 0 | — | % Population that is Female |  |
| `EduHsP` | `Educational_Characteristics` | percent | **PASS** | 3140 | 3 | 12.38 | 35.27 | 54.29 | 0 | — | % Population aged 25 years and over whose highest  |  |
| `PovP` | `Economic_Characteristics` | percent | **PASS** | 3141 | 2 | 0 | 14.14 | 52.94 | 0 | — | Poverty % | Number of individuals earning below the poverty income threshold as a percentage… |
| `AsianP` | `Race_Ethnicity` | percent | **PASS** | 3139 | 4 | 0 | 0.17 | 52.93 | 0 | — | % Asian Population | Percentage of population with race identified as Asian alone |
| `ChildrenP` | `Demographic_Characteristics` | percent | **PASS** | 3139 | 4 | 0 | 29.33 | 47.38 | 0 | — | Children % | Percentage of population under age 18 |
| `OtherP` | `Race_Ethnicity` | percent | **PASS** | 3139 | 4 | 0 | 0.23 | 44.02 | 0 | — | % Other (race) Population | Percentage of Population with race not mentioned in any of the options above (in… |
| `PacIsP` | `Race_Ethnicity` | percent | **PASS** | 3139 | 4 | 0 | 0.01 | 43.06 | 0 | — | % Native Hawaiian & Other PI Population | Percentage of population with race identified as Native Hawaiian and Other Pacif… |
| `Ovr65P` | `Demographic_Characteristics` | percent | **PASS** | 3139 | 4 | 0.81 | 12.82 | 33.96 | 0 | — | % Population: Age 65+ | Percentage of population over 65 |
| `SomeCollegeP` | `Educational_Characteristics` | percent | **PASS** | 3140 | 3 | 3.25 | 12.59 | 31.98 | 0 | — | % Population 25 years and over with some college,  |  |
| `UnempP` | `Economic_Characteristics` | percent | **PASS** | 3141 | 2 | 0 | 6.43 | 27.53 | 0 | — | Unemployment % | The number of unemployed individuals as a percentage of the civilian labor force |

---

### `county-1990`

Audited columns: **40** | FAIL: **2**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `Age15_44` | `Demographic_Characteristics` | percent | **FAIL** | 3143 | 0 | 25 | 9556 | 4.538e+06 | 3141 | max 4.538e+06 > 100; rows > 100: 3141 | % Population: Age 15-44 | Total population between age 15-44 |
| `Ovr65` | `Demographic_Characteristics` | percent | **FAIL** | 3143 | 0 | 14 | 3291 | 8.638e+05 | 3124 | max 8.638e+05 > 100; rows > 100: 3124 | % Population: Age 65+ | Percentage of population between ages of 15 & 24 |
| `TotPop` | `Demographic_Characteristics` | integer | **WARN** | 3143 | 0 | 107 | 2.208e+04 | 8.859e+06 | — | very large max: 8.859e+06 | Total Population | Total population |
| `Ovr16` | `Demographic_Characteristics` | other | **PASS** | 3143 | 0 | 83 | 1.677e+04 | 6.805e+06 | — | — | Count persons over 16 years |  |
| `Ovr18` | `Demographic_Characteristics` | other | **PASS** | 3143 | 0 | 79 | 1.613e+04 | 6.563e+06 | — | — | Count persons over 18 years |  |
| `Ovr21` | `Demographic_Characteristics` | other | **PASS** | 3143 | 0 | 75 | 1.516e+04 | 6.121e+06 | — | — | Count persons over 21 years |  |
| `WhiteE` | `Race_Ethnicity` | other | **PASS** | 3143 | 0 | 30 | 1.914e+04 | 5.063e+06 | — | — | Count White Population | Count persons with race identified as white alone. Estimated count in non-decenn… |
| `HisE` | `Race_Ethnicity` | other | **PASS** | 3143 | 0 | 0 | 207 | 3.359e+06 | — | — | Count Hispanic/Latinx Population | Count persons with ethnicity identified as of Hispanic or Latinx origin. Estimat… |
| `TotUnits` | `Housing_Variables` | count | **WARN** | 3143 | 0 | 59 | 9734 | 3.163e+06 | — | very large max: 3.163e+06 | Total Occupied Housing Units | Count of total occupied housing units |
| `PacIsE` | `Race_Ethnicity` | other | **PASS** | 3143 | 0 | 0 | 68 | 1.867e+06 | — | — | Count Native Hawaiian & Other PI Population | Count population with race identified as Native Hawaiian and Other Pacific Islan… |
| `BlackE` | `Race_Ethnicity` | other | **PASS** | 3143 | 0 | 0 | 425 | 1.318e+06 | — | — | Count Black/African American Populationw | Count population with race identified as Black or African American alone. Estima… |
| `AsianE` | `Race_Ethnicity` | other | **PASS** | 3143 | 0 | 0 | 52 | 9.29e+05 | — | — | Count Asian Population | Count population with race identified as Asian alone. Estimated count in non-dec… |
| `AmIndE` | `Race_Ethnicity` | other | **PASS** | 3143 | 0 | 0 | 74 | 4.78e+04 | — | — | Count Native American/Alaska Native Population | Count population with race identified as Native American or Alaska Native alone.… |
| `SRatio18` | `Demographic_Characteristics` | other | **PASS** | 3143 | 0 | 74.59 | 91.92 | 259.4 | — | — | Sex ratio among adults aged 18 and older (males pe |  |
| `SRatio` | `Demographic_Characteristics` | other | **PASS** | 3143 | 0 | 79.65 | 95.53 | 211.8 | — | — | Sex ratio for the total population (males per 100  |  |
| `SRatio65` | `Demographic_Characteristics` | other | **PASS** | 3143 | 0 | 49.24 | 69.53 | 158.8 | — | — | Sex ratio among seniors aged 65 and older (males p |  |
| `Ovr16P` | `Demographic_Characteristics` | percent | **PASS** | 3143 | 0 | 58.06 | 76.37 | 100 | 0 | — | % Population over 16 years |  |
| `Ovr18P` | `Demographic_Characteristics` | percent | **PASS** | 3143 | 0 | 54.17 | 73.4 | 100 | 0 | — | % Population over 18 years |  |
| `Ovr21P` | `Demographic_Characteristics` | percent | **PASS** | 3143 | 0 | 44.42 | 69.15 | 100 | 0 | — | % Population over 21 years |  |
| `WhiteP` | `Race_Ethnicity` | percent | **PASS** | 3143 | 0 | 5.04 | 94.09 | 99.95 | 0 | — | % White Population | Percentage of population with race identified as white alone |
| `HisP` | `Race_Ethnicity` | percent | **PASS** | 3143 | 0 | 0 | 0.81 | 97.22 | 0 | — | % Population with ethnicity identified as of Hispa |  |
| `HispP` | `Race_Ethnicity` | percent | **PASS** | 3143 | 0 | 0 | 0.81 | 97.22 | 0 | — | % Hispanic/Latinx Population | Percentage of population with ethnicity identified as of Hispanic or Latinx orig… |
| `AmIndP` | `Race_Ethnicity` | percent | **PASS** | 3143 | 0 | 0 | 0.26 | 94.67 | 0 | — | % Native American/Alaska Native Population | Percentage of population with race identified as Native American or Alaska Nativ… |
| `BlackP` | `Race_Ethnicity` | percent | **PASS** | 3143 | 0 | 0 | 1.49 | 86.24 | 0 | — | % Black/African American Populationw | Percentage of population with race identified as Black or African American alone |
| `VacantP` | `Housing_Variables` | percent | **PASS** | 3143 | 0 | 2.69 | 11.5 | 82.93 | 0 | — | Vacant Housing Units % | Percentage of vacant housing units |
| `Age15_44P` | `Demographic_Characteristics` | percent | **PASS** | 3143 | 0 | 19.23 | 43.02 | 72.49 | 0 | — | % Population: Age 15-44 | Percentage of population below 45 years of age |
| `EduNoHsP` | `Educational_Characteristics` | percent | **PASS** | 3143 | 0 | 4.46 | 28.56 | 68.44 | 0 | — | % Population aged 25 years and over with less than |  |
| `MaleP` | `Demographic_Characteristics` | percent | **PASS** | 3143 | 0 | 44.34 | 48.86 | 67.93 | 0 | — | % Population that is Male |  |
| `PovP` | `Economic_Characteristics` | percent | **PASS** | 3143 | 0 | 0 | 15.15 | 63.12 | 0 | — | Poverty % | Number of individuals earning below the poverty income threshold as a percentage… |
| `FemP` | `Demographic_Characteristics` | percent | **PASS** | 3143 | 0 | 32.07 | 51.14 | 55.66 | 0 | — | % Population that is Female |  |
| `EduHsP` | `Educational_Characteristics` | percent | **PASS** | 3143 | 0 | 13.54 | 33.73 | 52.56 | 0 | — | % Population aged 25 years and over whose highest  |  |
| `AsianP` | `Race_Ethnicity` | percent | **PASS** | 3143 | 0 | 0 | 0.26 | 49.43 | 0 | — | % Asian Population | Percentage of population with race identified as Asian alone |
| `ChildrenP` | `Demographic_Characteristics` | percent | **PASS** | 3143 | 0 | 0 | 26.61 | 45.83 | 0 | — | Children % | Percentage of population under age 18 |
| `SomeCollegeP` | `Educational_Characteristics` | percent | **PASS** | 3143 | 0 | 6.81 | 21.75 | 45.22 | 0 | — | % Population 25 years and over with some college,  |  |
| `OtherP` | `Race_Ethnicity` | percent | **PASS** | 3143 | 0 | 0 | 0.24 | 44.43 | 0 | — | % Other (race) Population | Percentage of Population with race not mentioned in any of the options above (in… |
| `PacIsP` | `Race_Ethnicity` | percent | **PASS** | 3143 | 0 | 0 | 0.01 | 41.54 | 0 | — | % Native Hawaiian & Other PI Population | Percentage of population with race identified as Native Hawaiian and Other Pacif… |
| `BachelorsP` | `Educational_Characteristics` | percent | **PASS** | 3143 | 0 | 0 | 8.14 | 40.32 | 0 | — | % Persons aged 25 years and over with a bachelor’s |  |
| `Ovr65P` | `Demographic_Characteristics` | percent | **PASS** | 3143 | 0 | 0.87 | 14.52 | 34.09 | 0 | — | % Population: Age 65+ | Percentage of population over 65 |
| `UnempP` | `Economic_Characteristics` | percent | **PASS** | 3143 | 0 | 0 | 6.2 | 30.53 | 0 | — | Unemployment % | The number of unemployed individuals as a percentage of the civilian labor force |
| `GradSclP` | `Educational_Characteristics` | percent | **PASS** | 3143 | 0 | 0 | 3.69 | 29.67 | 0 | — | % Population aged 25 years and over with a graduat |  |

---

### `county-2000`

Audited columns: **42** | FAIL: **3**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `Age15_44` | `Demographic_Characteristics` | percent | **FAIL** | 3140 | 0 | 22 | 1.015e+04 | 4.483e+06 | 3138 | max 4.483e+06 > 100; rows > 100: 3138 | % Population: Age 15-44 | Total population between age 15-44 |
| `Ovr65` | `Demographic_Characteristics` | percent | **FAIL** | 3140 | 0 | 11 | 3558 | 9.314e+05 | 3123 | max 9.314e+05 > 100; rows > 100: 3123 | % Population: Age 65+ | Percentage of population between ages of 15 & 24 |
| `DisbP` | `Population_withDisability` | percent | **FAIL** | 3140 | 0 | 11 | 36 | 110 | 1 | max 110 > 100; rows > 100: 1 | % Population with Disability | Percentage of civilian non institutionalized population with a disability |
| `TotPop` | `Demographic_Characteristics` | integer | **WARN** | 3140 | 0 | 67 | 2.464e+04 | 9.516e+06 | — | very large max: 9.516e+06 | Total Population | Total population |
| `Ovr16` | `Demographic_Characteristics` | other | **PASS** | 3140 | 0 | 56 | 1.918e+04 | 7.158e+06 | — | — | Count persons over 16 years |  |
| `Ovr18` | `Demographic_Characteristics` | other | **PASS** | 3140 | 0 | 54 | 1.846e+04 | 6.886e+06 | — | — | Count persons over 18 years |  |
| `Ovr21` | `Demographic_Characteristics` | other | **PASS** | 3140 | 0 | 53 | 1.726e+04 | 6.465e+06 | — | — | Count persons over 21 years |  |
| `WhiteE` | `Race_Ethnicity` | other | **PASS** | 3140 | 0 | 38 | 2.097e+04 | 4.668e+06 | — | — | Count White Population | Count persons with race identified as white alone. Estimated count in non-decenn… |
| `HisE` | `Race_Ethnicity` | other | **PASS** | 3140 | 0 | 1 | 493 | 4.258e+06 | — | — | Count Hispanic/Latinx Population | Count persons with ethnicity identified as of Hispanic or Latinx origin. Estimat… |
| `TotUnits` | `Housing_Variables` | count | **WARN** | 3140 | 0 | 70 | 1.109e+04 | 3.271e+06 | — | very large max: 3.271e+06 | Total Occupied Housing Units | Count of total occupied housing units |
| `BlackE` | `Race_Ethnicity` | other | **PASS** | 3140 | 0 | 0 | 587 | 1.406e+06 | — | — | Count Black/African American Populationw | Count population with race identified as Black or African American alone. Estima… |
| `AsianE` | `Race_Ethnicity` | other | **PASS** | 3140 | 0 | 0 | 79 | 1.143e+06 | — | — | Count Asian Population | Count population with race identified as Asian alone. Estimated count in non-dec… |
| `PacIsE` | `Race_Ethnicity` | other | **PASS** | 3140 | 0 | 0 | 6 | 7.768e+04 | — | — | Count Native Hawaiian & Other PI Population | Count population with race identified as Native Hawaiian and Other Pacific Islan… |
| `AmIndE` | `Race_Ethnicity` | other | **PASS** | 3140 | 0 | 0 | 109 | 7.739e+04 | — | — | Count Native American/Alaska Native Population | Count population with race identified as Native American or Alaska Native alone.… |
| `SRatio18` | `Demographic_Characteristics` | other | **PASS** | 3140 | 0 | 65.55 | 94.2 | 240.9 | — | — | Sex ratio among adults aged 18 and older (males pe |  |
| `SRatio65` | `Demographic_Characteristics` | other | **PASS** | 3140 | 0 | 50.52 | 71.84 | 208.3 | — | — | Sex ratio among seniors aged 65 and older (males p |  |
| `SRatio` | `Demographic_Characteristics` | other | **PASS** | 3140 | 0 | 74.11 | 97 | 205.4 | — | — | Sex ratio for the total population (males per 100  |  |
| `WhiteP` | `Race_Ethnicity` | percent | **PASS** | 3140 | 0 | 11.57 | 91.12 | 99.74 | 0 | — | % White Population | Percentage of population with race identified as white alone |
| `Ovr16P` | `Demographic_Characteristics` | percent | **PASS** | 3140 | 0 | 60.62 | 77.8 | 97.96 | 0 | — | % Population over 16 years |  |
| `Ovr18P` | `Demographic_Characteristics` | percent | **PASS** | 3140 | 0 | 56.04 | 74.66 | 97.96 | 0 | — | % Population over 18 years |  |
| `Ovr21P` | `Demographic_Characteristics` | percent | **PASS** | 3140 | 0 | 48.16 | 70.44 | 97.96 | 0 | — | % Population over 21 years |  |
| `HisP` | `Race_Ethnicity` | percent | **PASS** | 3140 | 0 | 0.08 | 1.795 | 97.54 | 0 | — | % Population with ethnicity identified as of Hispa |  |
| `HispP` | `Race_Ethnicity` | percent | **PASS** | 3140 | 0 | 0.08 | 1.79 | 97.54 | 0 | — | % Hispanic/Latinx Population | Percentage of population with ethnicity identified as of Hispanic or Latinx orig… |
| `AmIndP` | `Race_Ethnicity` | percent | **PASS** | 3140 | 0 | 0 | 0.35 | 87.26 | 0 | — | % Native American/Alaska Native Population | Percentage of population with race identified as Native American or Alaska Nativ… |
| `BlackP` | `Race_Ethnicity` | percent | **PASS** | 3140 | 0 | 0 | 1.69 | 86.49 | 0 | — | % Black/African American Populationw | Percentage of population with race identified as Black or African American alone |
| `VacantP` | `Housing_Variables` | percent | **PASS** | 3140 | 0 | 1.54 | 11.51 | 77.01 | 0 | — | Vacant Housing Units % | Percentage of vacant housing units |
| `Age15_44P` | `Demographic_Characteristics` | percent | **PASS** | 3140 | 0 | 19.73 | 40.97 | 67.31 | 0 | — | % Population: Age 15-44 | Percentage of population below 45 years of age |
| `MaleP` | `Demographic_Characteristics` | percent | **PASS** | 3140 | 0 | 42.56 | 49.24 | 67.25 | 0 | — | % Population that is Male |  |
| `EduNoHsP` | `Educational_Characteristics` | percent | **PASS** | 3140 | 0 | 3.04 | 20.78 | 65.3 | 0 | — | % Population aged 25 years and over with less than |  |
| `FemP` | `Demographic_Characteristics` | percent | **PASS** | 3140 | 0 | 32.75 | 50.76 | 57.44 | 0 | — | % Population that is Female |  |
| `OtherP` | `Race_Ethnicity` | percent | **PASS** | 3140 | 0 | 0.13 | 1.87 | 57.14 | 0 | — | % Other (race) Population | Percentage of Population with race not mentioned in any of the options above (in… |
| `PovP` | `Economic_Characteristics` | percent | **PASS** | 3140 | 0 | 0 | 12.95 | 56.92 | 0 | — | Poverty % | Number of individuals earning below the poverty income threshold as a percentage… |
| `EduHsP` | `Educational_Characteristics` | percent | **PASS** | 3140 | 0 | 10.93 | 34.82 | 53.25 | 0 | — | % Population aged 25 years and over whose highest  |  |
| `PacIsP` | `Race_Ethnicity` | percent | **PASS** | 3140 | 0 | 0 | 0.03 | 48.3 | 0 | — | % Native Hawaiian & Other PI Population | Percentage of population with race identified as Native Hawaiian and Other Pacif… |
| `AsianP` | `Race_Ethnicity` | percent | **PASS** | 3140 | 0 | 0 | 0.33 | 46.04 | 0 | — | % Asian Population | Percentage of population with race identified as Asian alone |
| `ChildrenP` | `Demographic_Characteristics` | percent | **PASS** | 3140 | 0 | 2.04 | 25.34 | 43.96 | 0 | — | Children % | Percentage of population under age 18 |
| `UnempP` | `Economic_Characteristics` | percent | **PASS** | 3140 | 0 | 0 | 5.35 | 41.67 | 0 | — | Unemployment % | The number of unemployed individuals as a percentage of the civilian labor force |
| `BachelorsP` | `Educational_Characteristics` | percent | **PASS** | 3140 | 0 | 0 | 9.98 | 40.02 | 0 | — | % Persons aged 25 years and over with a bachelor’s |  |
| `GradSclP` | `Educational_Characteristics` | percent | **PASS** | 3140 | 0 | 0 | 4.55 | 36.03 | 0 | — | % Population aged 25 years and over with a graduat |  |
| `Ovr65P` | `Demographic_Characteristics` | percent | **PASS** | 3140 | 0 | 1.8 | 14.39 | 34.72 | 0 | — | % Population: Age 65+ | Percentage of population over 65 |
| `SomeCollegeP` | `Educational_Characteristics` | percent | **PASS** | 3140 | 0 | 5.89 | 18.77 | 33.71 | 0 | — | % Population 25 years and over with some college,  |  |
| `DmyBlckBlt` | `Unique_Communities` | other | **PASS** | 3140 | 0 | 0 | 0 | 1 | — | — | African American South | Dummy variable for whether county is in the Southern Black Belt region |

---

### `county-2010`

Audited columns: **44** | FAIL: **1**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `Age15_44` | `Demographic_Characteristics` | percent | **FAIL** | 3140 | 0 | 26 | 9557 | 4.412e+06 | 3137 | max 4.412e+06 > 100; rows > 100: 3137 | % Population: Age 15-44 | Total population between age 15-44 |
| `TotPop` | `Demographic_Characteristics` | integer | **WARN** | 3140 | 0 | 82 | 2.589e+04 | 9.819e+06 | — | very large max: 9.819e+06 | Total Population | Total population |
| `WhiteE` | `Race_Ethnicity` | other | **PASS** | 3140 | 0 | 24 | 2.181e+04 | 4.937e+06 | — | — | Count White Population | Count persons with race identified as white alone. Estimated count in non-decenn… |
| `TotUnits` | `Housing_Variables` | count | **WARN** | 3140 | 0 | 70 | 1.217e+04 | 3.441e+06 | — | very large max: 3.441e+06 | Total Occupied Housing Units | Count of total occupied housing units |
| `HisE` | `Race_Ethnicity` | other | **PASS** | 3140 | 0 | 0 | 561 | 3.199e+06 | — | — | Count Hispanic/Latinx Population | Count persons with ethnicity identified as of Hispanic or Latinx origin. Estimat… |
| `OtherE` | `Race_Ethnicity` | count | **WARN** | 3140 | 0 | 0 | 338.5 | 2.141e+06 | — | very large max: 2.141e+06 | Count Other (race) Population | Count of Population with race not mentioned in any of the options above (include… |
| `AsianE` | `Race_Ethnicity` | other | **PASS** | 3140 | 0 | 0 | 119 | 1.347e+06 | — | — | Count Asian Population | Count population with race identified as Asian alone. Estimated count in non-dec… |
| `BlackE` | `Race_Ethnicity` | other | **PASS** | 3140 | 0 | 0 | 734 | 1.288e+06 | — | — | Count Black/African American Populationw | Count population with race identified as Black or African American alone. Estima… |
| `TwoRaceE` | `Race_Ethnicity` | other | **PASS** | 3140 | 0 | 1 | 397 | 4.387e+05 | — | — | Count Population identifying as two or more races | Count persons identifying as two or more races. Estimated count in non-decennial… |
| `TotVetPop` | `Veteran_Population` | integer | **PASS** | 3140 | 0 | 2 | 2078 | 3.451e+05 | — | — | Total Veteran Population | Total Veteran population |
| `PacIsE` | `Race_Ethnicity` | other | **PASS** | 3140 | 0 | 0 | 8 | 9.088e+04 | — | — | Count Native Hawaiian & Other PI Population | Count population with race identified as Native Hawaiian and Other Pacific Islan… |
| `AmIndE` | `Race_Ethnicity` | other | **PASS** | 3140 | 0 | 0 | 126 | 7.833e+04 | — | — | Count Native American/Alaska Native Population | Count population with race identified as Native American or Alaska Native alone.… |
| `PciE` | `Economic_Characteristics` | integer | **PASS** | 3140 | 0 | 8809 | 2.266e+04 | 6.195e+04 | — | — | Per Capita Income | Per capita income for individuals in the past 12 months (in 2018 inflation-adjus… |
| `MedInc` | `Economic_Characteristics` | integer | **PASS** | 3140 | 0 | 8083 | 2.273e+04 | 5.936e+04 | — | — | Median Income | Median income for individuals in the past 12 months (in 2018 inflation-adjusted … |
| `SRatio18` | `Demographic_Characteristics` | other | **PASS** | 3140 | 0 | 68.46 | 96.02 | 302.7 | — | — | Sex ratio among adults aged 18 and older (males pe |  |
| `SRatio65` | `Demographic_Characteristics` | other | **PASS** | 3140 | 0 | 18.18 | 78.73 | 200 | — | — | Sex ratio among seniors aged 65 and older (males p |  |
| `SRatio` | `Demographic_Characteristics` | other | **PASS** | 3139 | 1 | 82.92 | 105.5 | 187 | — | — | Sex ratio for the total population (males per 100  |  |
| `Ovr16P` | `Demographic_Characteristics` | percent | **PASS** | 3140 | 0 | 63.62 | 79.51 | 100 | 0 | — | % Population over 16 years |  |
| `Ovr18P` | `Demographic_Characteristics` | percent | **PASS** | 3140 | 0 | 59.87 | 76.67 | 100 | 0 | — | % Population over 18 years |  |
| `Ovr21P` | `Demographic_Characteristics` | percent | **PASS** | 3140 | 0 | 54.84 | 72.59 | 100 | 0 | — | % Population over 21 years |  |
| `WhiteP` | `Race_Ethnicity` | percent | **PASS** | 3140 | 0 | 9.58 | 89.1 | 99.22 | 0 | — | % White Population | Percentage of population with race identified as white alone |
| `AmIndP` | `Race_Ethnicity` | percent | **PASS** | 3140 | 0 | 0 | 0.4 | 88.1 | 0 | — | % Native American/Alaska Native Population | Percentage of population with race identified as Native American or Alaska Nativ… |
| `BlackP` | `Race_Ethnicity` | percent | **PASS** | 3140 | 0 | 0 | 2.01 | 85.68 | 0 | — | % Black/African American Populationw | Percentage of population with race identified as Black or African American alone |
| `VacantP` | `Housing_Variables` | percent | **PASS** | 3140 | 0 | 1.97 | 14.73 | 78.79 | 0 | — | Vacant Housing Units % | Percentage of vacant housing units |
| `EduHsP` | `Educational_Characteristics` | percent | **PASS** | 3140 | 0 | 8.15 | 36.09 | 74.36 | 0 | — | % Population aged 25 years and over whose highest  |  |
| `HispP` | `Race_Ethnicity` | percent | **PASS** | 3140 | 0 | 0 | 2.02 | 66.42 | 0 | — | % Hispanic/Latinx Population | Percentage of population with ethnicity identified as of Hispanic or Latinx orig… |
| `Age15_44P` | `Demographic_Characteristics` | percent | **PASS** | 3140 | 0 | 20.25 | 36.53 | 66.24 | 0 | — | % Population: Age 15-44 | Percentage of population below 45 years of age |
| `EduNoHsP` | `Educational_Characteristics` | percent | **PASS** | 3140 | 0 | 0.69 | 15.39 | 52.1 | 0 | — | % Population aged 25 years and over with less than |  |
| `PacIsP` | `Race_Ethnicity` | percent | **PASS** | 3140 | 0 | 0 | 0.03 | 48.89 | 0 | — | % Native Hawaiian & Other PI Population | Percentage of population with race identified as Native Hawaiian and Other Pacif… |
| `PovP` | `Economic_Characteristics` | percent | **PASS** | 3140 | 0 | 0 | 15.58 | 47.72 | 0 | — | Poverty % | Number of individuals earning below the poverty income threshold as a percentage… |
| `AsianP` | `Race_Ethnicity` | percent | **PASS** | 3140 | 0 | 0 | 0.475 | 43.89 | 0 | — | % Asian Population | Percentage of population with race identified as Asian alone |
| `Ovr65P` | `Demographic_Characteristics` | percent | **PASS** | 3140 | 0 | 3.47 | 15.57 | 43.38 | 0 | — | % Population: Age 65+ | Percentage of population over 65 |
| `BachelorsP` | `Educational_Characteristics` | percent | **PASS** | 3140 | 0 | 1.95 | 11.64 | 42.18 | 0 | — | % Persons aged 25 years and over with a bachelor’s |  |
| `GradSclP` | `Educational_Characteristics` | percent | **PASS** | 3140 | 0 | 0 | 5.335 | 40.62 | 0 | — | % Population aged 25 years and over with a graduat |  |
| `ChildrenP` | `Demographic_Characteristics` | percent | **PASS** | 3140 | 0 | 0 | 23.33 | 40.13 | 0 | — | Children % | Percentage of population under age 18 |
| `SomeCollegeP` | `Educational_Characteristics` | percent | **PASS** | 3140 | 0 | 0 | 17.01 | 37.12 | 0 | — | % Population 25 years and over with some college,  |  |
| `OtherP` | `Race_Ethnicity` | percent | **PASS** | 3140 | 0 | 0.26 | 3.06 | 34.99 | 0 | — | % Other (race) Population | Percentage of Population with race not mentioned in any of the options above (in… |
| `DisbP` | `Population_withDisability` | percent | **PASS** | 3140 | 0 | 3.3 | 14.9 | 32.4 | 0 | — | % Population with Disability | Percentage of civilian non institutionalized population with a disability |
| `TwoRaceP` | `Race_Ethnicity` | percent | **PASS** | 3140 | 0 | 0.1 | 1.61 | 29.47 | 0 | — | % Population identifying as two or more races |  |
| `VetP` | `Veteran_Population` | percent | **PASS** | 3140 | 0 | 2.35 | 10.78 | 28.14 | 0 | — | % Veteran Population | Percent of population that are veterans |
| `MaleP` | `Demographic_Characteristics` | percent | **PASS** | 3140 | 0 | 0 | 13.42 | 22.38 | 0 | — | % Population that is Male |  |
| `FemP` | `Demographic_Characteristics` | percent | **PASS** | 3140 | 0 | 0 | 12.71 | 22.07 | 0 | — | % Population that is Female |  |
| `UnempP` | `Economic_Characteristics` | percent | **PASS** | 3140 | 0 | 0 | 7.58 | 21.53 | 0 | — | Unemployment % | The number of unemployed individuals as a percentage of the civilian labor force |
| `GiniCoeff` | `Foreclosure_Rate` | other | **PASS** | 3140 | 0 | 0.3161 | 0.4325 | 0.5994 | — | — | Income Inequality (Gini Coefficient) | Income Inequality (Gini Coefficient) |

---

### `county-2014`

Audited columns: **1** | FAIL: **0**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `OdMortRt` | `Opioid_Outcomes` | other | **PASS** | 3132 | 10 | 3.2 | 14.25 | 71.5 | — | — | Overdose Mortality Rate | Overdose mortality rate |

---

### `county-2015`

Audited columns: **2** | FAIL: **0**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `OdMortRt` | `Opioid_Outcomes` | other | **PASS** | 3132 | 10 | 3.7 | 15.7 | 93.5 | — | — | Overdose Mortality Rate | Overdose mortality rate |
| `DmySgrg` | `Unique_Communities` | other | **PASS** | 3142 | 0 | 0 | 0 | 1 | — | — | Hypersegregated Cities | Dummy variable for whether county is part of a hypersegregated city or its metro… |

---

### `county-2016`

Audited columns: **5** | FAIL: **0**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `TtlPrPp` | `Prison_Incarceration_Rates` | integer | **PASS** | 2291 | 851 | 0 | 120 | 4.294e+04 | — | — | Total Prison Population Count | Total Prison Population Count |
| `TtlPrAPp` | `Prison_Incarceration_Rates` | integer | **PASS** | 2241 | 901 | 0 | 64 | 1.201e+04 | — | — | Prison Prison Admissions Count | Prison Prison Admissions Count |
| `TtlPrPpr` | `Prison_Incarceration_Rates` | other | **PASS** | 2291 | 851 | 0 | 611 | 8738 | — | — | Total Prison Population Rate | Total Prison Population Rate |
| `TtlPrAPpr` | `Prison_Incarceration_Rates` | other | **PASS** | 2241 | 901 | 0 | 284.6 | 2713 | — | — | Total Prison Admission Rate | Prison Prison Admissions Rate |
| `OdMortRt` | `Opioid_Outcomes` | other | **PASS** | 3132 | 10 | 3.9 | 17.6 | 85.7 | — | — | Overdose Mortality Rate | Overdose mortality rate |

---

### `county-2017`

Audited columns: **8** | FAIL: **0**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `TtlJlAdmr` | `Jail_Incarceration_Rates` | other | **PASS** | 2933 | 209 | 0 | 6563 | 4.485e+05 | — | — | Total jail admission rate | Total Jail Admissions Rate, ASJ/COJ Data |
| `TtlJlAdm` | `Jail_Incarceration_Rates` | other | **PASS** | 2933 | 209 | 0 | 1248 | 1.59e+05 | — | — | Total Jail Admissions Count, ASJ/COJ Data | Total Jail Admissions Count, ASJ/COJ Data |
| `TtlJlPpr` | `Jail_Incarceration_Rates` | other | **PASS** | 2962 | 180 | 0 | 388.3 | 2.643e+04 | — | — | Total Jail Population Rate | Total Jail Population Rate, ASJ/COJ Data |
| `TtlJlPp` | `Jail_Incarceration_Rates` | other | **PASS** | 2962 | 180 | 0 | 80.83 | 1.829e+04 | — | — | Total Jail Population Count, ASJ/COJ Data | Total Jail Population Count, ASJ/COJ Data |
| `TtlJlPrtr` | `Jail_Incarceration_Rates` | other | **PASS** | 2963 | 179 | 0 | 226.2 | 1.51e+04 | — | — | Pretrial Jail Population Rate | Pretrial Jail Population Rate |
| `TtlJlPrt` | `Jail_Incarceration_Rates` | other | **PASS** | 2963 | 179 | 0 | 42 | 1.077e+04 | — | — | Pretrial Jail Population Count | Pretrial Jail Population Count |
| `OdMortRt` | `Opioid_Outcomes` | other | **PASS** | 3132 | 10 | 4.1 | 18.8 | 126.5 | — | — | Overdose Mortality Rate | Overdose mortality rate |
| `PrcNtvRsrv` | `Unique_Communities` | percent | **WARN** | 3142 | 0 | 0 | 0 | 1 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | Native American & Tribal Lands | Percentage of county land area that belongs to Native American reservation(s) |

---

### `county-2018`

Audited columns: **89** | FAIL: **6**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `TotWrkE` | `Employment_Trends` | count | **FAIL** | 3139 | 1 | 36 | 1.074e+04 | 4.87e+06 | — | value > TotTracts on same row: 3139 rows; very large max: 4.87e+06 | Count of Working Population | Estimated count of working population |
| `Age15_44` | `Demographic_Characteristics` | percent | **FAIL** | 3140 | 0 | 18 | 9349 | 4.391e+06 | 3135 | max 4.391e+06 > 100; rows > 100: 3135 | % Population: Age 15-44 | Total population between age 15-44 |
| `TotUnits` | `Housing_Variables` | count | **FAIL** | 3140 | 0 | 70 | 1.248e+04 | 3.524e+06 | — | value > TotTracts on same row: 3140 rows; very large max: 3.524e+06 | Total Occupied Housing Units | Count of total occupied housing units |
| `EssnWrkE` | `Employment_Trends` | count | **FAIL** | 3139 | 1 | 27 | 6008 | 2.122e+06 | — | value > TotTracts on same row: 3139 rows; very large max: 2.122e+06 | Count of Essential Workers | Estimated count of population employed in essential occupations. |
| `OtherE` | `Race_Ethnicity` | count | **FAIL** | 3140 | 0 | 0 | 232 | 2.121e+06 | — | value > TotTracts on same row: 2942 rows; very large max: 2.121e+06 | Count Other (race) Population | Count of Population with race not mentioned in any of the options above (include… |
| `Ovr65` | `Demographic_Characteristics` | percent | **FAIL** | 3140 | 0 | 12 | 4630 | 1.299e+06 | 3132 | max 1.299e+06 > 100; rows > 100: 3132 | % Population: Age 65+ | Percentage of population between ages of 15 & 24 |
| `TotPop` | `Demographic_Characteristics` | integer | **WARN** | 3140 | 0 | 75 | 2.575e+04 | 1.01e+07 | — | very large max: 1.01e+07 | Total Population | Total population |
| `TotPopHh` | `Household_Characteristics` | integer | **WARN** | 3140 | 0 | 63 | 2.482e+04 | 9.921e+06 | — | very large max: 9.921e+06 | Total Population in Households | Total number of people in households |
| `Ovr16` | `Demographic_Characteristics` | other | **PASS** | 3139 | 1 | 71 | 2.08e+04 | 8.115e+06 | — | — | Count persons over 16 years |  |
| `Ovr18` | `Demographic_Characteristics` | other | **PASS** | 3140 | 0 | 71 | 2.016e+04 | 7.852e+06 | — | — | Count persons over 18 years |  |
| `Ovr21` | `Demographic_Characteristics` | other | **PASS** | 3140 | 0 | 60 | 1.742e+04 | 6.757e+06 | — | — | Count persons over 21 years |  |
| `WhiteE` | `Race_Ethnicity` | other | **PASS** | 3140 | 0 | 16 | 2.19e+04 | 5.187e+06 | — | — | Count White Population | Count persons with race identified as white alone. Estimated count in non-decenn… |
| `HisE` | `Race_Ethnicity` | other | **PASS** | 3140 | 0 | 0 | 1048 | 4.894e+06 | — | — | Count Hispanic/Latinx Population | Count persons with ethnicity identified as of Hispanic or Latinx origin. Estimat… |
| `AsianE` | `Race_Ethnicity` | other | **PASS** | 3140 | 0 | 0 | 147 | 1.47e+06 | — | — | Count Asian Population | Count population with race identified as Asian alone. Estimated count in non-dec… |
| `BlackE` | `Race_Ethnicity` | other | **PASS** | 3140 | 0 | 0 | 796.5 | 1.23e+06 | — | — | Count Black/African American Populationw | Count population with race identified as Black or African American alone. Estima… |
| `TwoRaceE` | `Race_Ethnicity` | other | **PASS** | 3140 | 0 | 0 | 493 | 3.977e+05 | — | — | Count Population identifying as two or more races | Count persons identifying as two or more races. Estimated count in non-decennial… |
| `TotVetPop` | `Veteran_Population` | integer | **PASS** | 3140 | 0 | 0 | 1722 | 2.705e+05 | — | — | Total Veteran Population | Total Veteran population |
| `AreaSqMi` | `Alcohol_Outlet_Density` | other | **PASS** | 3140 | 0 | 2.05 | 616 | 1.456e+05 | — | — | Land Area (Square Miles) | Land area of geography in sq miles |
| `PacIsE` | `Race_Ethnicity` | other | **PASS** | 3140 | 0 | 0 | 5 | 9.395e+04 | — | — | Count Native Hawaiian & Other PI Population | Count population with race identified as Native Hawaiian and Other Pacific Islan… |
| `AmIndE` | `Race_Ethnicity` | other | **PASS** | 3140 | 0 | 0 | 118 | 8.27e+04 | — | — | Count Native American/Alaska Native Population | Count population with race identified as Native American or Alaska Native alone.… |
| `PciE` | `Economic_Characteristics` | integer | **PASS** | 3139 | 1 | 1.093e+04 | 2.625e+04 | 7.283e+04 | — | — | Per Capita Income | Per capita income for individuals in the past 12 months (in 2018 inflation-adjus… |
| `MedInc` | `Economic_Characteristics` | integer | **PASS** | 3138 | 2 | 7506 | 2.62e+04 | 6.709e+04 | — | — | Median Income | Median income for individuals in the past 12 months (in 2018 inflation-adjusted … |
| `UnitDens` | `Housing_Variables` | other | **PASS** | 3140 | 0 | 0.03 | 21.45 | 3.859e+04 | — | — | Housing Unit Density | Number of housing units per square mile of land area |
| `TotTracts` | `Access_FQHCs` | tract_total | **PASS** | 3140 | 0 | 1 | 6 | 2347 | — | — | Total Census Tract Count | Total number of census tracts within the state. |
| `AlcTot` | `Alcohol_Outlet_Density` | integer | **PASS** | 2567 | 573 | 1 | 4 | 1563 | — | — | Total Alcohol Outlets | Total number of alcohol outlets |
| `ForDqTot` | `Foreclosure_Rate` | other | **PASS** | 3134 | 6 | 0 | 43.82 | 543 | — | — | Foreclosure & Delinquency Count | Estimated number of mortgages to start foreclosure process or be seriously delin… |
| `SRatio18` | `Demographic_Characteristics` | other | **PASS** | 3140 | 0 | 69.15 | 96.5 | 410.3 | — | — | Sex ratio among adults aged 18 and older (males pe |  |
| `SRatio` | `Demographic_Characteristics` | other | **PASS** | 3140 | 0 | 70.61 | 98.5 | 376.1 | — | — | Sex ratio for the total population (males per 100  |  |
| `SRatio65` | `Demographic_Characteristics` | other | **PASS** | 3140 | 0 | 0 | 82.59 | 220 | — | — | Sex ratio among seniors aged 65 and older (males p |  |
| `OdMortRt` | `Opioid_Outcomes` | other | **PASS** | 3131 | 9 | 4.4 | 18.8 | 106.6 | — | — | Overdose Mortality Rate | Overdose mortality rate |
| `EngProf` | `Educational_Characteristics` | other | **PASS** | 3140 | 0 | 51.18 | 98.29 | 100 | — | — | Proportion of the population aged 5+ who speak a l |  |
| `RspRt` | `Social_Capital` | percent | **PASS** | 3140 | 0 | 68.9 | 96.1 | 100 | 0 | — | Response Rate | Percent of units interviewed from total units intended for interview |
| `WhiteP` | `Race_Ethnicity` | percent | **PASS** | 3140 | 0 | 9.35 | 89.65 | 100 | 0 | — | % White Population | Percentage of population with race identified as white alone |
| `HispP` | `Race_Ethnicity` | percent | **PASS** | 3140 | 0 | 0 | 4.1 | 99.07 | 0 | — | % Hispanic/Latinx Population | Percentage of population with ethnicity identified as of Hispanic or Latinx orig… |
| `RentalP` | `Housing_Variables` | percent | **PASS** | 3140 | 0 | 7.6 | 27.38 | 95.74 | 0 | — | Rentals % | Percentage of occupied housing units that are rented |
| `Ovr16P` | `Demographic_Characteristics` | percent | **PASS** | 3139 | 1 | 63.81 | 80.28 | 94.67 | 0 | — | % Population over 16 years |  |
| `Ovr18P` | `Demographic_Characteristics` | percent | **PASS** | 3140 | 0 | 59.7 | 77.69 | 94.67 | 0 | — | % Population over 18 years |  |
| `VacantP` | `Housing_Variables` | percent | **PASS** | 3140 | 0 | 3.01 | 16.27 | 88.26 | 0 | — | Vacant Housing Units % | Percentage of vacant housing units |
| `BlackP` | `Race_Ethnicity` | percent | **PASS** | 3140 | 0 | 0 | 2.27 | 87.41 | 0 | — | % Black/African American Populationw | Percentage of population with race identified as Black or African American alone |
| `Ovr21P` | `Demographic_Characteristics` | percent | **PASS** | 3140 | 0 | 50.67 | 66.8 | 87.22 | 0 | — | % Population over 21 years |  |
| `AmIndP` | `Race_Ethnicity` | percent | **PASS** | 3140 | 0 | 0 | 0.35 | 85.53 | 0 | — | % Native American/Alaska Native Population | Percentage of population with race identified as Native American or Alaska Nativ… |
| `MaleP` | `Demographic_Characteristics` | percent | **PASS** | 3140 | 0 | 41.39 | 49.62 | 79 | 0 | — | % Population that is Male |  |
| `EssnWrkP` | `Employment_Trends` | percent | **PASS** | 3139 | 1 | 17 | 53.46 | 75 | 0 | — | Essential Workers % | Percentage of population employed in essential occupations. |
| `HghRskP` | `Employment_Trends` | percent | **PASS** | 3139 | 1 | 3.83 | 27.5 | 71.92 | 0 | — | Employed % - High Risk of Injury | Percentage of population employed in following industries: agriculture, forestry… |
| `NonRelNfhhP` | `Household_Characteristics` | percent | **PASS** | 3140 | 0 | 0 | 16.73 | 68.5 | 0 | — | % Nonrelatives in Non-family Households | Percent of people living in non-family households that are not related |
| `Age15_44P` | `Demographic_Characteristics` | percent | **PASS** | 3140 | 0 | 16.37 | 35.73 | 66.4 | 0 | — | % Population: Age 15-44 | Percentage of population below 45 years of age |
| `EduNoHsP` | `Educational_Characteristics` | percent | **PASS** | 3140 | 0 | 1.18 | 12.08 | 66.34 | 0 | — | % Population aged 25 years and over with less than |  |
| `LngTermP` | `Housing_Variables` | percent | **PASS** | 3140 | 0 | 9.31 | 28.76 | 59.45 | 0 | — | Long-Term Occupancy % | Percentage of population who moved into their current housing more than 20 years… |
| `MobileP` | `Housing_Variables` | percent | **PASS** | 3140 | 0 | 0 | 10.91 | 59.29 | 0 | — | Mobile Homes % | Percentage of total housing units categorized as mobile housing structures |
| `FemP` | `Demographic_Characteristics` | percent | **PASS** | 3140 | 0 | 21 | 50.38 | 58.61 | 0 | — | % Population that is Female |  |
| `OtherP` | `Race_Ethnicity` | percent | **PASS** | 3140 | 0 | 0 | 3.155 | 58.29 | 0 | — | % Other (race) Population | Percentage of Population with race not mentioned in any of the options above (in… |
| `EduHsP` | `Educational_Characteristics` | percent | **PASS** | 3140 | 0 | 5.47 | 34.56 | 55.62 | 0 | — | % Population aged 25 years and over whose highest  |  |
| `Ovr65P` | `Demographic_Characteristics` | percent | **PASS** | 3140 | 0 | 3.8 | 18.04 | 55.6 | 0 | — | % Population: Age 65+ | Percentage of population over 65 |
| `PovP` | `Economic_Characteristics` | percent | **PASS** | 3139 | 1 | 2.3 | 14.7 | 55.1 | 0 | — | Poverty % | Number of individuals earning below the poverty income threshold as a percentage… |
| `BachelorsP` | `Educational_Characteristics` | percent | **PASS** | 3140 | 0 | 0 | 13.04 | 47.99 | 0 | — | % Persons aged 25 years and over with a bachelor’s |  |
| `GradSclP` | `Educational_Characteristics` | percent | **PASS** | 3140 | 0 | 0 | 6.21 | 43.24 | 0 | — | % Population aged 25 years and over with a graduat |  |
| `AsianP` | `Race_Ethnicity` | percent | **PASS** | 3140 | 0 | 0 | 0.61 | 42.51 | 0 | — | % Asian Population | Percentage of population with race identified as Asian alone |
| `HltCrP` | `Employment_Trends` | percent | **PASS** | 3139 | 1 | 0 | 13.81 | 38.8 | 0 | — | Employed % - Health Care | Percentage of population employed in health care and social assistance industrie… |
| `DisbP` | `Population_withDisability` | percent | **PASS** | 3140 | 0 | 3.8 | 15.45 | 33.7 | 0 | — | % Population with Disability | Percentage of civilian non institutionalized population with a disability |
| `ForDqP` | `Foreclosure_Rate` | percent | **PASS** | 3134 | 6 | 0 | 9.85 | 33.6 | 0 | — | Foreclosure & Delinquency % | Estimated percent of mortgages to start foreclosure process or be seriously deli… |
| `SomeCollegeP` | `Educational_Characteristics` | percent | **PASS** | 3140 | 0 | 7.25 | 17.86 | 32.5 | 0 | — | % Population 25 years and over with some college,  |  |
| `RetailP` | `Employment_Trends` | percent | **PASS** | 3139 | 1 | 0.84 | 11.36 | 28.58 | 0 | — | Employed % - Retail | Percentage of population employed in retail trade industry |
| `UnempP` | `Economic_Characteristics` | percent | **PASS** | 3139 | 1 | 0 | 5.4 | 26.4 | 0 | — | Unemployment % | The number of unemployed individuals as a percentage of the civilian labor force |
| `VetP` | `Veteran_Population` | percent | **PASS** | 3140 | 0 | 0 | 8.695 | 25.52 | 0 | — | % Veteran Population | Percent of population that are veterans |
| `PacIsP` | `Race_Ethnicity` | percent | **PASS** | 3140 | 0 | 0 | 0.02 | 25.33 | 0 | — | % Native Hawaiian & Other PI Population | Percentage of population with race identified as Native Hawaiian and Other Pacif… |
| `AlcDens` | `Alcohol_Outlet_Density` | other | **PASS** | 2567 | 573 | 0 | 0.01 | 15.89 | — | — | Alcohol Outlets Density | Number of alcohol outlets per square mile |
| `NonRelFhhP` | `Household_Characteristics` | percent | **PASS** | 3140 | 0 | 0 | 2.595 | 10.41 | 0 | — | % Nonrelatives in Family Households | Percent of people living in family households that are not related to family |
| `CenFlags` | `Urbanicity` | other | **PASS** | 54 | 3086 | 1 | 1 | 3 | — | — | Census Flags | Three different values indicating three things:
1 - Revised count, so urban and … |
| `IntrBlkWht` | `Residential_Segregation` | other | **PASS** | 3140 | 0 | 0 | 0.75 | 1 | — | — | Segregation: Interaction (Black) | Interaction index for Black and non-Hispanic White residents |
| `IntrHspWht` | `Residential_Segregation` | other | **PASS** | 3140 | 0 | 0 | 0.79 | 1 | — | — | Segregation: Interaction (Hispanic) | Interaction index for Hispanic and non-Hispanic White residents |
| `RcaRuralP` | `Urbanicity` | percent | **WARN** | 3140 | 0 | 0 | 0.5 | 1 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | % Tracts Rural (RUCA) | Percent census tracts in the county classified as Rural using RUCA codes |
| `RcaSubrbP` | `Urbanicity` | percent | **WARN** | 3140 | 0 | 0 | 0.15 | 1 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | % Tracts Suburban (RUCA) | Percent census tracts in the county classified as Suburban using RUCA codes |
| `RcaUrbanP` | `Urbanicity` | percent | **WARN** | 3140 | 0 | 0 | 0 | 1 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | % Tracts Urban (RUCA) | Percent census tracts in the county classified as Urban using RUCA codes |
| `SviSmryRnk` | `Social_Vulnerability_Indices` | other | **PASS** | 3139 | 1 | 0 | 0.5 | 1 | — | — | Social Vulnerability Index (SVI) Summary Ranking | Overall summary ranking |
| `SviTh1` | `Social_Vulnerability_Indices` | other | **PASS** | 3139 | 1 | 0 | 0.5 | 1 | — | — | Social Vulnerability Index (SVI) 1 | SVI Ranking, Theme 1: Socioeconomic |
| `SviTh2` | `Social_Vulnerability_Indices` | other | **PASS** | 3140 | 0 | 0 | 0.5 | 1 | — | — | Social Vulnerability Index (SVI) 2 | SVI Ranking, Theme 2: Household Composition & Disability |
| `SviTh3` | `Social_Vulnerability_Indices` | other | **PASS** | 3140 | 0 | 0 | 0.5 | 1 | — | — | Social Vulnerability Index (SVI) 3 | SVI Ranking, Theme 3: Minority Status & Language |
| `SviTh4` | `Social_Vulnerability_Indices` | other | **PASS** | 3140 | 0 | 0 | 0.5 | 1 | — | — | Social Vulnerability Index (SVI) 4 | SVI Ranking, Theme 4: Housing Type & Transportation |
| `DsmAs` | `Residential_Segregation` | other | **PASS** | 3140 | 0 | 0 | 0.43 | 0.99 | — | — | Segregation: Dissimilarity (Asian) | Dissimilarity index for Asian and non-Hispanic White residents |
| `IntrAsWht` | `Residential_Segregation` | other | **PASS** | 3140 | 0 | 0 | 0.79 | 0.99 | — | — | Segregation: Interaction (Asian) | Area (in square meters) of park or green space in a state). |
| `IsoHsp` | `Residential_Segregation` | other | **PASS** | 3140 | 0 | 0 | 0.06 | 0.99 | — | — | Segregation: Isolation (Hispanic) | Isolation index for Hispanic and non-Hispanic White residents |
| `DsmBlk` | `Residential_Segregation` | other | **PASS** | 3140 | 0 | 0 | 0.41 | 0.96 | — | — | Segregation: Dissimilarity (Black) | Dissimilarity index for Black and non-Hispanic White residents |
| `DsmHsp` | `Residential_Segregation` | other | **PASS** | 3140 | 0 | 0 | 0.3 | 0.91 | — | — | Segregation: Dissimilarity (Hispanic) | Dissimilarity index for Hispanic and non-Hispanic White residents |
| `IsoBlk` | `Residential_Segregation` | other | **PASS** | 3140 | 0 | 0 | 0.05 | 0.88 | — | — | Segregation: Isolation (Black) | Isolation index for Black and non-Hispanic White residents |
| `GiniCoeff` | `Foreclosure_Rate` | other | **PASS** | 3139 | 1 | 0.26 | 0.44 | 0.66 | — | — | Income Inequality (Gini Coefficient) | Income Inequality (Gini Coefficient) |
| `IsoAs` | `Residential_Segregation` | other | **PASS** | 3140 | 0 | 0 | 0.01 | 0.51 | — | — | Segregation: Isolation (Asian) | Isolation index for Asian and non-Hispanic White residents |
| `ChildrenP` | `Demographic_Characteristics` | percent | **WARN** | 3140 | 0 | 0.05 | 0.22 | 0.4 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | Children % | Percentage of population under age 18 |
| `Ndvi` | `Greenspace_Measures` | other | **PASS** | 3107 | 33 | 0.02 | 0.17 | 0.35 | — | — | NDVI Average | Average normalized difference vegetation index, a measure of greenness used to d… |
| `AlcPerCap` | `Alcohol_Outlet_Density` | other | **PASS** | 2567 | 573 | 0 | 0 | 0 | — | — | Alcohol Outlets per Capita | Number of alcohol outlets per capita |

---

### `county-2019`

Audited columns: **9** | FAIL: **0**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `TtlPrPp` | `Prison_Incarceration_Rates` | integer | **PASS** | 2542 | 600 | 4 | 144 | 4.03e+04 | — | — | Total Prison Population Count | Total Prison Population Count |
| `TtlPrPpr` | `Prison_Incarceration_Rates` | other | **PASS** | 2542 | 600 | 40.1 | 589.3 | 1.068e+04 | — | — | Total Prison Population Rate | Total Prison Population Rate |
| `TtlPrAPp` | `Prison_Incarceration_Rates` | integer | **PASS** | 2148 | 994 | 4 | 72 | 9519 | — | — | Prison Prison Admissions Count | Prison Prison Admissions Count |
| `TtlPrAPpr` | `Prison_Incarceration_Rates` | other | **PASS** | 2147 | 995 | 16.51 | 310.7 | 3556 | — | — | Total Prison Admission Rate | Prison Prison Admissions Rate |
| `RxAvTmDr` | `Access_Pharmacies` | time_minutes | **WARN** | 3126 | 16 | 0 | 7.96 | 1667 | — | max minutes 1667 > 1440 | Avg. Driving Time (min) to nearest Pharmacy  | Average driving time (minutes) across tracts in state to nearest pharmacy. |
| `RxCtTmDr` | `Access_Pharmacies` | tract_count | **PASS** | 3126 | 16 | 0 | 6 | 1319 | — | — | Tracts with Pharmacy (30-min drive) | Number of tracts with pharmacy within a 30-min driving range |
| `OdMortRt` | `Opioid_Outcomes` | other | **PASS** | 3132 | 10 | 3 | 15.4 | 117.3 | — | — | Overdose Mortality Rate | Overdose mortality rate |
| `NoIntP` | `Internet_Access` | percent | **PASS** | 3142 | 0 | 2.49 | 19.46 | 59.55 | 0 | — | Households without Internet Access % | Percentage of Households without Internet access |
| `RxTmDrP` | `Access_Pharmacies` | percent | **WARN** | 3126 | 16 | 0 | 1 | 1 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | % tracts with Pharmacy (30-min drive) | Percent of tracts with pharmacy within a 30-min driving range |

---

### `county-2020`

Audited columns: **114** | FAIL: **1**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `RentalP` | `Housing_Variables` | percent | **FAIL** | 3141 | 80 | 9.8 | 62.6 | 255.8 | 266 | max 255.8 > 100; rows > 100: 266 | Rentals % | Percentage of occupied housing units that are rented |
| `TotPop` | `Demographic_Characteristics` | integer | **WARN** | 3141 | 80 | 117 | 2.576e+04 | 1.004e+07 | — | very large max: 1.004e+07 | Total Population | Total population |
| `TotPopHh` | `Household_Characteristics` | integer | **WARN** | 3141 | 80 | 117 | 2.488e+04 | 9.858e+06 | — | very large max: 9.858e+06 | Total Population in Households | Total number of people in households |
| `TotVetPop` | `Veteran_Population` | integer | **WARN** | 3141 | 80 | 91 | 2.018e+04 | 7.857e+06 | — | very large max: 7.857e+06 | Total Veteran Population | Total Veteran population |
| `TotWrkE` | `Employment_Trends` | count | **WARN** | 3141 | 80 | 71 | 1.1e+04 | 4.909e+06 | — | very large max: 4.909e+06 | Count of Working Population | Estimated count of working population |
| `TotUnits` | `Housing_Variables` | count | **WARN** | 3141 | 80 | 87 | 1.254e+04 | 3.56e+06 | — | very large max: 3.56e+06 | Total Occupied Housing Units | Count of total occupied housing units |
| `HsdTot` | `Household_Characteristics` | other | **PASS** | 3143 | 78 | 62 | 9998 | 3.333e+06 | — | — | Total households |  |
| `MedInc` | `Economic_Characteristics` | integer | **PASS** | 3141 | 80 | 1.646e+04 | 3.438e+04 | 8.402e+04 | — | — | Median Income | Median income for individuals in the past 12 months (in 2018 inflation-adjusted … |
| `PciE` | `Economic_Characteristics` | integer | **PASS** | 3141 | 80 | 1.028e+04 | 2.807e+04 | 7.877e+04 | — | — | Per Capita Income | Per capita income for individuals in the past 12 months (in 2018 inflation-adjus… |
| `UnitDens` | `Housing_Variables` | other | **PASS** | 3141 | 80 | 0 | 21.7 | 3.898e+04 | — | — | Housing Unit Density | Number of housing units per square mile of land area |
| `BupAvTmWk` | `Access_MOUDs` | time_minutes | **WARN** | 1865 | 1356 | 0 | 108.8 | 5349 | — | max minutes 5349 > 1440 | Walking Time (min) to Nearest Buprenorphine Provid | Average walking time (minutes) across tracts in county to nearest buprenorphine … |
| `NaltAvTmBk` | `Access_MOUDs` | time_minutes | **WARN** | 2426 | 795 | 0 | 71 | 2933 | — | max minutes 2933 > 1440 | Biking Time (min) to Nearest Naltrexone Provider | Average biking time (minutes) across tracts in county to nearest naltrexone prov… |
| `NaltAvTmWk` | `Access_MOUDs` | time_minutes | **WARN** | 835 | 2386 | 0 | 127 | 2758 | — | max minutes 2758 > 1440 | Walking Time (min) to Nearest Naltrexone Provider | Average walking time (minutes) across tracts in county to nearest naltrexone pro… |
| `MetAvTmWk` | `Access_MOUDs` | time_minutes | **WARN** | 109 | 3112 | 0 | 117.2 | 1876 | — | max minutes 1876 > 1440 | Walking Time (min) to Nearest Methadone Provide | Average walking time (minutes) across tracts in county to nearest methadone prov… |
| `HospAvTmDr` | `Access_Hospitals` | time_minutes | **WARN** | 3127 | 94 | 0 | 15.33 | 1667 | — | max minutes 1667 > 1440 | Avg. Driving Time to nearest Hospital | Average driving time (minutes) across tracts in state to nearest hospital. |
| `SutpAvTmDr` | `Access_SubstanceUseTreatment` | time_minutes | **WARN** | 3124 | 97 | 0 | 16.49 | 1566 | — | max minutes 1566 > 1440 | Driving Time (min) to nearest Substance Use Treatm | Average driving time (minutes) across tracts in state to nearest Substance Use T… |
| `BupCtTmDr` | `Access_MOUDs` | tract_count | **PASS** | 3102 | 119 | 0 | 5 | 1319 | — | — | Tracts with Buprenorphine Provider within 30-min ( | Number of tracts with buprenorphine provider within a 30-min driving range |
| `FqhcCtTmDr` | `Access_FQHCs` | tract_count | **PASS** | 3115 | 106 | 0 | 4 | 1319 | — | — | Count of Tracts within 30-min drive of Federally Q | Number of tracts with Federally Qualified Health Center within a 30-min driving … |
| `MetCtTmDr` | `Access_MOUDs` | tract_count | **PASS** | 2564 | 657 | 0 | 0 | 1319 | — | — | Tracts with Methadone Provider within 30-min (driv | Number of tracts with methadone provider within a 30-min driving range |
| `MhCtTmDr` | `Access_Mental_Health` | tract_count | **PASS** | 3126 | 95 | 0 | 5 | 1319 | — | — | Tracts with Mental Health Provider (30-min drive) | Number of tracts with a mental health provider within a 30-min driving range. |
| `NaltCtTmDr` | `Access_MOUDs` | tract_count | **PASS** | 3033 | 188 | 0 | 3 | 1319 | — | — | Tracts with Naltrexone Provider within 30-min (dri | Number of tracts with naltrexone provider within a 30-min driving range |
| `SutpCtTmDr` | `Access_SubstanceUseTreatment` | tract_count | **PASS** | 3124 | 97 | 0 | 5 | 1319 | — | — | Tracts with Substance Use Treatment (SUT) program  | Number of tracts with Substance Use Treatment within a 30-min driving range. |
| `HospCtTmDr` | `Access_Hospitals` | tract_count | **PASS** | 3127 | 94 | 0 | 5 | 1318 | — | — | Tracts with Hospital (30-min drive) | Number of tracts with hospital within a 30-min driving range |
| `BupCtTmBk` | `Access_MOUDs` | tract_count | **PASS** | 2971 | 250 | 0 | 2 | 1315 | — | — | Tracts with Buprenorphine Provider within 30-min ( | Number of tracts with buprenorphine provider within a 30-min biking range |
| `NaltCtTmBk` | `Access_MOUDs` | tract_count | **PASS** | 2426 | 795 | 0 | 1 | 1311 | — | — | Tracts with Naltrexone Provider within 30-min (bik | Number of tracts with naltrexone provider within a 30-min biking range |
| `MetAvTmBk` | `Access_MOUDs` | time_minutes | **PASS** | 1356 | 1865 | 0 | 113.7 | 1278 | — | — | Biking Time (min) to Nearest Methadone Provider | Average biking time (minutes) across tracts in county to nearest methadone provi… |
| `MetCtTmBk` | `Access_MOUDs` | tract_count | **PASS** | 1356 | 1865 | 0 | 0 | 1066 | — | — | Tracts with Methadone Provider within 30-min (biki | Number of tracts with methadone provider within a 30-min biking range |
| `BupCtTmWk` | `Access_MOUDs` | tract_count | **PASS** | 1865 | 1356 | 0 | 2 | 1055 | — | — | Tracts with Buprenorphine Provider within 30-min ( | Number of tracts with buprenorphine provider within a 30-min walking range |
| `MhAvTmDr` | `Access_Mental_Health` | time_minutes | **PASS** | 3126 | 95 | 0 | 16.41 | 1045 | — | — | Driving Time (min) to nearest Mental Health Provid | Average driving time (minutes) across tracts in state to nearest mental health p… |
| `BupAvTmBk` | `Access_MOUDs` | time_minutes | **PASS** | 2971 | 250 | 0 | 50.87 | 991 | — | — | Biking Time (min) to Nearest Buprenorphine Provide | Average biking time (minutes) across tracts in county to nearest buprenorphine p… |
| `NaltCtTmWk` | `Access_MOUDs` | tract_count | **PASS** | 835 | 2386 | 0 | 1 | 837 | — | — | Tracts with Naltrexone Provider within 30-min (wal | Number of tracts with naltrexone provider within a 30-min walking range |
| `SRatio65` | `Demographic_Characteristics` | other | **PASS** | 3203 | 18 | 12.5 | 83.4 | 657.1 | — | — | Sex ratio among seniors aged 65 and older (males p |  |
| `OpRxRt` | `Opioid_Outcomes` | other | **PASS** | 3081 | 140 | 0 | 32.8 | 406.7 | — | — | Opioid Prescription Rate | Opioid prescription rate |
| `SRatio18` | `Demographic_Characteristics` | other | **PASS** | 3221 | 0 | 67.2 | 96.6 | 405.6 | — | — | Sex ratio among adults aged 18 and older (males pe |  |
| `MetCtTmWk` | `Access_MOUDs` | tract_count | **PASS** | 109 | 3112 | 0 | 1 | 389 | — | — | Tracts with Methadone Provider within 30-min (walk | Number of tracts with methadone provider within a 30-min walking range |
| `FqhcAvTmDr` | `Access_FQHCs` | time_minutes | **PASS** | 3115 | 106 | 0 | 16.56 | 338.5 | — | — | Average driving time to nearest Federally Qualifie | Average driving time (minutes) across tracts in state to nearest Federally Quali… |
| `NaltAvTmDr` | `Access_MOUDs` | time_minutes | **PASS** | 3033 | 188 | 0 | 28.69 | 286.6 | — | — | Driving Time (min) to Nearest Naltrexone Provider | Average driving time (minutes) across tracts in county to nearest naltrexone pro… |
| `BupAvTmDr` | `Access_MOUDs` | time_minutes | **PASS** | 3102 | 119 | 0 | 15.82 | 262.1 | — | — | Driving Time (min) to Nearest Buprenorphine Provid | Average driving time (minutes) across tracts in county to nearest buprenorphine … |
| `SRatio` | `Demographic_Characteristics` | other | **PASS** | 3221 | 0 | 72.4 | 98.4 | 244.1 | — | — | Sex ratio for the total population (males per 100  |  |
| `MetAvTmDr` | `Access_MOUDs` | time_minutes | **PASS** | 2564 | 657 | 0 | 47.08 | 241.4 | — | — | Driving Time (min) to Nearest Methadone Provider | Average driving time (minutes) across tracts in county to nearest methadone prov… |
| `OdMortRt` | `Opioid_Outcomes` | other | **PASS** | 3132 | 89 | 4 | 20 | 153.2 | — | — | Overdose Mortality Rate | Overdose mortality rate |
| `HisP` | `Race_Ethnicity` | percent | **PASS** | 3221 | 0 | 0 | 95.5 | 100 | 0 | — | % Population with ethnicity identified as of Hispa |  |
| `WhiteP` | `Race_Ethnicity` | percent | **PASS** | 3141 | 80 | 3.3 | 88.1 | 100 | 0 | — | % White Population | Percentage of population with race identified as white alone |
| `Ovr16P` | `Demographic_Characteristics` | percent | **PASS** | 3221 | 0 | 63.1 | 80.6 | 99.8 | 0 | — | % Population over 16 years |  |
| `Ovr18P` | `Demographic_Characteristics` | percent | **PASS** | 3221 | 0 | 57.3 | 78 | 99.8 | 0 | — | % Population over 18 years |  |
| `Ovr21P` | `Demographic_Characteristics` | percent | **PASS** | 3221 | 0 | 50.7 | 74.2 | 99.3 | 0 | — | % Population over 21 years |  |
| `OccupantP` | `Household_Characteristics` | percent | **PASS** | 3221 | 0 | 12.9 | 83.5 | 97.7 | 0 | — | % Occupied housing units |  |
| `OdMortRtAv` | `Opioid_Outcomes` | other | **PASS** | 3132 | 89 | 4.06 | 17.28 | 96.42 | — | — | Overdose Mortality Rate Average (2016-2020) | Average overdose mortality rate from 2016-2020 |
| `AmIndP` | `Race_Ethnicity` | percent | **PASS** | 3141 | 80 | 0 | 0.3 | 94.5 | 0 | — | % Native American/Alaska Native Population | Percentage of population with race identified as Native American or Alaska Nativ… |
| `BlackP` | `Race_Ethnicity` | percent | **PASS** | 3141 | 80 | 0 | 2.3 | 87.8 | 0 | — | % Black/African American Populationw | Percentage of population with race identified as Black or African American alone |
| `VacantP` | `Housing_Variables` | percent | **PASS** | 3141 | 80 | 2.3 | 16.2 | 87.1 | 0 | — | Vacant Housing Units % | Percentage of vacant housing units |
| `MrrdP` | `Marital_Status` | percent | **PASS** | 3143 | 78 | 20.9 | 52.9 | 83.1 | 0 | — | % Males aged 15 or older who are married and livin |  |
| `HsdTypM` | `Household_Characteristics` | percent | **PASS** | 3143 | 78 | 20.1 | 50.7 | 82.4 | 0 | — | % Married-couple household  |  |
| `EduNoHsP` | `Educational_Characteristics` | percent | **PASS** | 3143 | 78 | 1.4 | 11.2 | 78.1 | 0 | — | % Population aged 25 years and over with less than |  |
| `EssnWrkP` | `Employment_Trends` | percent | **PASS** | 3141 | 80 | 19.9 | 53 | 77.2 | 0 | — | Essential Workers % | Percentage of population employed in essential occupations. |
| `HghRskP` | `Employment_Trends` | percent | **PASS** | 3141 | 80 | 0.5 | 27.4 | 73.2 | 0 | — | Employed % - High Risk of Injury | Percentage of population employed in following industries: agriculture, forestry… |
| `NvMrrdP` | `Marital_Status` | percent | **PASS** | 3143 | 78 | 5.5 | 30.5 | 72.3 | 0 | — | % Males aged 15 or older who never got married |  |
| `HhldMA` | `Household_Characteristics` | percent | **PASS** | 3143 | 78 | 0 | 13.2 | 71 | 0 | — | % Male householder with no spouse/partner living a |  |
| `MaleP` | `Demographic_Characteristics` | percent | **PASS** | 3221 | 0 | 42 | 49.6 | 70.9 | 0 | — | % Population that is Male |  |
| `MedAge` | `Demographic_Characteristics` | other | **PASS** | 3221 | 0 | 22.2 | 41.4 | 68 | — | — | Median age |  |
| `HhldMS` | `Household_Characteristics` | percent | **PASS** | 3143 | 78 | 0 | 4.3 | 66.1 | 0 | — | % Male householder 65 years and over living alone |  |
| `LngTermP` | `Housing_Variables` | percent | **PASS** | 3141 | 80 | 1.2 | 25.8 | 63.8 | 0 | — | Long-Term Occupancy % | Percentage of population who moved into their current housing more than 20 years… |
| `Ovr62P` | `Demographic_Characteristics` | percent | **PASS** | 3221 | 0 | 5.6 | 23 | 63.6 | 0 | — | % Population over 62 years |  |
| `PovP` | `Economic_Characteristics` | percent | **PASS** | 3141 | 80 | 0 | 13.6 | 58.9 | 0 | — | Poverty % | Number of individuals earning below the poverty income threshold as a percentage… |
| `FemP` | `Demographic_Characteristics` | percent | **PASS** | 3221 | 0 | 29.1 | 50.4 | 58 | 0 | — | % Population that is Female |  |
| `Ovr65P` | `Demographic_Characteristics` | percent | **PASS** | 3141 | 80 | 2.1 | 18.9 | 57.8 | 0 | — | % Population: Age 65+ | Percentage of population over 65 |
| `MobileP` | `Housing_Variables` | percent | **PASS** | 3141 | 80 | 0 | 10.4 | 56.9 | 0 | — | Mobile Homes % | Percentage of total housing units categorized as mobile housing structures |
| `EduHsP` | `Educational_Characteristics` | percent | **PASS** | 3143 | 78 | 6.5 | 34.3 | 55 | 0 | — | % Population aged 25 years and over whose highest  |  |
| `SepartedP` | `Marital_Status` | percent | **PASS** | 3143 | 78 | 0 | 1.4 | 52.1 | 0 | — | % Males aged 15 years and over who are separated f |  |
| `DisbP` | `Population_withDisability` | percent | **PASS** | 3141 | 80 | 4.3 | 15.5 | 47.9 | 0 | — | % Population with Disability | Percentage of civilian non institutionalized population with a disability |
| `GradSclP` | `Educational_Characteristics` | percent | **PASS** | 3143 | 78 | 0 | 6.7 | 47.6 | 0 | — | % Population aged 25 years and over with a graduat |  |
| `BachelorsP` | `Educational_Characteristics` | percent | **PASS** | 3143 | 78 | 0 | 13.6 | 43 | 0 | — | % Persons aged 25 years and over with a bachelor’s |  |
| `Und18P` | `Demographic_Characteristics` | percent | **PASS** | 3221 | 0 | 0.2 | 22 | 42.7 | 0 | — | % Population under 18 years old |  |
| `HltCrP` | `Employment_Trends` | percent | **PASS** | 3141 | 80 | 0 | 13.9 | 38.9 | 0 | — | Employed % - Health Care | Percentage of population employed in health care and social assistance industrie… |
| `SomeCollegeP` | `Educational_Characteristics` | percent | **PASS** | 3143 | 78 | 2.1 | 21.6 | 37.2 | 0 | — | % Population 25 years and over with some college,  |  |
| `NonRelFhhP` | `Household_Characteristics` | percent | **PASS** | 3141 | 80 | 0 | 5.8 | 36 | 0 | — | % Nonrelatives in Family Households | Percent of people living in family households that are not related to family |
| `HhldFA` | `Household_Characteristics` | percent | **PASS** | 3143 | 78 | 0 | 15.3 | 32.8 | 0 | — | % Female householder with no spouse/partner living |  |
| `UnempP` | `Economic_Characteristics` | percent | **PASS** | 3141 | 80 | 0 | 4.9 | 30.4 | 0 | — | Unemployment % | The number of unemployed individuals as a percentage of the civilian labor force |
| `DivrcdP` | `Marital_Status` | percent | **PASS** | 3143 | 78 | 0 | 11 | 25.6 | 0 | — | % Males 15 years and over who are divorced |  |
| `VetP` | `Veteran_Population` | percent | **PASS** | 3141 | 80 | 0 | 8.2 | 25.6 | 0 | — | % Veteran Population | Percent of population that are veterans |
| `RetailP` | `Employment_Trends` | percent | **PASS** | 3141 | 80 | 0 | 11.1 | 25.1 | 0 | — | Employed % - Retail | Percentage of population employed in retail trade industry |
| `NonRelNfhhP` | `Household_Characteristics` | percent | **PASS** | 3141 | 80 | 0 | 2.4 | 23.3 | 0 | — | % Nonrelatives in Non-family Households | Percent of people living in non-family households that are not related |
| `HhldFS` | `Household_Characteristics` | percent | **PASS** | 3143 | 78 | 0 | 8.6 | 22.6 | 0 | — | % Female householder 65 years and over living alon |  |
| `HsdTypCo` | `Household_Characteristics` | percent | **PASS** | 3143 | 78 | 0 | 6 | 19.9 | 0 | — | % Cohabiting couple household |  |
| `WidwdP` | `Marital_Status` | percent | **PASS** | 3143 | 78 | 0 | 3.2 | 18.9 | 0 | — | % Population aged 15 and over who are widowed |  |
| `OtherP` | `Race_Ethnicity` | percent | **PASS** | 3141 | 80 | 0 | 0.5 | 15.7 | 0 | — | % Other (race) Population | Percentage of Population with race not mentioned in any of the options above (in… |
| `FamSize` | `Household_Characteristics` | other | **PASS** | 3143 | 78 | 1.71 | 3.02 | 6.52 | — | — | Average family size |  |
| `TwoRaceP` | `Race_Ethnicity` | percent | **PASS** | 3221 | 0 | 0 | 0.2 | 6.1 | 0 | — | % Population identifying as two or more races |  |
| `HHSize` | `Household_Characteristics` | other | **PASS** | 3143 | 78 | 1.39 | 2.46 | 4.97 | — | — | Average household size |  |
| `PacIsP` | `Race_Ethnicity` | percent | **PASS** | 3141 | 80 | 0 | 0 | 3.7 | 0 | — | % Native Hawaiian & Other PI Population | Percentage of population with race identified as Native Hawaiian and Other Pacif… |
| `BupTmBkP` | `Access_MOUDs` | percent | **WARN** | 2971 | 250 | 0 | 0.38 | 1 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | % Tracts With Buprenorphine Provider (30-min bike) | Percent of tracts with buprenorphine provider within a 30-min biking range |
| `BupTmDrP` | `Access_MOUDs` | percent | **WARN** | 3102 | 119 | 0 | 0.88 | 1 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | % Tracts With Buprenorphine Provider (30-min drive | Percent of tracts with buprenorphine provider within a 30-min driving range |
| `BupTmWkP` | `Access_MOUDs` | percent | **WARN** | 1865 | 1356 | 0 | 0.33 | 1 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | % Tracts With Buprenorphine Provider (30-min walk) | Percent of tracts with buprenorphine provider within a 30-min walking range |
| `FqhcTmDrP` | `Access_FQHCs` | percent | **WARN** | 3115 | 106 | 0 | 0.86 | 1 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | % Tracts within 30-min drive of Federally Qualifie | Percent of tracts with Federally Qualified Health Center within a 30-min driving… |
| `HospTmDrP` | `Access_Hospitals` | percent | **WARN** | 3127 | 94 | 0 | 0.92 | 1 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | % Tracts within 30-min Drive of Hospital | Percent of tracts with hospital within a 30-mini driving range |
| `MetTmBkP` | `Access_MOUDs` | percent | **WARN** | 1356 | 1865 | 0 | 0 | 1 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | % Tracts With Methadone Provider (30-min bike) | Percent of tracts with methadone provider within a 30-min biking range |
| `MetTmDrP` | `Access_MOUDs` | percent | **WARN** | 2564 | 657 | 0 | 0 | 1 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | % Tracts With Methadone Provider (30-min drive) | Percent of tracts with methadone provider within a 30-min driving range |
| `MetTmWkP` | `Access_MOUDs` | percent | **WARN** | 109 | 3112 | 0 | 0.12 | 1 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | % Tracts With Methadone Provider (30-min walk) | Percent of tracts with methadone provider within a 30-min walking range |
| `MhTmDrP` | `Access_Mental_Health` | percent | **WARN** | 3126 | 95 | 0 | 0.88 | 1 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | % Tracts with Mental Health Provider (30-min drive | Percent of tracts with a mental health provider within a 30-min driving range. |
| `NaltTmBkP` | `Access_MOUDs` | percent | **WARN** | 2426 | 795 | 0 | 0.22 | 1 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | % Tracts With Naltrexone Provider (30-min bike) | Percent of tracts with naltrexone provider within a 30-min biking range |
| `NaltTmDrP` | `Access_MOUDs` | percent | **WARN** | 3033 | 188 | 0 | 0.54 | 1 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | % Tracts With Naltrexone Provider (30-min drive) | Percent of tracts with naltrexone provider within a 30-min driving range |
| `NaltTmWkP` | `Access_MOUDs` | percent | **WARN** | 835 | 2386 | 0 | 0.25 | 1 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | % Tracts With Naltrexone Provider (30-min walk) | Percent of tracts with naltrexone provider within a 30-min walking range |
| `SutpTmDrP` | `Access_SubstanceUseTreatment` | percent | **WARN** | 3124 | 97 | 0 | 0.86 | 1 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | % tracts with Substance Use Treatment program (30- | Percent of tracts with Substance Use Treatment program within a 30-minute drivin… |
| `SviSmryRnk` | `Social_Vulnerability_Indices` | other | **PASS** | 3143 | 78 | 0 | 0.4997 | 1 | — | — | Social Vulnerability Index (SVI) Summary Ranking | Overall summary ranking |
| `SviTh1` | `Social_Vulnerability_Indices` | other | **PASS** | 3143 | 78 | 0 | 0.5 | 1 | — | — | Social Vulnerability Index (SVI) 1 | SVI Ranking, Theme 1: Socioeconomic |
| `SviTh2` | `Social_Vulnerability_Indices` | other | **PASS** | 3143 | 78 | 0 | 0.4997 | 1 | — | — | Social Vulnerability Index (SVI) 2 | SVI Ranking, Theme 2: Household Composition & Disability |
| `SviTh3` | `Social_Vulnerability_Indices` | other | **PASS** | 3143 | 78 | 0 | 0.4981 | 1 | — | — | Social Vulnerability Index (SVI) 3 | SVI Ranking, Theme 3: Minority Status & Language |
| `SviTh4` | `Social_Vulnerability_Indices` | other | **PASS** | 3143 | 78 | 0 | 0.5 | 1 | — | — | Social Vulnerability Index (SVI) 4 | SVI Ranking, Theme 4: Housing Type & Transportation |
| `EngProf` | `Educational_Characteristics` | other | **PASS** | 3221 | 0 | 0 | 0.007 | 0.861 | — | — | Proportion of the population aged 5+ who speak a l |  |
| `GiniCoeff` | `Foreclosure_Rate` | other | **PASS** | 3141 | 80 | 0.0824 | 0.4424 | 0.6962 | — | — | Income Inequality (Gini Coefficient) | Income Inequality (Gini Coefficient) |
| `CrowdHsng` | `Household_Characteristics` | other | **PASS** | 3221 | 0 | 0 | 0.02 | 0.42 | — | — | Proportion of occupied housing units that are cons |  |
| `HhldFC` | `Household_Characteristics` | percent | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | % Female householder with no spouse/partner living |  |
| `HhldMC` | `Household_Characteristics` | percent | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | % Male householder with no spouse/partner living w |  |
| `HsdTypMC` | `Household_Characteristics` | percent | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | % Married-couple household With children under 18  |  |

---

### `county-2021`

Audited columns: **4** | FAIL: **0**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `OtpCtTmDr` | `Access_MOUDs` | tract_count | **PASS** | 2601 | 621 | 0 | 0 | 1319 | — | — | Tracts with Opioid Treatment Program (OTP) (30-min | Number of tracts within 30-min of opioid treatment program driving range |
| `OtpAvTmDr` | `Access_MOUDs` | time_minutes | **PASS** | 2601 | 621 | 0 | 44.7 | 241.4 | — | — | Driving Time (min) to nearest Opioid Treatment Pro | Average driving time (minutes) across tracts to nearest opioid treatment program… |
| `OdMortRt` | `Opioid_Outcomes` | other | **PASS** | 3132 | 90 | 5 | 24.9 | 164.6 | — | — | Overdose Mortality Rate | Overdose mortality rate |
| `OtpTmDrP` | `Access_MOUDs` | percent | **WARN** | 2601 | 621 | 0 | 0 | 1 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | % Tracts with Opioid Treatment Program (OTP) (30-m | Percent of tracts within a 30-minute drive time of an opioid treatment program. |

---

### `county-2022`

Audited columns: **6** | FAIL: **0**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `OpRxRt` | `Opioid_Outcomes` | other | **PASS** | 3141 | 102 | 0 | 28.7 | 379.3 | — | — | Opioid Prescription Rate | Opioid prescription rate |
| `SviSmryRnk` | `Social_Vulnerability_Indices` | other | **PASS** | 3083 | 160 | 0 | 0.5033 | 1 | — | — | Social Vulnerability Index (SVI) Summary Ranking | Overall summary ranking |
| `SviTh1` | `Social_Vulnerability_Indices` | other | **PASS** | 3144 | 99 | 0.0003 | 0.5012 | 1 | — | — | Social Vulnerability Index (SVI) 1 | SVI Ranking, Theme 1: Socioeconomic |
| `SviTh2` | `Social_Vulnerability_Indices` | other | **PASS** | 3144 | 99 | 0 | 0.5015 | 1 | — | — | Social Vulnerability Index (SVI) 2 | SVI Ranking, Theme 2: Household Composition & Disability |
| `SviTh4` | `Social_Vulnerability_Indices` | other | **PASS** | 3144 | 99 | 0 | 0.502 | 1 | — | — | Social Vulnerability Index (SVI) 4 | SVI Ranking, Theme 4: Housing Type & Transportation |
| `SviTh3` | `Social_Vulnerability_Indices` | other | **PASS** | 3144 | 99 | 0.0003 | 0.4932 | 0.9997 | — | — | Social Vulnerability Index (SVI) 3 | SVI Ranking, Theme 3: Minority Status & Language |

---

### `county-2023`

Audited columns: **113** | FAIL: **2**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `Ovr65` | `Demographic_Characteristics` | percent | **FAIL** | 3144 | 0 | 11 | 5037 | 1.449e+06 | 3138 | max 1.449e+06 > 100; rows > 100: 3138 | % Population: Age 65+ | Percentage of population between ages of 15 & 24 |
| `RentalP` | `Housing_Variables` | percent | **FAIL** | 3144 | 0 | 6.2 | 58.5 | 243.5 | 188 | max 243.5 > 100; rows > 100: 188 | Rentals % | Percentage of occupied housing units that are rented |
| `TotPop` | `Demographic_Characteristics` | integer | **WARN** | 3144 | 0 | 43 | 2.581e+04 | 9.848e+06 | — | very large max: 9.848e+06 | Total Population | Total population |
| `TotPopHh` | `Household_Characteristics` | integer | **WARN** | 3144 | 0 | 27 | 2.501e+04 | 9.648e+06 | — | very large max: 9.648e+06 | Total Population in Households | Total number of people in households |
| `Ovr16` | `Demographic_Characteristics` | other | **PASS** | 3144 | 0 | 43 | 2.115e+04 | 8.034e+06 | — | — | Count persons over 16 years |  |
| `Ovr18` | `Demographic_Characteristics` | other | **PASS** | 3144 | 0 | 43 | 2.042e+04 | 7.791e+06 | — | — | Count persons over 18 years |  |
| `TotVetPop` | `Veteran_Population` | integer | **WARN** | 3144 | 0 | 43 | 2.03e+04 | 7.785e+06 | — | very large max: 7.785e+06 | Total Veteran Population | Total Veteran population |
| `Ovr21` | `Demographic_Characteristics` | other | **PASS** | 3144 | 0 | 43 | 1.788e+04 | 6.77e+06 | — | — | Count persons over 21 years |  |
| `TotWrkE` | `Employment_Trends` | count | **WARN** | 3144 | 0 | 25 | 1.105e+04 | 4.838e+06 | — | very large max: 4.838e+06 | Count of Working Population | Estimated count of working population |
| `HisE` | `Race_Ethnicity` | other | **PASS** | 3144 | 0 | 0 | 1268 | 4.753e+06 | — | — | Count Hispanic/Latinx Population | Count persons with ethnicity identified as of Hispanic or Latinx origin. Estimat… |
| `TotUnits` | `Housing_Variables` | count | **WARN** | 3144 | 0 | 47 | 1.237e+04 | 3.624e+06 | — | very large max: 3.624e+06 | Total Occupied Housing Units | Count of total occupied housing units |
| `WhiteE` | `Race_Ethnicity` | other | **PASS** | 3144 | 0 | 10 | 2.05e+04 | 3.489e+06 | — | — | Count White Population | Count persons with race identified as white alone. Estimated count in non-decenn… |
| `HsdTot` | `Household_Characteristics` | other | **PASS** | 3144 | 0 | 17 | 1.013e+04 | 3.39e+06 | — | — | Total households |  |
| `OtherE` | `Race_Ethnicity` | count | **WARN** | 3144 | 0 | 0 | 395 | 2.32e+06 | — | very large max: 2.32e+06 | Count Other (race) Population | Count of Population with race not mentioned in any of the options above (include… |
| `TwoRaceE` | `Race_Ethnicity` | other | **PASS** | 3144 | 0 | 0 | 1339 | 1.643e+06 | — | — | Count Population identifying as two or more races | Count persons identifying as two or more races. Estimated count in non-decennial… |
| `AsianE` | `Race_Ethnicity` | other | **PASS** | 3144 | 0 | 0 | 145 | 1.48e+06 | — | — | Count Asian Population | Count population with race identified as Asian alone. Estimated count in non-dec… |
| `BlackE` | `Race_Ethnicity` | other | **PASS** | 3144 | 0 | 0 | 787 | 1.166e+06 | — | — | Count Black/African American Populationw | Count population with race identified as Black or African American alone. Estima… |
| `TtlJlAdmrQ1` | `Jail_Incarceration_Rates` | other | **PASS** | 1466 | 1678 | 203.4 | 6850 | 3.642e+05 | — | — | Total jail admission rate (Q1) | Total Jail Admissions Rate (Q1), ASJ/COJ Data |
| `TtlJlAdmrQ2` | `Jail_Incarceration_Rates` | other | **PASS** | 1923 | 1221 | 50.76 | 6261 | 3.642e+05 | — | — | Total jail admission rate (Q2) | Total Jail Admissions Rate (Q2), ASJ/COJ Data |
| `TtlJlAdmrQ3` | `Jail_Incarceration_Rates` | other | **PASS** | 1447 | 1697 | 203.4 | 6754 | 3.642e+05 | — | — | Total jail admission rate (Q3) | Total Jail Admissions Rate (Q3), ASJ/COJ Data |
| `TtlJlAdmrQ4` | `Jail_Incarceration_Rates` | other | **PASS** | 1472 | 1672 | 203.4 | 6590 | 3.642e+05 | — | — | Total jail admission rate (Q4) | Total Jail Admissions Rate (Q4), ASJ/COJ Data |
| `AmIndE` | `Race_Ethnicity` | other | **PASS** | 3144 | 0 | 0 | 99 | 1.253e+05 | — | — | Count Native American/Alaska Native Population | Count population with race identified as Native American or Alaska Native alone.… |
| `PciE` | `Economic_Characteristics` | integer | **PASS** | 3144 | 0 | 1.165e+04 | 3.395e+04 | 1.051e+05 | — | — | Per Capita Income | Per capita income for individuals in the past 12 months (in 2018 inflation-adjus… |
| `MedInc` | `Economic_Characteristics` | integer | **PASS** | 3144 | 0 | 1.566e+04 | 4.151e+04 | 9.975e+04 | — | — | Median Income | Median income for individuals in the past 12 months (in 2018 inflation-adjusted … |
| `PacIsE` | `Race_Ethnicity` | other | **PASS** | 3144 | 0 | 0 | 4 | 9.968e+04 | — | — | Count Native Hawaiian & Other PI Population | Count population with race identified as Native Hawaiian and Other Pacific Islan… |
| `TtlJlAdmQ2` | `Jail_Incarceration_Rates` | other | **PASS** | 1923 | 1221 | 2 | 2081 | 8.431e+04 | — | — | Total Jail Admissions Count (Q2), ASJ/COJ Data | Total Jail Admissions Count (Q2), ASJ/COJ Data |
| `TtlJlAdmQ3` | `Jail_Incarceration_Rates` | other | **PASS** | 1447 | 1697 | 2 | 2290 | 8.431e+04 | — | — | Total Jail Admissions Count (Q3), ASJ/COJ Data | Total Jail Admissions Count (Q3), ASJ/COJ Data |
| `TtlJlAdmQ4` | `Jail_Incarceration_Rates` | other | **PASS** | 1472 | 1672 | 2 | 2256 | 8.431e+04 | — | — | Total Jail Admissions Count (Q4), ASJ/COJ Data | Total Jail Admissions Count (Q4), ASJ/COJ Data |
| `TtlJlAdmQ1` | `Jail_Incarceration_Rates` | other | **PASS** | 1466 | 1678 | 2 | 2310 | 8.366e+04 | — | — | Total Jail Admissions Count (Q1), ASJ/COJ Data | Total Jail Admissions Count (Q1), ASJ/COJ Data |
| `UnitDens` | `Housing_Variables` | other | **PASS** | 3135 | 9 | 0 | 21 | 4.048e+04 | — | — | Housing Unit Density | Number of housing units per square mile of land area |
| `TtlJlPprQ2` | `Jail_Incarceration_Rates` | other | **PASS** | 1916 | 1228 | 11.35 | 428.4 | 3.33e+04 | — | — | Total Jail Population Rate (Q2) | Total Jail Population Rate (Q2), ASJ/COJ Data |
| `TtlJlPprQ4` | `Jail_Incarceration_Rates` | other | **PASS** | 1466 | 1678 | 0.58 | 464.5 | 2.172e+04 | — | — | Total Jail Population Rate (Q4) | Total Jail Population Rate (Q4), ASJ/COJ Data |
| `TtlJlPprQ3` | `Jail_Incarceration_Rates` | other | **PASS** | 1441 | 1703 | 11.35 | 474.8 | 2.044e+04 | — | — | Total Jail Population Rate (Q3) | Total Jail Population Rate (Q3), ASJ/COJ Data |
| `TtlJlPprQ1` | `Jail_Incarceration_Rates` | other | **PASS** | 1460 | 1684 | 27.32 | 476.8 | 2.032e+04 | — | — | Total Jail Population Rate (Q1) | Total Jail Population Rate (Q1), ASJ/COJ Data |
| `TtlJlPpQ1` | `Jail_Incarceration_Rates` | other | **PASS** | 1460 | 1684 | 1 | 166.5 | 1.387e+04 | — | — | Total Jail Population Count (Q1), ASJ/COJ Data | Total Jail Population Count (Q1), ASJ/COJ Data |
| `TtlJlPpQ2` | `Jail_Incarceration_Rates` | other | **PASS** | 1916 | 1228 | 1 | 157 | 1.308e+04 | — | — | Total Jail Population Count (Q2), ASJ/COJ Data | Total Jail Population Count (Q2), ASJ/COJ Data |
| `TtlJlPpQ3` | `Jail_Incarceration_Rates` | other | **PASS** | 1441 | 1703 | 1 | 174 | 1.283e+04 | — | — | Total Jail Population Count (Q3), ASJ/COJ Data | Total Jail Population Count (Q3), ASJ/COJ Data |
| `TtlJlPpQ4` | `Jail_Incarceration_Rates` | other | **PASS** | 1466 | 1678 | 0.06 | 165.5 | 1.226e+04 | — | — | Total Jail Population Count (Q4), ASJ/COJ Data | Total Jail Population Count (Q4), ASJ/COJ Data |
| `TtlJlPrtQ1` | `Jail_Incarceration_Rates` | other | **PASS** | 612 | 2532 | 1 | 314.1 | 7112 | — | — | Pretrial Jail Population Count (Q1) | Pretrial Jail Population Count (Q1) |
| `TtlJlPrtQ2` | `Jail_Incarceration_Rates` | other | **PASS** | 945 | 2199 | 1 | 193 | 6876 | — | — | Pretrial Jail Population Count (Q2) | Pretrial Jail Population Count (Q2) |
| `TtlJlPrtrQ2` | `Jail_Incarceration_Rates` | other | **PASS** | 945 | 2199 | 4.99 | 265.7 | 6437 | — | — | Pretrial Jail Population Rate (Q2) | Pretrial Jail Population Rate (Q2) |
| `TtlJlPrtrQ1` | `Jail_Incarceration_Rates` | other | **PASS** | 612 | 2532 | 5.21 | 324.2 | 6409 | — | — | Pretrial Jail Population Rate (Q1) | Pretrial Jail Population Rate (Q1) |
| `TtlJlPrtQ3` | `Jail_Incarceration_Rates` | other | **PASS** | 48 | 3096 | 40 | 278.5 | 825.2 | — | — | Pretrial Jail Population Count (Q3) | Pretrial Jail Population Count (Q3) |
| `TtlJlPrtQ4` | `Jail_Incarceration_Rates` | other | **PASS** | 48 | 3096 | 40 | 276 | 780.5 | — | — | Pretrial Jail Population Count (Q4) | Pretrial Jail Population Count (Q4) |
| `SRatio18` | `Demographic_Characteristics` | other | **PASS** | 3144 | 0 | 63.5 | 98.3 | 269 | — | — | Sex ratio among adults aged 18 and older (males pe |  |
| `TtlJlPrtrQ3` | `Jail_Incarceration_Rates` | other | **PASS** | 48 | 3096 | 71.63 | 213.5 | 262.7 | — | — | Pretrial Jail Population Rate (Q3) | Pretrial Jail Population Rate (Q3) |
| `TtlJlPrtrQ4` | `Jail_Incarceration_Rates` | other | **PASS** | 48 | 3096 | 71.63 | 213.5 | 260.4 | — | — | Pretrial Jail Population Rate (Q4) | Pretrial Jail Population Rate (Q4) |
| `SRatio65` | `Demographic_Characteristics` | other | **PASS** | 3139 | 5 | 37.5 | 85.8 | 258.3 | — | — | Sex ratio among seniors aged 65 and older (males p |  |
| `SRatio` | `Demographic_Characteristics` | other | **PASS** | 3144 | 0 | 68.6 | 99.9 | 244.4 | — | — | Sex ratio for the total population (males per 100  |  |
| `Ovr16P` | `Demographic_Characteristics` | percent | **PASS** | 3144 | 0 | 61.7 | 80.6 | 100 | 0 | — | % Population over 16 years |  |
| `Ovr18P` | `Demographic_Characteristics` | percent | **PASS** | 3144 | 0 | 58.2 | 78 | 100 | 0 | — | % Population over 18 years |  |
| `Ovr21P` | `Demographic_Characteristics` | percent | **PASS** | 3144 | 0 | 51.7 | 74.2 | 100 | 0 | — | % Population over 21 years |  |
| `WhiteP` | `Race_Ethnicity` | percent | **PASS** | 3144 | 0 | 3.2 | 83.9 | 100 | 0 | — | % White Population | Percentage of population with race identified as white alone |
| `RspRt` | `Social_Capital` | percent | **PASS** | 3144 | 0 | 35.4 | 86 | 98.8 | 0 | — | Response Rate | Percent of units interviewed from total units intended for interview |
| `OccupantP` | `Household_Characteristics` | percent | **PASS** | 3144 | 0 | 22.7 | 85.3 | 98.3 | 0 | — | % Occupied housing units |  |
| `HisP` | `Race_Ethnicity` | percent | **PASS** | 3144 | 0 | 0 | 4.9 | 97.3 | 0 | — | % Population with ethnicity identified as of Hispa |  |
| `AmIndP` | `Race_Ethnicity` | percent | **PASS** | 3144 | 0 | 0 | 0.3 | 92.1 | 0 | — | % Native American/Alaska Native Population | Percentage of population with race identified as Native American or Alaska Nativ… |
| `MrrdP` | `Marital_Status` | percent | **PASS** | 3144 | 0 | 6.9 | 51.8 | 91.5 | 0 | — | % Males aged 15 or older who are married and livin |  |
| `BlackP` | `Race_Ethnicity` | percent | **PASS** | 3144 | 0 | 0 | 2.2 | 86.2 | 0 | — | % Black/African American Populationw | Percentage of population with race identified as Black or African American alone |
| `EssnWrkP` | `Employment_Trends` | percent | **PASS** | 3144 | 0 | 6.7 | 52.2 | 83.3 | 0 | — | Essential Workers % | Percentage of population employed in essential occupations. |
| `HsdTypM` | `Household_Characteristics` | percent | **PASS** | 3144 | 0 | 9.1 | 49.7 | 82.4 | 0 | — | % Married-couple household  |  |
| `NvMrrdP` | `Marital_Status` | percent | **PASS** | 3144 | 0 | 5.9 | 31.6 | 79.3 | 0 | — | % Males aged 15 or older who never got married |  |
| `Ovr62P` | `Demographic_Characteristics` | percent | **PASS** | 3144 | 0 | 4.3 | 23.9 | 77.8 | 0 | — | % Population over 62 years |  |
| `VacantP` | `Housing_Variables` | percent | **PASS** | 3144 | 0 | 1.7 | 14.7 | 77.3 | 0 | — | Vacant Housing Units % | Percentage of vacant housing units |
| `TwoRaceP` | `Race_Ethnicity` | percent | **PASS** | 3144 | 0 | 0 | 5.4 | 76.9 | 0 | — | % Population identifying as two or more races |  |
| `HghRskP` | `Employment_Trends` | percent | **PASS** | 3144 | 0 | 4 | 27 | 76.7 | 0 | — | Employed % - High Risk of Injury | Percentage of population employed in following industries: agriculture, forestry… |
| `Ovr65P` | `Demographic_Characteristics` | percent | **PASS** | 3144 | 0 | 3.3 | 19.6 | 74.1 | 0 | — | % Population: Age 65+ | Percentage of population over 65 |
| `MaleP` | `Demographic_Characteristics` | percent | **PASS** | 3144 | 0 | 40.7 | 50 | 71 | 0 | — | % Population that is Male |  |
| `MedAge` | `Demographic_Characteristics` | other | **PASS** | 3144 | 0 | 21.4 | 41.4 | 68.9 | — | — | Median age |  |
| `FemP` | `Demographic_Characteristics` | percent | **PASS** | 3144 | 0 | 29 | 50 | 59.3 | 0 | — | % Population that is Female |  |
| `HhldMA` | `Household_Characteristics` | percent | **PASS** | 3144 | 0 | 0 | 13.8 | 59.1 | 0 | — | % Male householder with no spouse/partner living a |  |
| `HhldMS` | `Household_Characteristics` | percent | **PASS** | 3144 | 0 | 0 | 4.8 | 55.6 | 0 | — | % Male householder 65 years and over living alone |  |
| `EduHsP` | `Educational_Characteristics` | percent | **PASS** | 3144 | 0 | 6.1 | 33.9 | 55.2 | 0 | — | % Population aged 25 years and over whose highest  |  |
| `MobileP` | `Housing_Variables` | percent | **PASS** | 3144 | 0 | 0 | 9.8 | 54.7 | 0 | — | Mobile Homes % | Percentage of total housing units categorized as mobile housing structures |
| `LngTermP` | `Housing_Variables` | percent | **PASS** | 3144 | 0 | 6.3 | 21.4 | 53.7 | 0 | — | Long-Term Occupancy % | Percentage of population who moved into their current housing more than 20 years… |
| `EduNoHsP` | `Educational_Characteristics` | percent | **PASS** | 3144 | 0 | 0 | 10.1 | 53.2 | 0 | — | % Population aged 25 years and over with less than |  |
| `SepartedP` | `Marital_Status` | percent | **PASS** | 3144 | 0 | 0 | 1.3 | 52.9 | 0 | — | % Males aged 15 years and over who are separated f |  |
| `PovP` | `Economic_Characteristics` | percent | **PASS** | 3144 | 0 | 1.7 | 13.2 | 52.8 | 0 | — | Poverty % | Number of individuals earning below the poverty income threshold as a percentage… |
| `DisbP` | `Population_withDisability` | percent | **PASS** | 3144 | 0 | 2.9 | 15.9 | 51.9 | 0 | — | % Population with Disability | Percentage of civilian non institutionalized population with a disability |
| `GradSclP` | `Educational_Characteristics` | percent | **PASS** | 3144 | 0 | 0 | 7.1 | 49.8 | 0 | — | % Population aged 25 years and over with a graduat |  |
| `OtherP` | `Race_Ethnicity` | percent | **PASS** | 3144 | 0 | 0 | 1.6 | 47.4 | 0 | — | % Other (race) Population | Percentage of Population with race not mentioned in any of the options above (in… |
| `BachelorsP` | `Educational_Characteristics` | percent | **PASS** | 3144 | 0 | 0 | 14.45 | 47.2 | 0 | — | % Persons aged 25 years and over with a bachelor’s |  |
| `SomeCollegeP` | `Educational_Characteristics` | percent | **PASS** | 3144 | 0 | 8 | 21 | 46.4 | 0 | — | % Population 25 years and over with some college,  |  |
| `HsdTypMC` | `Household_Characteristics` | percent | **PASS** | 3144 | 0 | 0 | 16.7 | 43.5 | 0 | — | % Married-couple household With children under 18  |  |
| `Und18P` | `Demographic_Characteristics` | percent | **PASS** | 3144 | 0 | 0 | 22 | 41.8 | 0 | — | % Population under 18 years old |  |
| `HltCrP` | `Employment_Trends` | percent | **PASS** | 3144 | 0 | 0 | 13.8 | 40.3 | 0 | — | Employed % - Health Care | Percentage of population employed in health care and social assistance industrie… |
| `NonRelFhhP` | `Household_Characteristics` | percent | **PASS** | 3144 | 0 | 0 | 5.8 | 32.2 | 0 | — | % Nonrelatives in Family Households | Percent of people living in family households that are not related to family |
| `UnempP` | `Economic_Characteristics` | percent | **PASS** | 3144 | 0 | 0 | 4.5 | 31.1 | 0 | — | Unemployment % | The number of unemployed individuals as a percentage of the civilian labor force |
| `HhldFA` | `Household_Characteristics` | percent | **PASS** | 3144 | 0 | 0 | 15.3 | 29.5 | 0 | — | % Female householder with no spouse/partner living |  |
| `RetailP` | `Employment_Trends` | percent | **PASS** | 3144 | 0 | 0 | 11.2 | 26.5 | 0 | — | Employed % - Retail | Percentage of population employed in retail trade industry |
| `DivrcdP` | `Marital_Status` | percent | **PASS** | 3144 | 0 | 0 | 11 | 25.9 | 0 | — | % Males 15 years and over who are divorced |  |
| `HhldFS` | `Household_Characteristics` | percent | **PASS** | 3144 | 0 | 0 | 8.7 | 25.8 | 0 | — | % Female householder 65 years and over living alon |  |
| `VetP` | `Veteran_Population` | percent | **PASS** | 3144 | 0 | 1.2 | 7.5 | 21.8 | 0 | — | % Veteran Population | Percent of population that are veterans |
| `WidwdP` | `Marital_Status` | percent | **PASS** | 3144 | 0 | 0 | 3.3 | 20.2 | 0 | — | % Population aged 15 and over who are widowed |  |
| `PacIsP` | `Race_Ethnicity` | percent | **PASS** | 3144 | 0 | 0 | 0 | 18.6 | 0 | — | % Native Hawaiian & Other PI Population | Percentage of population with race identified as Native Hawaiian and Other Pacif… |
| `HsdTypCo` | `Household_Characteristics` | percent | **PASS** | 3144 | 0 | 0 | 6.4 | 17.7 | 0 | — | % Cohabiting couple household |  |
| `HhldMC` | `Household_Characteristics` | percent | **PASS** | 3144 | 0 | 0 | 1.2 | 17.3 | 0 | — | % Male householder with no spouse/partner living w |  |
| `HhldFC` | `Household_Characteristics` | percent | **PASS** | 3144 | 0 | 0 | 4.1 | 17.1 | 0 | — | % Female householder with no spouse/partner living |  |
| `NonRelNfhhP` | `Household_Characteristics` | percent | **PASS** | 3144 | 0 | 0 | 2.4 | 16.5 | 0 | — | % Nonrelatives in Non-family Households | Percent of people living in non-family households that are not related |
| `FamSize` | `Household_Characteristics` | other | **PASS** | 3144 | 0 | 2 | 3.03 | 5.8 | — | — | Average family size |  |
| `HHSize` | `Household_Characteristics` | other | **PASS** | 3144 | 0 | 1.23 | 2.45 | 4.84 | — | — | Average household size |  |
| `DsmBlk` | `Residential_Segregation` | other | **PASS** | 3144 | 0 | 0 | 0.44 | 0.99 | — | — | Segregation: Dissimilarity (Black) | Dissimilarity index for Black and non-Hispanic White residents |
| `IntrAsWht` | `Residential_Segregation` | other | **PASS** | 3144 | 0 | 0 | 0.76 | 0.99 | — | — | Segregation: Interaction (Asian) | Area (in square meters) of park or green space in a state). |
| `IntrBlkWht` | `Residential_Segregation` | other | **PASS** | 3144 | 0 | 0 | 0.72 | 0.99 | — | — | Segregation: Interaction (Black) | Interaction index for Black and non-Hispanic White residents |
| `IntrHspWht` | `Residential_Segregation` | other | **PASS** | 3144 | 0 | 0 | 0.76 | 0.98 | — | — | Segregation: Interaction (Hispanic) | Interaction index for Hispanic and non-Hispanic White residents |
| `DsmAs` | `Residential_Segregation` | other | **PASS** | 3144 | 0 | 0 | 0.47 | 0.97 | — | — | Segregation: Dissimilarity (Asian) | Dissimilarity index for Asian and non-Hispanic White residents |
| `IsoHsp` | `Residential_Segregation` | other | **PASS** | 3144 | 0 | 0 | 0.07 | 0.97 | — | — | Segregation: Isolation (Hispanic) | Isolation index for Hispanic and non-Hispanic White residents |
| `DsmHsp` | `Residential_Segregation` | other | **PASS** | 3144 | 0 | 0 | 0.32 | 0.89 | — | — | Segregation: Dissimilarity (Hispanic) | Dissimilarity index for Hispanic and non-Hispanic White residents |
| `IsoBlk` | `Residential_Segregation` | other | **PASS** | 3144 | 0 | 0 | 0.05 | 0.87 | — | — | Segregation: Isolation (Black) | Isolation index for Black and non-Hispanic White residents |
| `GiniCoeff` | `Foreclosure_Rate` | other | **PASS** | 3144 | 0 | 0.2888 | 0.4447 | 0.7095 | — | — | Income Inequality (Gini Coefficient) | Income Inequality (Gini Coefficient) |
| `IsoAs` | `Residential_Segregation` | other | **PASS** | 3144 | 0 | 0 | 0.02 | 0.52 | — | — | Segregation: Isolation (Asian) | Isolation index for Asian and non-Hispanic White residents |
| `EngProf` | `Educational_Characteristics` | other | **PASS** | 3144 | 0 | 0 | 0.007 | 0.423 | — | — | Proportion of the population aged 5+ who speak a l |  |
| `CrowdHsng` | `Household_Characteristics` | other | **PASS** | 3144 | 0 | 0 | 0.02 | 0.39 | — | — | Proportion of occupied housing units that are cons |  |

---

### `county-2024`

Audited columns: **6** | FAIL: **0**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `TtlJlAdmr` | `Jail_Incarceration_Rates` | other | **PASS** | 1480 | 1754 | 203.4 | 6653 | 3.642e+05 | — | — | Total jail admission rate | Total Jail Admissions Rate, ASJ/COJ Data |
| `TtlJlAdm` | `Jail_Incarceration_Rates` | other | **PASS** | 1480 | 1754 | 2 | 2290 | 8.431e+04 | — | — | Total Jail Admissions Count, ASJ/COJ Data | Total Jail Admissions Count, ASJ/COJ Data |
| `TtlJlPpr` | `Jail_Incarceration_Rates` | other | **PASS** | 1472 | 1762 | 11.35 | 464.1 | 2.036e+04 | — | — | Total Jail Population Rate | Total Jail Population Rate, ASJ/COJ Data |
| `TtlJlPp` | `Jail_Incarceration_Rates` | other | **PASS** | 1472 | 1762 | 1 | 170 | 1.247e+04 | — | — | Total Jail Population Count, ASJ/COJ Data | Total Jail Population Count, ASJ/COJ Data |
| `TtlJlPrt` | `Jail_Incarceration_Rates` | other | **PASS** | 48 | 3186 | 40 | 273.5 | 735.8 | — | — | Pretrial Jail Population Count | Pretrial Jail Population Count |
| `TtlJlPrtr` | `Jail_Incarceration_Rates` | other | **PASS** | 48 | 3186 | 56.71 | 213.5 | 258 | — | — | Pretrial Jail Population Rate | Pretrial Jail Population Rate |

---

### `county-2025`

Audited columns: **80** | FAIL: **27**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `TlBupCtTmDr60` | `Access_MOUDs` | tract_count | **FAIL** | 3226 | 371 | 0 | 37 | 2.645e+05 | — | value > TotTracts on same row: 2316 rows | Count of tracts within 60-min telehealth buprenorp | Number of tracts with telehealth buprenorphine provider within a 60-min driving … |
| `BupCtTmDr` | `Access_MOUDs` | tract_count | **FAIL** | 3257 | 340 | 0 | 6 | 1.818e+05 | — | value > TotTracts on same row: 1553 rows | Tracts with Buprenorphine Provider within 30-min ( | Number of tracts with buprenorphine provider within a 30-min driving range |
| `NaltCtTmDr` | `Access_MOUDs` | tract_count | **FAIL** | 3257 | 340 | 0 | 6 | 1.698e+05 | — | value > TotTracts on same row: 1541 rows | Tracts with Naltrexone Provider within 30-min (dri | Number of tracts with naltrexone provider within a 30-min driving range |
| `TlBupCtTmDr30` | `Access_MOUDs` | tract_count | **FAIL** | 3226 | 371 | 0 | 5 | 1.533e+05 | — | value > TotTracts on same row: 1483 rows | Count of tracts within 30-min telehealth buprenorp | Number of tracts with telehealth buprenorphine provider within a 30-min driving … |
| `MetCtTmDr` | `Access_MOUDs` | tract_count | **FAIL** | 3257 | 340 | 0 | 0 | 4.669e+04 | — | value > TotTracts on same row: 571 rows | Tracts with Methadone Provider within 30-min (driv | Number of tracts with methadone provider within a 30-min driving range |
| `TlBupTmDr60P` | `Access_MOUDs` | percent | **FAIL** | 3226 | 371 | 0 | 525 | 3.436e+04 | 2316 | max 3.436e+04 > 100; rows > 100: 2316 | Percent of tracts within 60-min telehealth bupreno | Percent of tracts with telehealth buprenorphine provider within a 60-min driving… |
| `BupTmDrP` | `Access_MOUDs` | percent | **FAIL** | 3257 | 340 | 0 | 100 | 2.593e+04 | 1553 | max 2.593e+04 > 100; rows > 100: 1553; rollup_mismatch: 9 rows where BupTmDrP differs from 100*BupCtTmDr/TotTracts by >25% rel and >5 pts | % Tracts With Buprenorphine Provider (30-min drive | Percent of tracts with buprenorphine provider within a 30-min driving range |
| `NaltTmDrP` | `Access_MOUDs` | percent | **FAIL** | 3257 | 340 | 0 | 100 | 2.422e+04 | 1541 | max 2.422e+04 > 100; rows > 100: 1541; rollup_mismatch: 9 rows where NaltTmDrP differs from 100*NaltCtTmDr/TotTracts by >25% rel and >5 pts | % Tracts With Naltrexone Provider (30-min drive) | Percent of tracts with naltrexone provider within a 30-min driving range |
| `TlBupTmDr30P` | `Access_MOUDs` | percent | **FAIL** | 3226 | 371 | 0 | 100 | 2.198e+04 | 1483 | max 2.198e+04 > 100; rows > 100: 1483 | Percent of tracts within 30-min telehealth bupreno | Percent of tracts with telehealth buprenorphine provider within a 30-min driving… |
| `BupCtTmBk` | `Access_MOUDs` | tract_count | **FAIL** | 3257 | 340 | 0 | 0 | 1.4e+04 | — | value > TotTracts on same row: 306 rows | Tracts with Buprenorphine Provider within 30-min ( | Number of tracts with buprenorphine provider within a 30-min biking range |
| `NaltCtTmBk` | `Access_MOUDs` | tract_count | **FAIL** | 3257 | 340 | 0 | 0 | 1.341e+04 | — | value > TotTracts on same row: 285 rows | Tracts with Naltrexone Provider within 30-min (bik | Number of tracts with naltrexone provider within a 30-min biking range |
| `TlBupCtTmBk30` | `Access_MOUDs` | tract_count | **FAIL** | 3226 | 371 | 0 | 0 | 1.181e+04 | — | value > TotTracts on same row: 262 rows | Count of tracts within 30-min telehealth buprenorp | Number of tracts with telehealth buprenorphine provider within a 30-min biking r… |
| `MetTmDrP` | `Access_MOUDs` | percent | **FAIL** | 3257 | 340 | 0 | 0 | 6389 | 571 | max 6389 > 100; rows > 100: 571; rollup_mismatch: 4 rows where MetTmDrP differs from 100*MetCtTmDr/TotTracts by >25% rel and >5 pts | % Tracts With Methadone Provider (30-min drive) | Percent of tracts with methadone provider within a 30-min driving range |
| `MetCtTmBk` | `Access_MOUDs` | tract_count | **FAIL** | 3257 | 340 | 0 | 0 | 4163 | — | value > TotTracts on same row: 20 rows | Tracts with Methadone Provider within 30-min (biki | Number of tracts with methadone provider within a 30-min biking range |
| `BupTmBkP` | `Access_MOUDs` | percent | **FAIL** | 3257 | 340 | 0 | 0 | 4032 | 306 | max 4032 > 100; rows > 100: 306; rollup_mismatch: 5 rows where BupTmBkP differs from 100*BupCtTmBk/TotTracts by >25% rel and >5 pts | % Tracts With Buprenorphine Provider (30-min bike) | Percent of tracts with buprenorphine provider within a 30-min biking range |
| `TlBupTmBk30P` | `Access_MOUDs` | percent | **FAIL** | 3226 | 371 | 0 | 0 | 3494 | 262 | max 3494 > 100; rows > 100: 262 | Percent of tracts within 30-min telehealth bupreno | Percent of tracts with telehealth buprenorphine provider within a 30-min biking … |
| `NaltTmBkP` | `Access_MOUDs` | percent | **FAIL** | 3257 | 340 | 0 | 0 | 3275 | 285 | max 3275 > 100; rows > 100: 285; rollup_mismatch: 4 rows where NaltTmBkP differs from 100*NaltCtTmBk/TotTracts by >25% rel and >5 pts | % Tracts With Naltrexone Provider (30-min bike) | Percent of tracts with naltrexone provider within a 30-min biking range |
| `BupCtTmWk` | `Access_MOUDs` | tract_count | **FAIL** | 3257 | 340 | 0 | 0 | 1983 | — | value > TotTracts on same row: 22 rows | Tracts with Buprenorphine Provider within 30-min ( | Number of tracts with buprenorphine provider within a 30-min walking range |
| `NaltCtTmWk` | `Access_MOUDs` | tract_count | **FAIL** | 3257 | 340 | 0 | 0 | 1753 | — | value > TotTracts on same row: 21 rows | Tracts with Naltrexone Provider within 30-min (wal | Number of tracts with naltrexone provider within a 30-min walking range |
| `TlBupCtTmWk30` | `Access_MOUDs` | tract_count | **FAIL** | 3226 | 371 | 0 | 0 | 1734 | — | value > TotTracts on same row: 17 rows | Count of tracts within 30-min telehealth buprenorp | Number of tracts with telehealth buprenorphine provider within a 30-min walking … |
| `MetTmBkP` | `Access_MOUDs` | percent | **FAIL** | 3257 | 340 | 0 | 0 | 1175 | 20 | max 1175 > 100; rows > 100: 20 | % Tracts With Methadone Provider (30-min bike) | Percent of tracts with methadone provider within a 30-min biking range |
| `MetCtTmWk` | `Access_MOUDs` | tract_count | **FAIL** | 3257 | 340 | 0 | 0 | 649 | — | value > TotTracts on same row: 2 rows | Tracts with Methadone Provider within 30-min (walk | Number of tracts with methadone provider within a 30-min walking range |
| `BupTmWkP` | `Access_MOUDs` | percent | **FAIL** | 3257 | 340 | 0 | 0 | 639.7 | 22 | max 639.7 > 100; rows > 100: 22; rollup_mismatch: 4 rows where BupTmWkP differs from 100*BupCtTmWk/TotTracts by >25% rel and >5 pts | % Tracts With Buprenorphine Provider (30-min walk) | Percent of tracts with buprenorphine provider within a 30-min walking range |
| `NaltTmWkP` | `Access_MOUDs` | percent | **FAIL** | 3257 | 340 | 0 | 0 | 565.5 | 21 | max 565.5 > 100; rows > 100: 21; rollup_mismatch: 3 rows where NaltTmWkP differs from 100*NaltCtTmWk/TotTracts by >25% rel and >5 pts | % Tracts With Naltrexone Provider (30-min walk) | Percent of tracts with naltrexone provider within a 30-min walking range |
| `TlBupTmWk30P` | `Access_MOUDs` | percent | **FAIL** | 3226 | 371 | 0 | 0 | 559.4 | 17 | max 559.4 > 100; rows > 100: 17 | Percent of tracts within 30-min telehealth bupreno | Percent of tracts with telehealth buprenorphine provider within a 30-min walking… |
| `MetTmWkP` | `Access_MOUDs` | percent | **FAIL** | 3257 | 340 | 0 | 0 | 209.3 | 2 | max 209.3 > 100; rows > 100: 2 | % Tracts With Methadone Provider (30-min walk) | Percent of tracts with methadone provider within a 30-min walking range |
| `OtpTmDrP` | `Access_MOUDs` | percent | **FAIL** | 3257 | 340 | 0 | 0 | 100 | 0 | rollup_mismatch: 5 rows where OtpTmDrP differs from 100*OtpCtTmDr/TotTracts by >25% rel and >5 pts | % Tracts with Opioid Treatment Program (OTP) (30-m | Percent of tracts within a 30-minute drive time of an opioid treatment program. |
| `TlBupMinDis` | `Access_MOUDs` | distance_miles | **WARN** | 3226 | 371 | 0.36 | 11.8 | 7718 | — | max miles 7718 > 500 | Minimum distance to telehealth buprenorphine provi | Euclidean distance (in miles) to the nearest provider offering buprenorphine tre… |
| `TotTracts` | `Access_FQHCs` | tract_total | **PASS** | 3234 | 363 | 1 | 8 | 2495 | — | — | Total Census Tract Count | Total number of census tracts within the state. |
| `RxCtTmDr` | `Access_Pharmacies` | tract_count | **PASS** | 3234 | 363 | 0 | 7 | 2493 | — | — | Tracts with Pharmacy (30-min drive) | Number of tracts with pharmacy within a 30-min driving range |
| `HospCtTmDr` | `Access_Hospitals` | tract_count | **PASS** | 3234 | 363 | 0 | 6 | 2491 | — | — | Tracts with Hospital (30-min drive) | Number of tracts with hospital within a 30-min driving range |
| `MhCtTmDr` | `Access_Mental_Health` | tract_count | **PASS** | 3234 | 363 | 0 | 6 | 2491 | — | — | Tracts with Mental Health Provider (30-min drive) | Number of tracts with a mental health provider within a 30-min driving range. |
| `FqhcCtTmDr` | `Access_FQHCs` | tract_count | **PASS** | 3234 | 363 | 0 | 6 | 2490 | — | — | Count of Tracts within 30-min drive of Federally Q | Number of tracts with Federally Qualified Health Center within a 30-min driving … |
| `HcvCtTmDr` | `Access_HCVTesting` | tract_count | **PASS** | 3234 | 363 | 0 | 3 | 2490 | — | — | Count of tracts with an HCV testing provider withi | Number of tracts with an HCV testing provider within a 30-minute driving range |
| `HivCtTmDr` | `Access_HIVTesting` | tract_count | **PASS** | 3234 | 363 | 0 | 3 | 2490 | — | — | Count of tracts with an HIV testing provider withi | Number of tracts with an HIV testing provider within a 30-minute driving range |
| `RxCtTmDr2` | `Access_Pharmacies` | tract_count | **PASS** | 3234 | 363 | 0 | 5 | 2485 | — | — | Tracts with Pharmacy (30-min drive) with impedance | Number of tracts with pharmacy within a 30-min driving range with impedance fact… |
| `MhCtTmDr2` | `Access_Mental_Health` | tract_count | **PASS** | 3234 | 363 | 0 | 3 | 2473 | — | — | Tracts with Mental Health Provider (30-min drive)  | Number of tracts with Mental Health Provider within a 30-min driving range, with… |
| `FqhcCtTmDr2` | `Access_FQHCs` | tract_count | **PASS** | 3234 | 363 | 0 | 3 | 2471 | — | — | Count of Tracts within 30-min drive of Federally Q | Number of tracts with Federally Qualified Health Center within a 30-min driving … |
| `HospCtTmDr2` | `Access_Hospitals` | tract_count | **PASS** | 3234 | 363 | 0 | 3 | 2464 | — | — | Tracts with Hospitals (30-min drive) with impedanc | Number of tracts with Hospitals within a 30-min driving range, with impedance |
| `HcvCtTmDr2` | `Access_HCVTesting` | tract_count | **PASS** | 3234 | 363 | 0 | 0 | 2438 | — | — | Tracts with HCV Testing Facility (30-min drive) wi | Number of tracts with HCV Testing Facility within a 30-min driving range, with i… |
| `HivCtTmDr2` | `Access_HIVTesting` | tract_count | **PASS** | 3234 | 363 | 0 | 0 | 2438 | — | — | Tracts with HIV Testing Facility (30-min drive) wi | Number of tracts with HIV Testing Facility within a 30-min driving range, with i… |
| `OtpCtTmDr` | `Access_MOUDs` | tract_count | **PASS** | 3257 | 340 | 0 | 0 | 1331 | — | — | Tracts with Opioid Treatment Program (OTP) (30-min | Number of tracts within 30-min of opioid treatment program driving range |
| `HcvAvTmDr2` | `Access_HCVTesting` | time_minutes | **PASS** | 2928 | 669 | 0 | 52.59 | 179.9 | — | — | Avg. Driving Time to nearest HCV Testing Facility  | Average driving time (minutes) across tracts in state to nearest HCV Testing Fac… |
| `HivAvTmDr2` | `Access_HIVTesting` | time_minutes | **PASS** | 2922 | 675 | 0 | 51.03 | 179.9 | — | — | Avg. Driving Time to nearest HIV Testing Facility  | Average driving time (minutes) across tracts in state to nearest HIV Testing Fac… |
| `FqhcAvTmDr2` | `Access_FQHCs` | time_minutes | **PASS** | 3066 | 531 | 0 | 28.26 | 179.6 | — | — | Average driving time to nearest Federally Qualifie | Average driving time (minutes) across tracts in state to nearest Federally Quali… |
| `HospAvTmDr2` | `Access_Hospitals` | time_minutes | **PASS** | 3102 | 495 | 0 | 27.74 | 179.2 | — | — | Avg. Driving Time to nearest Hospital with Impedan | Average driving time (minutes) across tracts in state to nearest hospital with I… |
| `RxAvTmDr2` | `Access_Pharmacies` | time_minutes | **PASS** | 3101 | 496 | 0 | 16.58 | 178.2 | — | — | Avg. Driving Time (min) to nearest Pharmacy with I | Average driving time (minutes) across tracts in state to nearest pharmacy with I… |
| `MhAvTmDr2` | `Access_Mental_Health` | time_minutes | **PASS** | 3093 | 504 | 0 | 27.79 | 176 | — | — | Avg. Driving Time to nearest Mental Health Provide | Average driving time (minutes) across tracts in state to nearest Mental Health P… |
| `FqhcTmDrP` | `Access_FQHCs` | percent | **PASS** | 3234 | 363 | 0 | 96.27 | 100 | 0 | — | % Tracts within 30-min drive of Federally Qualifie | Percent of tracts with Federally Qualified Health Center within a 30-min driving… |
| `FqhcTmDrP2` | `Access_FQHCs` | percent | **PASS** | 3234 | 363 | 0 | 50 | 100 | 0 | — | % Tracts within 30-min drive of Federally Qualifie | Percent of tracts with Federally Qualified Health Center within a 30-min driving… |
| `HcvTmDrP` | `Access_HCVTesting` | percent | **PASS** | 3234 | 363 | 0 | 50 | 100 | 0 | — | Percent of tracts with an HCV testing provider wit | Percent of tracts within 30-minute drive to an HCV testing provider |
| `HcvTmDrP2` | `Access_HCVTesting` | percent | **PASS** | 3234 | 363 | 0 | 0 | 100 | 0 | — | % Tracts within 30-min Drive of HCV Testing Facili | Percent of tracts with HCV Testing Facility within a 30-mini driving range, with… |
| `HivTmDrP` | `Access_HIVTesting` | percent | **PASS** | 3234 | 363 | 0 | 55.56 | 100 | 0 | — | Percent of tracts with an HIV testing provider wit | Percent of tracts within 30-minute drive to an HIV testing provider |
| `HivTmDrP2` | `Access_HIVTesting` | percent | **PASS** | 3234 | 363 | 0 | 0 | 100 | 0 | — | % Tracts within 30-min Drive of HIV Testing Facili | Percent of tracts with HIV Testing Facility within a 30-mini driving range, with… |
| `HospTmDrP` | `Access_Hospitals` | percent | **PASS** | 3234 | 363 | 0 | 99.69 | 100 | 0 | — | % Tracts within 30-min Drive of Hospital | Percent of tracts with hospital within a 30-mini driving range |
| `HospTmDrP2` | `Access_Hospitals` | percent | **PASS** | 3234 | 363 | 0 | 50 | 100 | 0 | — | % Tracts within 30-min Drive of Hospital with Impe | Percent of tracts with hospital within a 30-mini driving range with Impedance Fa… |
| `MhTmDrP` | `Access_Mental_Health` | percent | **PASS** | 3234 | 363 | 0 | 98.48 | 100 | 0 | — | % Tracts with Mental Health Provider (30-min drive | Percent of tracts with a mental health provider within a 30-min driving range. |
| `MhTmDrP2` | `Access_Mental_Health` | percent | **PASS** | 3234 | 363 | 0 | 50 | 100 | 0 | — | % Tracts within 30-min Drive of Mental Health Prov | Percent of tracts with Mental Health Provider within a 30-mini driving range, wi… |
| `RxTmDrP` | `Access_Pharmacies` | percent | **PASS** | 3234 | 363 | 0 | 100 | 100 | 0 | — | % tracts with Pharmacy (30-min drive) | Percent of tracts with pharmacy within a 30-min driving range |
| `RxTmDrP2` | `Access_Pharmacies` | percent | **PASS** | 3234 | 363 | 0 | 75 | 100 | 0 | — | % tracts with Pharmacy (30-min drive) with Impedan | Percent of tracts with pharmacy within a 30-min driving range with impedance fac… |
| `MetTmBk` | `Access_MOUDs` | time_minutes | **PASS** | 704 | 2893 | 0 | 44.83 | 90 | — | — | Biking Time (min) to nearest Methadone Provider | Biking time (minutes) to nearest methadone provider |
| `BupTmDr` | `Access_MOUDs` | time_minutes | **PASS** | 2868 | 729 | 0 | 20.89 | 89.95 | — | — | Driving Time (min) to nearest Buprenorphine Provid | Driving time (minutes) to nearest buprenorphine provider |
| `HcvAvTmDr` | `Access_HCVTesting` | time_minutes | **PASS** | 2928 | 669 | 0 | 26.3 | 89.95 | — | — | Average time drive to nearest HCV testing provider | Mean driving time (minutes) from tracts to nearest HCV testing provider |
| `HivAvTmDr` | `Access_HIVTesting` | time_minutes | **PASS** | 2922 | 675 | 0 | 25.52 | 89.95 | — | — | Average time drive to nearest HIV provider | Mean driving time (minutes) from tracts to nearest HIV testing provider |
| `NaltTmDr` | `Access_MOUDs` | time_minutes | **PASS** | 2867 | 730 | 0 | 20.68 | 89.95 | — | — | Driving Time (min) to nearest Naltrexone Provider | Driving time (minutes) to nearest naltrexone provider |
| `TlBupTmDr` | `Access_MOUDs` | time_minutes | **PASS** | 2853 | 744 | 0 | 21.88 | 89.95 | — | — | Driving time to nearest telehealth buprenorphine p | Estimated driving time (in minutes) to the nearest provider offering buprenorphi… |
| `BupTmBk` | `Access_MOUDs` | time_minutes | **PASS** | 1641 | 1956 | 0 | 35.84 | 89.89 | — | — | Biking Time (min) to nearest Buprenorphine Provide | Biking time (minutes) to nearest buprenorphine provider |
| `NaltTmBk` | `Access_MOUDs` | time_minutes | **PASS** | 1652 | 1945 | 0 | 35.69 | 89.89 | — | — | Biking Time (min) to nearest Naltrexone Provider | Biking time (minutes) to nearest naltrexone provider |
| `TlBupTmBk` | `Access_MOUDs` | time_minutes | **PASS** | 1581 | 2016 | 0 | 36.41 | 89.89 | — | — | Biking time to nearest telehealth buprenorphine pr | Estimated biking time (in minutes) to the nearest provider offering buprenorphin… |
| `FqhcAvTmDr` | `Access_FQHCs` | time_minutes | **PASS** | 3066 | 531 | 0 | 14.13 | 89.82 | — | — | Average driving time to nearest Federally Qualifie | Average driving time (minutes) across tracts in state to nearest Federally Quali… |
| `MetTmDr` | `Access_MOUDs` | time_minutes | **PASS** | 2371 | 1226 | 0 | 40.03 | 89.69 | — | — | Driving Time (min) to nearest Methadone Provider | Driving time (minutes) to nearest methadone provider |
| `OtpAvTmDr` | `Access_MOUDs` | time_minutes | **PASS** | 2472 | 1125 | 0 | 36.09 | 89.69 | — | — | Driving Time (min) to nearest Opioid Treatment Pro | Average driving time (minutes) across tracts to nearest opioid treatment program… |
| `HospAvTmDr` | `Access_Hospitals` | time_minutes | **PASS** | 3102 | 495 | 0 | 13.87 | 89.61 | — | — | Avg. Driving Time to nearest Hospital | Average driving time (minutes) across tracts in state to nearest hospital. |
| `RxAvTmDr` | `Access_Pharmacies` | time_minutes | **PASS** | 3101 | 496 | 0 | 8.29 | 89.12 | — | — | Avg. Driving Time (min) to nearest Pharmacy  | Average driving time (minutes) across tracts in state to nearest pharmacy. |
| `MetTmWk` | `Access_MOUDs` | time_minutes | **PASS** | 555 | 3042 | 0 | 50.54 | 89.03 | — | — | Walking Time (min) to nearest Methadone Provider | Walking time (minutes) to nearest methadone provider |
| `NaltTmWk` | `Access_MOUDs` | time_minutes | **PASS** | 1515 | 2082 | 0 | 28.29 | 88.54 | — | — | Walking Time (min) to nearest Naltrexone Provider | Walking time (minutes) to nearest naltrexone provider |
| `MhAvTmDr` | `Access_Mental_Health` | time_minutes | **PASS** | 3093 | 504 | 0 | 13.89 | 87.99 | — | — | Driving Time (min) to nearest Mental Health Provid | Average driving time (minutes) across tracts in state to nearest mental health p… |
| `BupTmWk` | `Access_MOUDs` | time_minutes | **PASS** | 1500 | 2097 | 0 | 29.69 | 76.12 | — | — | Walking Time (min) to nearest Buprenorphine Provid | Walking time (minutes) to nearest buprenorphine provider |
| `TlBupTmWk` | `Access_MOUDs` | time_minutes | **PASS** | 1437 | 2160 | 0 | 30.94 | 76.12 | — | — | Walking time to nearest telehealth buprenorphine p | Estimated walking time (in minutes) to the nearest provider offering buprenorphi… |
| `SmokeP` | `Smoking_Population` | percent | **WARN** | 3135 | 462 | 0.06 | 0.18 | 0.38 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | Percentage of Smoking Population | Percentage of Smoking Population |

---

### `county-providers-2010`

Audited columns: **4** | FAIL: **0**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `TotSp` | `Healthcare_Provider_Access` | count | **PASS** | 3140 | 93 | 0 | 9 | 1.386e+04 | — | — | Count of Specialty Physicians | Number of specialty physicians in area |
| `TotPcp` | `Healthcare_Provider_Access` | count | **PASS** | 3140 | 93 | 0 | 13 | 7256 | — | — | Count of Primary Care Physicians (PCPs) | Number of primary care providers in area |
| `SpPer100k` | `Healthcare_Provider_Access` | other | **PASS** | 3140 | 93 | 0 | 39.91 | 1509 | — | — | Specialty Physicians per 100k | Specialty Physicians per total Population X 100,000 |
| `PcpPer100k` | `Healthcare_Provider_Access` | other | **PASS** | 3140 | 93 | 0 | 52.61 | 526.3 | — | — | Primary Care Physicians (PCP) per 100k | PCPs per total Population X 100,000 |

---

### `state-1980`

Audited columns: **38** | FAIL: **2**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `Age15_44` | `Demographic_Characteristics` | percent | **FAIL** | 51 | 0 | 2.271e+05 | 1.421e+06 | 1.154e+07 | 51 | max 1.154e+07 > 100; rows > 100: 51 | % Population: Age 15-44 | Total population between age 15-44 |
| `Ovr65` | `Demographic_Characteristics` | percent | **FAIL** | 51 | 0 | 1.155e+04 | 3.649e+05 | 2.414e+06 | 51 | max 2.414e+06 > 100; rows > 100: 51 | % Population: Age 65+ | Percentage of population between ages of 15 & 24 |
| `TotPop` | `Demographic_Characteristics` | integer | **WARN** | 51 | 0 | 4.019e+05 | 3.025e+06 | 2.367e+07 | — | very large max: 2.367e+07 | Total Population | Total population |
| `Ovr16` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 2.862e+05 | 2.28e+06 | 1.812e+07 | — | — | Count persons over 16 years |  |
| `WhiteE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 1.718e+05 | 2.598e+06 | 1.803e+07 | — | — | Count White Population | Count persons with race identified as white alone. Estimated count in non-decenn… |
| `Ovr18` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 2.711e+05 | 2.17e+06 | 1.728e+07 | — | — | Count persons over 18 years |  |
| `Ovr21` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 2.48e+05 | 1.979e+06 | 1.591e+07 | — | — | Count persons over 21 years |  |
| `TotUnits` | `Housing_Variables` | count | **WARN** | 51 | 0 | 1.526e+05 | 1.145e+06 | 9.223e+06 | — | very large max: 9.223e+06 | Total Occupied Housing Units | Count of total occupied housing units |
| `HisE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 3304 | 5.742e+04 | 4.544e+06 | — | — | Count Hispanic/Latinx Population | Count persons with ethnicity identified as of Hispanic or Latinx origin. Estimat… |
| `BlackE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 1135 | 2.047e+05 | 2.402e+06 | — | — | Count Black/African American Populationw | Count population with race identified as Black or African American alone. Estima… |
| `AsianE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 1315 | 1.637e+04 | 1.193e+06 | — | — | Count Asian Population | Count population with race identified as Asian alone. Estimated count in non-dec… |
| `AmIndE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 984 | 1.052e+04 | 2.014e+05 | — | — | Count Native American/Alaska Native Population | Count population with race identified as Native American or Alaska Native alone.… |
| `PacIsE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 40 | 732 | 1.312e+05 | — | — | Count Native Hawaiian & Other PI Population | Count population with race identified as Native Hawaiian and Other Pacific Islan… |
| `SRatio18` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 82.17 | 90.94 | 115.9 | — | — | Sex ratio among adults aged 18 and older (males pe |  |
| `SRatio` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 86.15 | 94.93 | 112.8 | — | — | Sex ratio for the total population (males per 100  |  |
| `SRatio65` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 57.87 | 67.53 | 101.5 | — | — | Sex ratio among seniors aged 65 and older (males p |  |
| `WhiteP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 26.91 | 88.38 | 99.08 | 0 | — | % White Population | Percentage of population with race identified as white alone |
| `Ovr16P` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 66.68 | 75.28 | 80.78 | 0 | — | % Population over 16 years |  |
| `Ovr18P` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 63.03 | 71.51 | 77.52 | 0 | — | % Population over 18 years |  |
| `Ovr21P` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 56.92 | 65.63 | 71.07 | 0 | — | % Population over 21 years |  |
| `BlackP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.22 | 6.76 | 70.32 | 0 | — | % Black/African American Populationw | Percentage of population with race identified as Black or African American alone |
| `Age15_44P` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 41.79 | 46.42 | 56.51 | 0 | — | % Population: Age 15-44 | Percentage of population below 45 years of age |
| `FemP` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 46.99 | 51.3 | 53.72 | 0 | — | % Population that is Female |  |
| `MaleP` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 46.28 | 48.7 | 53.01 | 0 | — | % Population that is Male |  |
| `EduNoHsP` | `Educational_Characteristics` | percent | **PASS** | 51 | 0 | 17.47 | 32.07 | 46.87 | 0 | — | % Population aged 25 years and over with less than |  |
| `AsianP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.23 | 0.54 | 46.86 | 0 | — | % Asian Population | Percentage of population with race identified as Asian alone |
| `EduHsP` | `Educational_Characteristics` | percent | **PASS** | 51 | 0 | 25.54 | 35.6 | 42.9 | 0 | — | % Population aged 25 years and over whose highest  |  |
| `ChildrenP` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 22.48 | 28.49 | 36.97 | 0 | — | Children % | Percentage of population under age 18 |
| `HisP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.45 | 1.75 | 36.63 | 0 | — | % Population with ethnicity identified as of Hispa |  |
| `HispP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.44 | 1.75 | 36.63 | 0 | — | % Hispanic/Latinx Population | Percentage of population with ethnicity identified as of Hispanic or Latinx orig… |
| `SomeCollegeP` | `Educational_Characteristics` | percent | **PASS** | 51 | 0 | 9.97 | 15.26 | 24.17 | 0 | — | % Population 25 years and over with some college,  |  |
| `PovP` | `Economic_Characteristics` | percent | **PASS** | 51 | 0 | 7.89 | 11.84 | 23.93 | 0 | — | Poverty % | Number of individuals earning below the poverty income threshold as a percentage… |
| `Ovr65P` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 2.87 | 11.27 | 17.31 | 0 | — | % Population: Age 65+ | Percentage of population over 65 |
| `AmIndP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.08 | 0.28 | 15.95 | 0 | — | % Native American/Alaska Native Population | Percentage of population with race identified as Native American or Alaska Nativ… |
| `VacantP` | `Housing_Variables` | percent | **PASS** | 51 | 0 | 4.44 | 7.66 | 14.68 | 0 | — | Vacant Housing Units % | Percentage of vacant housing units |
| `OtherP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.16 | 0.88 | 14.45 | 0 | — | % Other (race) Population | Percentage of Population with race not mentioned in any of the options above (in… |
| `PacIsP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.01 | 0.02 | 13.61 | 0 | — | % Native Hawaiian & Other PI Population | Percentage of population with race identified as Native Hawaiian and Other Pacif… |
| `UnempP` | `Economic_Characteristics` | percent | **PASS** | 51 | 0 | 3.7 | 6.3 | 10.95 | 0 | — | Unemployment % | The number of unemployed individuals as a percentage of the civilian labor force |

---

### `state-1990`

Audited columns: **40** | FAIL: **2**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `Age15_44` | `Demographic_Characteristics` | percent | **FAIL** | 51 | 0 | 2.111e+05 | 1.643e+06 | 1.488e+07 | 51 | max 1.488e+07 > 100; rows > 100: 51 | % Population: Age 15-44 | Total population between age 15-44 |
| `Ovr65` | `Demographic_Characteristics` | percent | **FAIL** | 51 | 0 | 2.237e+04 | 4.261e+05 | 3.136e+06 | 51 | max 3.136e+06 > 100; rows > 100: 51 | % Population: Age 65+ | Percentage of population between ages of 15 & 24 |
| `TotPop` | `Demographic_Characteristics` | integer | **WARN** | 51 | 0 | 4.536e+05 | 3.294e+06 | 2.975e+07 | — | very large max: 2.975e+07 | Total Population | Total population |
| `Ovr16` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 3.32e+05 | 2.617e+06 | 2.278e+07 | — | — | Count persons over 16 years |  |
| `Ovr18` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 3.181e+05 | 2.538e+06 | 2.201e+07 | — | — | Count persons over 18 years |  |
| `Ovr21` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 2.98e+05 | 2.381e+06 | 2.06e+07 | — | — | Count persons over 21 years |  |
| `WhiteE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 1.797e+05 | 2.839e+06 | 2.052e+07 | — | — | Count White Population | Count persons with race identified as white alone. Estimated count in non-decenn… |
| `TotUnits` | `Housing_Variables` | count | **WARN** | 51 | 0 | 2.034e+05 | 1.424e+06 | 1.118e+07 | — | very large max: 1.118e+07 | Total Occupied Housing Units | Count of total occupied housing units |
| `HisE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 3661 | 8.46e+04 | 7.688e+06 | — | — | Count Hispanic/Latinx Population | Count persons with ethnicity identified as of Hispanic or Latinx origin. Estimat… |
| `PacIsE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 889 | 4.199e+04 | 4.05e+06 | — | — | Count Native Hawaiian & Other PI Population | Count population with race identified as Native Hawaiian and Other Pacific Islan… |
| `BlackE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 1951 | 2.445e+05 | 2.859e+06 | — | — | Count Black/African American Populationw | Count population with race identified as Black or African American alone. Estima… |
| `AsianE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 2638 | 3.523e+04 | 2.735e+06 | — | — | Count Asian Population | Count population with race identified as Asian alone. Estimated count in non-dec… |
| `AmIndE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 1466 | 1.651e+04 | 2.524e+05 | — | — | Count Native American/Alaska Native Population | Count population with race identified as Native American or Alaska Native alone.… |
| `SRatio18` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 84.04 | 91.08 | 113.6 | — | — | Sex ratio among adults aged 18 and older (males pe |  |
| `SRatio` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 87.36 | 94.45 | 111.4 | — | — | Sex ratio for the total population (males per 100  |  |
| `WhiteP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 29.6 | 86.99 | 98.64 | 0 | — | % White Population | Percentage of population with race identified as white alone |
| `SRatio65` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 57.9 | 66.49 | 90.47 | — | — | Sex ratio among seniors aged 65 and older (males p |  |
| `Ovr16P` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 67 | 76.77 | 82.79 | 0 | — | % Population over 16 years |  |
| `Ovr18P` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 63.58 | 74.08 | 80.71 | 0 | — | % Population over 18 years |  |
| `Ovr21P` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 58.34 | 69.3 | 74.89 | 0 | — | % Population over 21 years |  |
| `BlackP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.3 | 7.13 | 65.84 | 0 | — | % Black/African American Populationw | Percentage of population with race identified as Black or African American alone |
| `Age15_44P` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 43.26 | 46.72 | 53.53 | 0 | — | % Population: Age 15-44 | Percentage of population below 45 years of age |
| `FemP` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 47.3 | 51.43 | 53.37 | 0 | — | % Population that is Female |  |
| `MaleP` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 46.63 | 48.57 | 52.7 | 0 | — | % Population that is Male |  |
| `AsianP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.41 | 1.11 | 47.16 | 0 | — | % Asian Population | Percentage of population with race identified as Asian alone |
| `EduHsP` | `Educational_Characteristics` | percent | **PASS** | 51 | 0 | 21.2 | 30.15 | 38.55 | 0 | — | % Population aged 25 years and over whose highest  |  |
| `HisP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.47 | 2.37 | 38.23 | 0 | — | % Population with ethnicity identified as of Hispa |  |
| `HispP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.47 | 2.37 | 38.23 | 0 | — | % Hispanic/Latinx Population | Percentage of population with ethnicity identified as of Hispanic or Latinx orig… |
| `ChildrenP` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 19.29 | 25.92 | 36.42 | 0 | — | Children % | Percentage of population under age 18 |
| `EduNoHsP` | `Educational_Characteristics` | percent | **PASS** | 51 | 0 | 13.37 | 23.31 | 35.72 | 0 | — | % Population aged 25 years and over with less than |  |
| `SomeCollegeP` | `Educational_Characteristics` | percent | **PASS** | 51 | 0 | 17.03 | 24.04 | 35.68 | 0 | — | % Population 25 years and over with some college,  |  |
| `PovP` | `Economic_Characteristics` | percent | **PASS** | 51 | 0 | 6.42 | 12.42 | 25.21 | 0 | — | Poverty % | Number of individuals earning below the poverty income threshold as a percentage… |
| `VacantP` | `Housing_Variables` | percent | **PASS** | 51 | 0 | 6.51 | 10.36 | 22.33 | 0 | — | Vacant Housing Units % | Percentage of vacant housing units |
| `Ovr65P` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 4.07 | 12.67 | 18.31 | 0 | — | % Population: Age 65+ | Percentage of population over 65 |
| `BachelorsP` | `Educational_Characteristics` | percent | **PASS** | 51 | 0 | 7.52 | 13.09 | 17.99 | 0 | — | % Persons aged 25 years and over with a bachelor’s |  |
| `GradSclP` | `Educational_Characteristics` | percent | **PASS** | 51 | 0 | 4.45 | 6.4 | 17.21 | 0 | — | % Population aged 25 years and over with a graduat |  |
| `AmIndP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.12 | 0.41 | 15.58 | 0 | — | % Native American/Alaska Native Population | Percentage of population with race identified as Native American or Alaska Nativ… |
| `PacIsP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.01 | 0.03 | 14.66 | 0 | — | % Native Hawaiian & Other PI Population | Percentage of population with race identified as Native Hawaiian and Other Pacif… |
| `OtherP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.1 | 0.99 | 13.23 | 0 | — | % Other (race) Population | Percentage of Population with race not mentioned in any of the options above (in… |
| `UnempP` | `Economic_Characteristics` | percent | **PASS** | 51 | 0 | 3.52 | 6.16 | 9.65 | 0 | — | Unemployment % | The number of unemployed individuals as a percentage of the civilian labor force |

---

### `state-2000`

Audited columns: **41** | FAIL: **2**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `Age15_44` | `Demographic_Characteristics` | percent | **FAIL** | 51 | 0 | 2.14e+05 | 1.763e+06 | 1.554e+07 | 51 | max 1.554e+07 > 100; rows > 100: 51 | % Population: Age 15-44 | Total population between age 15-44 |
| `Ovr65` | `Demographic_Characteristics` | percent | **FAIL** | 51 | 0 | 3.57e+04 | 4.702e+05 | 3.596e+06 | 51 | max 3.596e+06 > 100; rows > 100: 51 | % Population: Age 65+ | Percentage of population between ages of 15 & 24 |
| `TotPop` | `Demographic_Characteristics` | integer | **WARN** | 51 | 0 | 4.938e+05 | 4.012e+06 | 3.386e+07 | — | very large max: 3.386e+07 | Total Population | Total population |
| `Ovr16` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 3.819e+05 | 3.115e+06 | 2.56e+07 | — | — | Count persons over 16 years |  |
| `Ovr18` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 3.649e+05 | 3.002e+06 | 2.462e+07 | — | — | Count persons over 18 years |  |
| `Ovr21` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 3.408e+05 | 2.814e+06 | 2.315e+07 | — | — | Count persons over 21 years |  |
| `WhiteE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 1.761e+05 | 2.856e+06 | 2.017e+07 | — | — | Count White Population | Count persons with race identified as white alone. Estimated count in non-decenn… |
| `TotUnits` | `Housing_Variables` | count | **WARN** | 51 | 0 | 2.239e+05 | 1.751e+06 | 1.221e+07 | — | very large max: 1.221e+07 | Total Occupied Housing Units | Count of total occupied housing units |
| `HisE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 5504 | 1.793e+05 | 1.097e+07 | — | — | Count Hispanic/Latinx Population | Count persons with ethnicity identified as of Hispanic or Latinx origin. Estimat… |
| `AsianE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 2771 | 5.666e+04 | 3.698e+06 | — | — | Count Asian Population | Count population with race identified as Asian alone. Estimated count in non-dec… |
| `BlackE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 2692 | 2.96e+05 | 3.014e+06 | — | — | Count Black/African American Populationw | Count population with race identified as Black or African American alone. Estima… |
| `AmIndE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 1713 | 2.243e+04 | 3.333e+05 | — | — | Count Native American/Alaska Native Population | Count population with race identified as Native American or Alaska Native alone.… |
| `PacIsE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 141 | 2005 | 1.17e+05 | — | — | Count Native Hawaiian & Other PI Population | Count population with race identified as Native Hawaiian and Other Pacific Islan… |
| `SRatio18` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 86.09 | 93.28 | 107.6 | — | — | Sex ratio among adults aged 18 and older (males pe |  |
| `SRatio` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 88.99 | 96.26 | 107 | — | — | Sex ratio for the total population (males per 100  |  |
| `WhiteP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 24.31 | 81.64 | 96.95 | 0 | — | % White Population | Percentage of population with race identified as white alone |
| `SRatio65` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 61.22 | 70.03 | 88.14 | — | — | Sex ratio among seniors aged 65 and older (males p |  |
| `Ovr16P` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 71.58 | 77.5 | 81.91 | 0 | — | % Population over 16 years |  |
| `Ovr18P` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 67.82 | 74.5 | 79.9 | 0 | — | % Population over 18 years |  |
| `Ovr21P` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 61.75 | 70.08 | 74.33 | 0 | — | % Population over 21 years |  |
| `BlackP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.3 | 6.78 | 60.01 | 0 | — | % Black/African American Populationw | Percentage of population with race identified as Black or African American alone |
| `FemP` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 48.3 | 50.95 | 52.91 | 0 | — | % Population that is Female |  |
| `MaleP` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 47.09 | 49.05 | 51.7 | 0 | — | % Population that is Male |  |
| `Age15_44P` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 40.74 | 43.7 | 48.79 | 0 | — | % Population: Age 15-44 | Percentage of population below 45 years of age |
| `DisbP` | `Population_withDisability` | percent | **PASS** | 51 | 0 | 25.16 | 32.72 | 48.16 | 0 | — | % Population with Disability | Percentage of civilian non institutionalized population with a disability |
| `HisP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.68 | 4.71 | 42.08 | 0 | — | % Population with ethnicity identified as of Hispa |  |
| `HispP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.68 | 4.71 | 42.08 | 0 | — | % Hispanic/Latinx Population | Percentage of population with ethnicity identified as of Hispanic or Latinx orig… |
| `AsianP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.52 | 1.66 | 41.53 | 0 | — | % Asian Population | Percentage of population with race identified as Asian alone |
| `EduHsP` | `Educational_Characteristics` | percent | **PASS** | 51 | 0 | 20.13 | 29.36 | 39.42 | 0 | — | % Population aged 25 years and over whose highest  |  |
| `ChildrenP` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 20.1 | 25.5 | 32.18 | 0 | — | Children % | Percentage of population under age 18 |
| `OtherP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 1.07 | 3.84 | 32.06 | 0 | — | % Other (race) Population | Percentage of Population with race not mentioned in any of the options above (in… |
| `SomeCollegeP` | `Educational_Characteristics` | percent | **PASS** | 51 | 0 | 13.86 | 20.21 | 28.05 | 0 | — | % Population 25 years and over with some college,  |  |
| `EduNoHsP` | `Educational_Characteristics` | percent | **PASS** | 51 | 0 | 11.67 | 17.87 | 27.14 | 0 | — | % Population aged 25 years and over with less than |  |
| `BachelorsP` | `Educational_Characteristics` | percent | **PASS** | 51 | 0 | 8.89 | 15.58 | 21.57 | 0 | — | % Persons aged 25 years and over with a bachelor’s |  |
| `GradSclP` | `Educational_Characteristics` | percent | **PASS** | 51 | 0 | 5.46 | 8.07 | 21 | 0 | — | % Population aged 25 years and over with a graduat |  |
| `VacantP` | `Housing_Variables` | percent | **PASS** | 51 | 0 | 5.83 | 9.64 | 20.51 | 0 | — | Vacant Housing Units % | Percentage of vacant housing units |
| `PovP` | `Economic_Characteristics` | percent | **PASS** | 51 | 0 | 6.55 | 11.42 | 20.22 | 0 | — | Poverty % | Number of individuals earning below the poverty income threshold as a percentage… |
| `Ovr65P` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 5.69 | 12.73 | 17.57 | 0 | — | % Population: Age 65+ | Percentage of population over 65 |
| `AmIndP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.15 | 0.5 | 15.64 | 0 | — | % Native American/Alaska Native Population | Percentage of population with race identified as Native American or Alaska Nativ… |
| `UnempP` | `Economic_Characteristics` | percent | **PASS** | 51 | 0 | 3.55 | 5.57 | 10.8 | 0 | — | Unemployment % | The number of unemployed individuals as a percentage of the civilian labor force |
| `PacIsP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.02 | 0.05 | 9.38 | 0 | — | % Native Hawaiian & Other PI Population | Percentage of population with race identified as Native Hawaiian and Other Pacif… |

---

### `state-2010`

Audited columns: **43** | FAIL: **1**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `Age15_44` | `Demographic_Characteristics` | percent | **FAIL** | 51 | 0 | 2.231e+05 | 1.73e+06 | 1.609e+07 | 51 | max 1.609e+07 > 100; rows > 100: 51 | % Population: Age 15-44 | Total population between age 15-44 |
| `TotPop` | `Demographic_Characteristics` | integer | **WARN** | 51 | 0 | 5.636e+05 | 4.339e+06 | 3.725e+07 | — | very large max: 3.725e+07 | Total Population | Total population |
| `WhiteE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 2.315e+05 | 3.06e+06 | 2.145e+07 | — | — | Count White Population | Count persons with race identified as white alone. Estimated count in non-decenn… |
| `TotUnits` | `Housing_Variables` | count | **WARN** | 51 | 0 | 2.614e+05 | 1.928e+06 | 1.367e+07 | — | very large max: 1.367e+07 | Total Occupied Housing Units | Count of total occupied housing units |
| `HisE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 6328 | 1.82e+05 | 9.257e+06 | — | — | Count Hispanic/Latinx Population | Count persons with ethnicity identified as of Hispanic or Latinx origin. Estimat… |
| `OtherE` | `Race_Ethnicity` | count | **WARN** | 51 | 0 | 2105 | 1.3e+05 | 6.317e+06 | — | very large max: 6.317e+06 | Count Other (race) Population | Count of Population with race not mentioned in any of the options above (include… |
| `AsianE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 4426 | 9.124e+04 | 4.861e+06 | — | — | Count Asian Population | Count population with race identified as Asian alone. Estimated count in non-dec… |
| `BlackE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 4027 | 3.051e+05 | 3.074e+06 | — | — | Count Black/African American Populationw | Count population with race identified as Black or African American alone. Estima… |
| `TotVetPop` | `Veteran_Population` | integer | **WARN** | 51 | 0 | 3.078e+04 | 3.22e+05 | 1.953e+06 | — | very large max: 1.953e+06 | Total Veteran Population | Total Veteran population |
| `TwoRaceE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 1.075e+04 | 1.043e+05 | 1.815e+06 | — | — | Count Population identifying as two or more races | Count persons identifying as two or more races. Estimated count in non-decennial… |
| `AmIndE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 2079 | 2.822e+04 | 3.628e+05 | — | — | Count Native American/Alaska Native Population | Count population with race identified as Native American or Alaska Native alone.… |
| `PacIsE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 160 | 2706 | 1.444e+05 | — | — | Count Native Hawaiian & Other PI Population | Count population with race identified as Native Hawaiian and Other Pacific Islan… |
| `PciE` | `Economic_Characteristics` | integer | **PASS** | 51 | 0 | 2.067e+04 | 2.654e+04 | 4.5e+04 | — | — | Per Capita Income | Per capita income for individuals in the past 12 months (in 2018 inflation-adjus… |
| `MedInc` | `Economic_Characteristics` | integer | **PASS** | 51 | 0 | 2.078e+04 | 2.639e+04 | 3.823e+04 | — | — | Median Income | Median income for individuals in the past 12 months (in 2018 inflation-adjusted … |
| `SRatio18` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 87.2 | 94.43 | 109.5 | — | — | Sex ratio among adults aged 18 and older (males pe |  |
| `SRatio` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 98.28 | 104.8 | 106.6 | — | — | Sex ratio for the total population (males per 100  |  |
| `SRatio65` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 67.35 | 76.7 | 95.29 | — | — | Sex ratio among seniors aged 65 and older (males p |  |
| `WhiteP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 24.74 | 77.57 | 95.29 | 0 | — | % White Population | Percentage of population with race identified as white alone |
| `Ovr16P` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 71.6 | 79.12 | 85.18 | 0 | — | % Population over 16 years |  |
| `Ovr18P` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 68.49 | 76.31 | 83.25 | 0 | — | % Population over 18 years |  |
| `Ovr21P` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 63.65 | 71.82 | 77.36 | 0 | — | % Population over 21 years |  |
| `Age15_44P` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 36.43 | 39.97 | 51.42 | 0 | — | % Population: Age 15-44 | Percentage of population below 45 years of age |
| `BlackP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.41 | 7.4 | 50.71 | 0 | — | % Black/African American Populationw | Percentage of population with race identified as Black or African American alone |
| `EduHsP` | `Educational_Characteristics` | percent | **PASS** | 51 | 0 | 19.94 | 29.67 | 41.29 | 0 | — | % Population aged 25 years and over whose highest  |  |
| `AsianP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.63 | 2.27 | 38.6 | 0 | — | % Asian Population | Percentage of population with race identified as Asian alone |
| `HispP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.79 | 5.32 | 31.63 | 0 | — | % Hispanic/Latinx Population | Percentage of population with ethnicity identified as of Hispanic or Latinx orig… |
| `GradSclP` | `Educational_Characteristics` | percent | **PASS** | 51 | 0 | 6.37 | 9.52 | 27.24 | 0 | — | % Population aged 25 years and over with a graduat |  |
| `OtherP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 1.79 | 6.14 | 24.82 | 0 | — | % Other (race) Population | Percentage of Population with race not mentioned in any of the options above (in… |
| `TwoRaceP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 1.15 | 2.36 | 23.57 | 0 | — | % Population identifying as two or more races |  |
| `BachelorsP` | `Educational_Characteristics` | percent | **PASS** | 51 | 0 | 10.57 | 17.41 | 23.03 | 0 | — | % Persons aged 25 years and over with a bachelor’s |  |
| `VacantP` | `Housing_Variables` | percent | **PASS** | 51 | 0 | 8 | 12 | 23 | 0 | — | Vacant Housing Units % | Percentage of vacant housing units |
| `SomeCollegeP` | `Educational_Characteristics` | percent | **PASS** | 51 | 0 | 11.91 | 17.18 | 22.72 | 0 | — | % Population 25 years and over with some college,  |  |
| `PovP` | `Economic_Characteristics` | percent | **PASS** | 51 | 0 | 8.44 | 14.23 | 22.29 | 0 | — | Poverty % | Number of individuals earning below the poverty income threshold as a percentage… |
| `EduNoHsP` | `Educational_Characteristics` | percent | **PASS** | 51 | 0 | 8.66 | 12.74 | 20.38 | 0 | — | % Population aged 25 years and over with less than |  |
| `DisbP` | `Population_withDisability` | percent | **PASS** | 51 | 0 | 8.8 | 12 | 19 | 0 | — | % Population with Disability | Percentage of civilian non institutionalized population with a disability |
| `MaleP` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 10.19 | 13.62 | 17.8 | 0 | — | % Population that is Male |  |
| `Ovr65P` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 7.74 | 13.51 | 17.34 | 0 | — | % Population: Age 65+ | Percentage of population over 65 |
| `FemP` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 10.37 | 13.04 | 17.02 | 0 | — | % Population that is Female |  |
| `AmIndP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.2 | 0.59 | 14.77 | 0 | — | % Native American/Alaska Native Population | Percentage of population with race identified as Native American or Alaska Nativ… |
| `VetP` | `Veteran_Population` | percent | **PASS** | 51 | 0 | 6.17 | 10.35 | 14.22 | 0 | — | % Veteran Population | Percent of population that are veterans |
| `UnempP` | `Economic_Characteristics` | percent | **PASS** | 51 | 0 | 3.2 | 7.71 | 11.02 | 0 | — | Unemployment % | The number of unemployed individuals as a percentage of the civilian labor force |
| `PacIsP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.02 | 0.06 | 9.96 | 0 | — | % Native Hawaiian & Other PI Population | Percentage of population with race identified as Native Hawaiian and Other Pacif… |
| `GiniCoeff` | `Foreclosure_Rate` | other | **PASS** | 51 | 0 | 0.4132 | 0.4559 | 0.5315 | — | — | Income Inequality (Gini Coefficient) | Income Inequality (Gini Coefficient) |

---

### `state-2013`

Audited columns: **10** | FAIL: **0**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `HcvD` | `HepatitisC_Rates` | integer | **PASS** | 51 | 0 | 22 | 234 | 3476 | — | — | Hepatitis C Deaths | Total Hepatitis C deaths |
| `A50_74HcvD` | `HepatitisC_Rates` | integer | **PASS** | 48 | 3 | 17 | 199.5 | 2809 | — | — | Hepatitis C Deaths - 50 to 74 years old | Hepatitis C deaths among populations between 50 and 74 years of age |
| `MlHcvD` | `HepatitisC_Rates` | integer | **PASS** | 51 | 0 | 15 | 172 | 2442 | — | — | Hepatitis C Deaths - Men | Hepatitis C deaths among men |
| `FlHcvD` | `HepatitisC_Rates` | integer | **PASS** | 48 | 3 | 11 | 70 | 1034 | — | — | Hepatitis C Deaths - Women | Hepatitis C deaths among women |
| `HspHcvD` | `HepatitisC_Rates` | integer | **PASS** | 23 | 28 | 10 | 26 | 967 | — | — | Hepatitis C Deaths - Hispanic | Hepatitis C deaths among hispanic populations |
| `BlkHcvD` | `HepatitisC_Rates` | integer | **PASS** | 36 | 15 | 10 | 61.5 | 373 | — | — | Hepatitis C Deaths - Black | Hepatitis C deaths among Black population |
| `O75HcvD` | `HepatitisC_Rates` | integer | **PASS** | 19 | 32 | 10 | 21 | 350 | — | — | Hepatitis C Deaths - Over 75 years old | Hepatitis C deaths among populations over 75 years of age |
| `U50HcvD` | `HepatitisC_Rates` | integer | **PASS** | 37 | 14 | 10 | 24 | 298 | — | — | Hepatitis C Deaths - Under 50 years old | Hepatitis C deaths in populations under 50 years of age |
| `AsPiHcvD` | `HepatitisC_Rates` | integer | **PASS** | 10 | 41 | 10 | 17.5 | 213 | — | — | Hepatitis C Deaths - Asian & Pacific Islander | Hepatitis C deaths among Asian and Pacific Islander populations |
| `AmInHcvD` | `HepatitisC_Rates` | integer | **PASS** | 9 | 42 | 11 | 17 | 55 | — | — | Hepatitis C Deaths - American Indian | Hepatitis C deaths among American Indian populations |

---

### `state-2014`

Audited columns: **12** | FAIL: **0**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `HcvD` | `HepatitisC_Rates` | integer | **PASS** | 51 | 0 | 24 | 246 | 3409 | — | — | Hepatitis C Deaths | Total Hepatitis C deaths |
| `A50_74HcvD` | `HepatitisC_Rates` | integer | **PASS** | 49 | 2 | 12 | 214 | 2800 | — | — | Hepatitis C Deaths - 50 to 74 years old | Hepatitis C deaths among populations between 50 and 74 years of age |
| `MlHcvD` | `HepatitisC_Rates` | integer | **PASS** | 51 | 0 | 17 | 165 | 2417 | — | — | Hepatitis C Deaths - Men | Hepatitis C deaths among men |
| `HspHcvD` | `HepatitisC_Rates` | integer | **PASS** | 26 | 25 | 10 | 28 | 997 | — | — | Hepatitis C Deaths - Hispanic | Hepatitis C deaths among hispanic populations |
| `FlHcvD` | `HepatitisC_Rates` | integer | **PASS** | 48 | 3 | 10 | 78.5 | 992 | — | — | Hepatitis C Deaths - Women | Hepatitis C deaths among women |
| `BlkHcvD` | `HepatitisC_Rates` | integer | **PASS** | 36 | 15 | 12 | 63 | 397 | — | — | Hepatitis C Deaths - Black | Hepatitis C deaths among Black population |
| `O75HcvD` | `HepatitisC_Rates` | integer | **PASS** | 20 | 31 | 10 | 26 | 319 | — | — | Hepatitis C Deaths - Over 75 years old | Hepatitis C deaths among populations over 75 years of age |
| `U50HcvD` | `HepatitisC_Rates` | integer | **PASS** | 31 | 20 | 10 | 25 | 274 | — | — | Hepatitis C Deaths - Under 50 years old | Hepatitis C deaths in populations under 50 years of age |
| `AsPiHcvD` | `HepatitisC_Rates` | integer | **PASS** | 6 | 45 | 10 | 27.5 | 193 | — | — | Hepatitis C Deaths - Asian & Pacific Islander | Hepatitis C deaths among Asian and Pacific Islander populations |
| `AmInHcvD` | `HepatitisC_Rates` | integer | **PASS** | 7 | 44 | 10 | 25 | 57 | — | — | Hepatitis C Deaths - American Indian | Hepatitis C deaths among American Indian populations |
| `OdMortRt` | `Opioid_Outcomes` | other | **PASS** | 51 | 0 | 6.3 | 15.2 | 35.5 | — | — | Overdose Mortality Rate | Overdose mortality rate |
| `MedPolProp` | `Medicaid_Policy_Proportion` | other | **PASS** | 51 | 0 | 0 | 0.75 | 1 | — | — | Medicaid Expansion Proportion | Proportion of given year for which Medicaid Expansion was implemented / in effec… |

---

### `state-2015`

Audited columns: **12** | FAIL: **0**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `HcvD` | `HepatitisC_Rates` | integer | **PASS** | 51 | 0 | 30 | 234 | 3245 | — | — | Hepatitis C Deaths | Total Hepatitis C deaths |
| `A50_74HcvD` | `HepatitisC_Rates` | integer | **PASS** | 51 | 0 | 10 | 197 | 2645 | — | — | Hepatitis C Deaths - 50 to 74 years old | Hepatitis C deaths among populations between 50 and 74 years of age |
| `MlHcvD` | `HepatitisC_Rates` | integer | **PASS** | 51 | 0 | 21 | 182 | 2281 | — | — | Hepatitis C Deaths - Men | Hepatitis C deaths among men |
| `FlHcvD` | `HepatitisC_Rates` | integer | **PASS** | 45 | 6 | 17 | 79 | 964 | — | — | Hepatitis C Deaths - Women | Hepatitis C deaths among women |
| `HspHcvD` | `HepatitisC_Rates` | integer | **PASS** | 23 | 28 | 10 | 32 | 959 | — | — | Hepatitis C Deaths - Hispanic | Hepatitis C deaths among hispanic populations |
| `BlkHcvD` | `HepatitisC_Rates` | integer | **PASS** | 37 | 14 | 11 | 52 | 370 | — | — | Hepatitis C Deaths - Black | Hepatitis C deaths among Black population |
| `O75HcvD` | `HepatitisC_Rates` | integer | **PASS** | 18 | 33 | 10 | 33 | 352 | — | — | Hepatitis C Deaths - Over 75 years old | Hepatitis C deaths among populations over 75 years of age |
| `U50HcvD` | `HepatitisC_Rates` | integer | **PASS** | 30 | 21 | 10 | 28 | 233 | — | — | Hepatitis C Deaths - Under 50 years old | Hepatitis C deaths in populations under 50 years of age |
| `AsPiHcvD` | `HepatitisC_Rates` | integer | **PASS** | 7 | 44 | 10 | 25 | 179 | — | — | Hepatitis C Deaths - Asian & Pacific Islander | Hepatitis C deaths among Asian and Pacific Islander populations |
| `AmInHcvD` | `HepatitisC_Rates` | integer | **PASS** | 8 | 43 | 12 | 18.5 | 68 | — | — | Hepatitis C Deaths - American Indian | Hepatitis C deaths among American Indian populations |
| `OdMortRt` | `Opioid_Outcomes` | other | **PASS** | 51 | 0 | 6.9 | 16 | 41.5 | — | — | Overdose Mortality Rate | Overdose mortality rate |
| `MedPolProp` | `Medicaid_Policy_Proportion` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Medicaid Expansion Proportion | Proportion of given year for which Medicaid Expansion was implemented / in effec… |

---

### `state-2016`

Audited columns: **12** | FAIL: **0**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `HcvD` | `HepatitisC_Rates` | integer | **PASS** | 51 | 0 | 20 | 240 | 2917 | — | — | Hepatitis C Deaths | Total Hepatitis C deaths |
| `A50_74HcvD` | `HepatitisC_Rates` | integer | **PASS** | 50 | 1 | 10 | 202.5 | 2406 | — | — | Hepatitis C Deaths - 50 to 74 years old | Hepatitis C deaths among populations between 50 and 74 years of age |
| `MlHcvD` | `HepatitisC_Rates` | integer | **PASS** | 51 | 0 | 13 | 176 | 2033 | — | — | Hepatitis C Deaths - Men | Hepatitis C deaths among men |
| `FlHcvD` | `HepatitisC_Rates` | integer | **PASS** | 48 | 3 | 11 | 70.5 | 884 | — | — | Hepatitis C Deaths - Women | Hepatitis C deaths among women |
| `HspHcvD` | `HepatitisC_Rates` | integer | **PASS** | 25 | 26 | 10 | 27 | 868 | — | — | Hepatitis C Deaths - Hispanic | Hepatitis C deaths among hispanic populations |
| `BlkHcvD` | `HepatitisC_Rates` | integer | **PASS** | 38 | 13 | 12 | 50 | 369 | — | — | Hepatitis C Deaths - Black | Hepatitis C deaths among Black population |
| `O75HcvD` | `HepatitisC_Rates` | integer | **PASS** | 18 | 33 | 11 | 17 | 308 | — | — | Hepatitis C Deaths - Over 75 years old | Hepatitis C deaths among populations over 75 years of age |
| `U50HcvD` | `HepatitisC_Rates` | integer | **PASS** | 26 | 25 | 10 | 23.5 | 193 | — | — | Hepatitis C Deaths - Under 50 years old | Hepatitis C deaths in populations under 50 years of age |
| `AsPiHcvD` | `HepatitisC_Rates` | integer | **PASS** | 5 | 46 | 24 | 26 | 159 | — | — | Hepatitis C Deaths - Asian & Pacific Islander | Hepatitis C deaths among Asian and Pacific Islander populations |
| `AmInHcvD` | `HepatitisC_Rates` | integer | **PASS** | 10 | 41 | 10 | 15.5 | 52 | — | — | Hepatitis C Deaths - American Indian | Hepatitis C deaths among American Indian populations |
| `OdMortRt` | `Opioid_Outcomes` | other | **PASS** | 51 | 0 | 6.4 | 19.3 | 52 | — | — | Overdose Mortality Rate | Overdose mortality rate |
| `MedPolProp` | `Medicaid_Policy_Proportion` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Medicaid Expansion Proportion | Proportion of given year for which Medicaid Expansion was implemented / in effec… |

---

### `state-2017`

Audited columns: **51** | FAIL: **0**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `TotHcv` | `HepatitisC_Rates` | other | **PASS** | 51 | 0 | 2600 | 3.07e+04 | 3.189e+05 | — | — | Yearly Hepatitis C cases (2013-2016) | Mean total yearly Hepitatis C cases from 2013-2016 |
| `NonBlkHcv` | `HepatitisC_Rates` | other | **PASS** | 51 | 0 | 1200 | 2.05e+04 | 2.744e+05 | — | — | Yearly Hepatitis C cases - non-Black (2013-2016) | Mean yearly Hepatitis C cases in populations non-Black other race/ethnicity popu… |
| `A50_74Hcv` | `HepatitisC_Rates` | other | **PASS** | 51 | 0 | 1500 | 1.98e+04 | 2.546e+05 | — | — | Yearly Hepatitis C cases - 50 to 74 years old (201 | Mean yearly Hepatitis C cases in people between 50 to 74 years of age from 2013-… |
| `MlHcv` | `HepatitisC_Rates` | other | **PASS** | 51 | 0 | 1800 | 1.98e+04 | 2.252e+05 | — | — | Yearly Hepatitis C cases - Men (2013-2016) | Mean yearly Hepatitis C cases in men from 2013-2016 |
| `FmHcv` | `HepatitisC_Rates` | other | **PASS** | 51 | 0 | 600 | 1.05e+04 | 9.8e+04 | — | — | Yearly Hepatitis C cases - Women (2013-2016) | Mean yearly Hepatitis C cases in women from 2013-2016 |
| `Un50Hcv` | `HepatitisC_Rates` | other | **PASS** | 51 | 0 | 800 | 9100 | 5.48e+04 | — | — | Yearly Hepatitis C cases - Under 50 years old (201 | Mean yearly Hepatatis C cases in people under 50 years of age from 2013-2016 |
| `BlkHcv` | `HepatitisC_Rates` | other | **PASS** | 51 | 0 | 100 | 5300 | 4.94e+04 | — | — | Yearly Hepatitis C cases - Black (2013-2016) | Mean yearly Hepatitis C cases in populations identified as non-hispanic Black al… |
| `Ov75Hcv` | `HepatitisC_Rates` | other | **PASS** | 51 | 0 | 100 | 700 | 1.33e+04 | — | — | Yearly Hepatitis C cases - Over 75 years old (2013 | Mean yearly Hepatitis C cases in people over 75 years of age from 2013-2016 |
| `AvHcvD` | `HepatitisC_Rates` | other | **PASS** | 51 | 0 | 24.2 | 236.6 | 3135 | — | — | Average Hepitatis C virus Deaths (5-Year Averages) | Mean total yearly Hepatitis C deaths from 2013-2017, 2018-2022 |
| `HcvD` | `HepatitisC_Rates` | integer | **PASS** | 51 | 0 | 23 | 235 | 2630 | — | — | Hepatitis C Deaths | Total Hepatitis C deaths |
| `AvA50_74HcvD` | `HepatitisC_Rates` | other | **PASS** | 51 | 0 | 1.6 | 198.6 | 2563 | — | — | Average Ages between 50 to 74 Hepitatis C virus De | Mean yearly Hepatitis C deaths among people between 50 and 74 years of age from … |
| `AvMlHcvD` | `HepatitisC_Rates` | other | **PASS** | 51 | 0 | 17.4 | 169.8 | 2202 | — | — | Hepatitis C Deaths - Men (5-Year Averages) | Mean yearly Hepatitis C deaths among men from 2013-2017 |
| `A50_74HcvD` | `HepatitisC_Rates` | integer | **PASS** | 48 | 3 | 10 | 214.5 | 2154 | — | — | Hepatitis C Deaths - 50 to 74 years old | Hepatitis C deaths among populations between 50 and 74 years of age |
| `MlHcvD` | `HepatitisC_Rates` | integer | **PASS** | 51 | 0 | 15 | 167 | 1838 | — | — | Hepatitis C Deaths - Men | Hepatitis C deaths among men |
| `AvFlHcvD` | `HepatitisC_Rates` | other | **PASS** | 50 | 1 | 1.4 | 70.9 | 933.2 | — | — | Hepatitis C Deaths - Women (5-Year Averages) | Mean yearly Hepatitis C deaths among women from 2013-2017 |
| `AvHspHcvD` | `HepatitisC_Rates` | other | **PASS** | 30 | 21 | 1.2 | 21 | 914.2 | — | — | Hepatitis C Deaths - Hispanic (5-Year Averages) | Mean yearly Hepatitis C deaths among Hispanic populations from 2013-2017 |
| `FlHcvD` | `HepatitisC_Rates` | integer | **PASS** | 46 | 5 | 14 | 73.5 | 792 | — | — | Hepatitis C Deaths - Women | Hepatitis C deaths among women |
| `HspHcvD` | `HepatitisC_Rates` | integer | **PASS** | 18 | 33 | 11 | 39 | 780 | — | — | Hepatitis C Deaths - Hispanic | Hepatitis C deaths among hispanic populations |
| `AvBlkHcvD` | `HepatitisC_Rates` | other | **PASS** | 39 | 12 | 1.6 | 49 | 367.4 | — | — | Hepatitis C Deaths - Black (5-Year Averages) | Mean yearly Hepatitis C deaths among Black populations from 2013-2017 |
| `BlkHcvD` | `HepatitisC_Rates` | integer | **PASS** | 37 | 14 | 16 | 59 | 330 | — | — | Hepatitis C Deaths - Black | Hepatitis C deaths among Black population |
| `AvO75HcvD` | `HepatitisC_Rates` | other | **PASS** | 26 | 25 | 1.2 | 13.8 | 328 | — | — | Hepatitis C Deaths - Age Over 75  (5-Year Averages | Mean yearly Hepatitis C deaths among people over 75 years of age |
| `O75HcvD` | `HepatitisC_Rates` | integer | **PASS** | 19 | 32 | 10 | 15 | 311 | — | — | Hepatitis C Deaths - Over 75 years old | Hepatitis C deaths among populations over 75 years of age |
| `AvU50HcvD` | `HepatitisC_Rates` | other | **PASS** | 39 | 12 | 1.4 | 19.4 | 230 | — | — | Hepatitis C Deaths - Age Under 50 (5-Year Averages | Mean yearly Hepatitis C deaths among people under 50 years of age from 2013-2017 |
| `AvAsPiHcvD` | `HepatitisC_Rates` | other | **PASS** | 11 | 40 | 1.2 | 6.6 | 176.2 | — | — | Hepatitis C Deaths - Asian & Pacific Islander (201 | Mean yearly Hepatitis C deaths among Asian and Pacific Islanders population from… |
| `U50HcvD` | `HepatitisC_Rates` | integer | **PASS** | 26 | 25 | 10 | 19 | 152 | — | — | Hepatitis C Deaths - Under 50 years old | Hepatitis C deaths in populations under 50 years of age |
| `AsPiHcvD` | `HepatitisC_Rates` | integer | **PASS** | 9 | 42 | 10 | 17 | 137 | — | — | Hepatitis C Deaths - Asian & Pacific Islander | Hepatitis C deaths among Asian and Pacific Islander populations |
| `AmInHcvD` | `HepatitisC_Rates` | integer | **PASS** | 8 | 43 | 11 | 19.5 | 59 | — | — | Hepatitis C Deaths - American Indian | Hepatitis C deaths among American Indian populations |
| `OdMortRt` | `Opioid_Outcomes` | other | **PASS** | 51 | 0 | 8.1 | 21.2 | 57.8 | — | — | Overdose Mortality Rate | Overdose mortality rate |
| `AvAmInHcvD` | `HepatitisC_Rates` | other | **PASS** | 10 | 41 | 2 | 14.2 | 55.6 | — | — | Hepatitis C Deaths - American Indian (5-Year Avera | Mean yearly Hepatitis C deaths among American Indian population from 2013-2017 |
| `AnyGslFr` | `Good_Samaritan_Laws` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Any Good Samaritan Law (fraction of year in 2018) | Fraction of year any type of Good Samaritan Law is effective |
| `AnyNalxFr` | `Naloxone_Policy` | other | **PASS** | 51 | 0 | 0.5 | 1 | 1 | — | — | Naloxone Law allowing distribution through a stand | Fraction of year any type of Naloxone law is effective |
| `AnyPdmpFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 0.5 | 1 | 1 | — | — | Any PDMP (fraction of year in 2017) | Fraction of year that state has any prescription drug monitoring program operati… |
| `AnyPdmphFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 0.5 | 1 | 1 | — | — | Any Horowitz PDMP (fraction of year in 2017) | Fraction of year that state has prescription drug monitoring program enabling le… |
| `ElcPdmpFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 0.5 | 1 | 1 | — | — | Electronic PDMP (fraction of year in 2017) | Fraction of year that state has an electronic PDMP system operating. |
| `GslArrFr` | `Good_Samaritan_Laws` | other | **PASS** | 51 | 0 | 0 | 0 | 1 | — | — | Good Samaritan Law Protecting Arrest (fraction of  | Fraction of year that Good Samaritan Law providing protection from arrest for co… |
| `MdMarijLaw` | `Medical_Marijuana_Laws` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Laws authorizing medical marijuana use  | Dummy variable, indicating whether state has a law authorizing adults to use med… |
| `MedPolProp` | `Medicaid_Policy_Proportion` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Medicaid Expansion Proportion | Proportion of given year for which Medicaid Expansion was implemented / in effec… |
| `MsAcPdmpFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 0 | 0 | 1 | — | — | Must-Access PDMP (fraction of year in 2017) | Fraction of year that state has any legislation requiring Prescribers to access … |
| `NalxPrStFr` | `Naloxone_Policy` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Naloxone Law in Effect (fraction of year in 2017) | Fraction of year state has an effective Naloxone law allowing distribution throu… |
| `NalxPresFr` | `Naloxone_Policy` | other | **PASS** | 51 | 0 | 0 | 0 | 1 | — | — | Naloxone Law allowing pharmacists prescriptive aut | Fraction of year state has an effective Naloxone law allowing pharmacists prescr… |
| `OpPdmpFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Operational PDMP (fraction of year in 2017) | Fraction of year that state has a “modern system” operational and users could ac… |
| `AnyGslDt` | `Good_Samaritan_Laws` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Any Good Samaritan Law (date) | Date (DMY) any type of GoodDate (DMY) any type of Good Samaritan Law is effectiv… |
| `AnyNalxDt` | `Naloxone_Policy` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Any Naloxone Law (date) | Date (MY) any type of Naloxone law effective |
| `AnyPdmpDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Any PDMP start date | Date when PDMP enabling legislation was first enacted for any type of PDMP in ef… |
| `AnyPdmphDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Any Horowitz PDMP start date | Date when PDMP enabling legislation was first enacted for any type of PDMP in ef… |
| `ElcPdmpDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Electronic PDMP start date | Date state began operating an electronic PDMP system. |
| `GslArrDt` | `Good_Samaritan_Laws` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Good Samaritan Law Protecting Arrest (date) | Date (DMY) that Good Samaritan Law providing protection from arrest for controll… |
| `MsAcPdmpDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Must-Access PDMP start date | Date of legislation requiring Prescribers to access PDMP before prescribing as i… |
| `NalxPrStDt` | `Naloxone_Policy` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Naloxone Law allowing distribution through a stand | Date (MY) Naloxone law allowing distribution through a standing or protocol orde… |
| `NalxPresDt` | `Naloxone_Policy` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Naloxone Law allowing pharmacists prescriptive aut | Date (MY) Naloxone law allowing pharmacists prescriptive authority effective |
| `OpPdmpDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Operational PDMP start date | Date when a “modern system” became operational and users could access. Source: H… |

---

### `state-2018`

Audited columns: **118** | FAIL: **6**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `TotWrkE` | `Employment_Trends` | count | **FAIL** | 51 | 0 | 2.91e+05 | 1.959e+06 | 1.831e+07 | — | value > TotTracts on same row: 51 rows; very large max: 1.831e+07 | Count of Working Population | Estimated count of working population |
| `Age15_44` | `Demographic_Characteristics` | percent | **FAIL** | 51 | 0 | 2.286e+05 | 1.726e+06 | 1.648e+07 | 51 | max 1.648e+07 > 100; rows > 100: 51 | % Population: Age 15-44 | Total population between age 15-44 |
| `TotUnits` | `Housing_Variables` | count | **FAIL** | 51 | 0 | 2.75e+05 | 1.974e+06 | 1.408e+07 | — | value > TotTracts on same row: 51 rows; very large max: 1.408e+07 | Total Occupied Housing Units | Count of total occupied housing units |
| `EssnWrkE` | `Employment_Trends` | count | **FAIL** | 51 | 0 | 9.214e+04 | 9.917e+05 | 7.92e+06 | — | value > TotTracts on same row: 51 rows; very large max: 7.92e+06 | Count of Essential Workers | Estimated count of population employed in essential occupations. |
| `OtherE` | `Race_Ethnicity` | count | **FAIL** | 51 | 0 | 2426 | 9.783e+04 | 5.415e+06 | — | value > TotTracts on same row: 51 rows; very large max: 5.415e+06 | Count Other (race) Population | Count of Population with race not mentioned in any of the options above (include… |
| `Ovr65` | `Demographic_Characteristics` | percent | **FAIL** | 51 | 0 | 7.843e+04 | 6.825e+05 | 5.315e+06 | 51 | max 5.315e+06 > 100; rows > 100: 51 | % Population: Age 65+ | Percentage of population between ages of 15 & 24 |
| `MedcdExp` | `Medical_Expenditures` | integer | **WARN** | 51 | 0 | 6.034e+08 | 8.58e+09 | 8.994e+10 | — | very large max: 8.994e+10 | Total Medicaid Spending | Total medicaid spending |
| `StateArea` | `Greenspace_Measures` | other | **PASS** | 51 | 0 | 1.768e+08 | 2e+09 | 5.218e+10 | — | — | State Area | Area (in square meters) of state |
| `TradFedExp` | `Medical_Expenditures` | integer | **WARN** | 51 | 0 | 3.176e+08 | 4.015e+09 | 3.903e+10 | — | very large max: 3.903e+10 | Traditional Medicaid Federal Spending | Traditional medicaid - federal spending |
| `TradSttExp` | `Medical_Expenditures` | integer | **WARN** | 51 | 0 | 2.859e+08 | 2.045e+09 | 3.817e+10 | — | very large max: 3.817e+10 | Traditional Medicaid State Spending | Traditional medicaid - state spending |
| `ExpnFedExp` | `Medical_Expenditures` | integer | **WARN** | 32 | 19 | 1.967e+08 | 1.724e+09 | 1.725e+10 | — | very large max: 1.725e+10 | Expansion Medicaid Federal Spending | Expansion Group - Federal Spending |
| `ExpnSttExp` | `Medical_Expenditures` | integer | **WARN** | 32 | 19 | 1.479e+07 | 1.04e+08 | 1.044e+09 | — | very large max: 1.044e+09 | Expansion Medicaid State Spending | Expansion Group - State Spending |
| `TotPop` | `Demographic_Characteristics` | integer | **WARN** | 51 | 0 | 5.818e+05 | 4.44e+06 | 3.915e+07 | — | very large max: 3.915e+07 | Total Population | Total population |
| `TotPopHh` | `Household_Characteristics` | integer | **WARN** | 51 | 0 | 5.676e+05 | 4.309e+06 | 3.833e+07 | — | very large max: 3.833e+07 | Total Population in Households | Total number of people in households |
| `Ovr16` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 4.59e+05 | 3.543e+06 | 3.111e+07 | — | — | Count persons over 16 years |  |
| `Ovr18` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 4.441e+05 | 3.428e+06 | 3.008e+07 | — | — | Count persons over 18 years |  |
| `Ovr21` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 3.839e+05 | 2.938e+06 | 2.588e+07 | — | — | Count persons over 21 years |  |
| `WhiteE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 2.805e+05 | 3.317e+06 | 2.353e+07 | — | — | Count White Population | Count persons with race identified as white alone. Estimated count in non-decenn… |
| `HisE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 1.168e+04 | 3.524e+05 | 1.522e+07 | — | — | Count Hispanic/Latinx Population | Count persons with ethnicity identified as of Hispanic or Latinx origin. Estimat… |
| `AsianE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 4756 | 1.129e+05 | 5.604e+06 | — | — | Count Asian Population | Count population with race identified as Asian alone. Estimated count in non-dec… |
| `BlackE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 4630 | 3.422e+05 | 3.366e+06 | — | — | Count Black/African American Populationw | Count population with race identified as Black or African American alone. Estima… |
| `TwoRaceE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 1.208e+04 | 1.36e+05 | 1.882e+06 | — | — | Count Population identifying as two or more races | Count persons identifying as two or more races. Estimated count in non-decennial… |
| `TotVetPop` | `Veteran_Population` | integer | **WARN** | 51 | 0 | 2.694e+04 | 2.737e+05 | 1.619e+06 | — | very large max: 1.619e+06 | Total Veteran Population | Total Veteran population |
| `AreaSqMi` | `Alcohol_Outlet_Density` | other | **PASS** | 51 | 0 | 61.14 | 5.365e+04 | 5.71e+05 | — | — | Land Area (Square Miles) | Land area of geography in sq miles |
| `AmIndE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 1993 | 2.485e+04 | 3.096e+05 | — | — | Count Native American/Alaska Native Population | Count population with race identified as Native American or Alaska Native alone.… |
| `PacIsE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 184 | 3004 | 1.534e+05 | — | — | Count Native Hawaiian & Other PI Population | Count population with race identified as Native Hawaiian and Other Pacific Islan… |
| `PciE` | `Economic_Characteristics` | integer | **PASS** | 51 | 0 | 2.343e+04 | 3.108e+04 | 5.332e+04 | — | — | Per Capita Income | Per capita income for individuals in the past 12 months (in 2018 inflation-adjus… |
| `MedInc` | `Economic_Characteristics` | integer | **PASS** | 51 | 0 | 2.372e+04 | 3.014e+04 | 4.644e+04 | — | — | Median Income | Median income for individuals in the past 12 months (in 2018 inflation-adjusted … |
| `TotTracts` | `Access_FQHCs` | tract_total | **PASS** | 51 | 0 | 132 | 1103 | 8058 | — | — | Total Census Tract Count | Total number of census tracts within the state. |
| `AlcTot` | `Alcohol_Outlet_Density` | integer | **PASS** | 51 | 0 | 55 | 445 | 6054 | — | — | Total Alcohol Outlets | Total number of alcohol outlets |
| `UnitDens` | `Housing_Variables` | other | **PASS** | 51 | 0 | 0.55 | 46.11 | 5096 | — | — | Housing Unit Density | Number of housing units per square mile of land area |
| `HcvD` | `HepatitisC_Rates` | integer | **PASS** | 51 | 0 | 23 | 209 | 2391 | — | — | Hepatitis C Deaths | Total Hepatitis C deaths |
| `A50_74HcvD` | `HepatitisC_Rates` | integer | **PASS** | 47 | 4 | 10 | 203 | 2004 | — | — | Hepatitis C Deaths - 50 to 74 years old | Hepatitis C deaths among populations between 50 and 74 years of age |
| `MlHcvD` | `HepatitisC_Rates` | integer | **PASS** | 51 | 0 | 19 | 139 | 1699 | — | — | Hepatitis C Deaths - Men | Hepatitis C deaths among men |
| `WhtHcvD` | `HepatitisC_Rates` | other | **PASS** | 50 | 1 | 15 | 139 | 1176 | — | — | Hepatitis C deaths among White populations |  |
| `HspHcvD` | `HepatitisC_Rates` | integer | **PASS** | 24 | 27 | 0 | 24.5 | 732 | — | — | Hepatitis C Deaths - Hispanic | Hepatitis C deaths among hispanic populations |
| `FlHcvD` | `HepatitisC_Rates` | integer | **PASS** | 46 | 5 | 11 | 67 | 692 | — | — | Hepatitis C Deaths - Women | Hepatitis C deaths among women |
| `BlkHcvD` | `HepatitisC_Rates` | integer | **PASS** | 42 | 9 | 0 | 44 | 298 | — | — | Hepatitis C Deaths - Black | Hepatitis C deaths among Black population |
| `O75HcvD` | `HepatitisC_Rates` | integer | **PASS** | 16 | 35 | 10 | 16 | 255 | — | — | Hepatitis C Deaths - Over 75 years old | Hepatitis C deaths among populations over 75 years of age |
| `ForDqTot` | `Foreclosure_Rate` | other | **PASS** | 51 | 0 | 11.68 | 56.57 | 202 | — | — | Foreclosure & Delinquency Count | Estimated number of mortgages to start foreclosure process or be seriously delin… |
| `U50HcvD` | `HepatitisC_Rates` | integer | **PASS** | 20 | 31 | 10 | 15.5 | 137 | — | — | Hepatitis C Deaths - Under 50 years old | Hepatitis C deaths in populations under 50 years of age |
| `SRatio18` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 87.1 | 94.68 | 110.5 | — | — | Sex ratio among adults aged 18 and older (males pe |  |
| `SRatio` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 90.34 | 97.15 | 109.2 | — | — | Sex ratio for the total population (males per 100  |  |
| `AsHcvD` | `HepatitisC_Rates` | other | **PASS** | 21 | 30 | 0 | 0 | 103 | — | — | Hepatitis C deaths among Asian populations  |  |
| `EngProf` | `Educational_Characteristics` | other | **PASS** | 51 | 0 | 81.94 | 95.41 | 99.26 | — | — | Proportion of the population aged 5+ who speak a l |  |
| `SRatio65` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 69.06 | 80.12 | 98.6 | — | — | Sex ratio among seniors aged 65 and older (males p |  |
| `WhiteP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 25.01 | 77.67 | 94.48 | 0 | — | % White Population | Percentage of population with race identified as white alone |
| `Ovr16P` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 73.04 | 80 | 83.75 | 0 | — | % Population over 16 years |  |
| `Ovr18P` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 69.82 | 77.41 | 82.22 | 0 | — | % Population over 18 years |  |
| `ChildrenP` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 70 | 77 | 82 | 0 | — | Children % | Percentage of population under age 18 |
| `Ovr21P` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 60.43 | 66.43 | 71.77 | 0 | — | % Population over 21 years |  |
| `RentalP` | `Housing_Variables` | percent | **PASS** | 51 | 0 | 27.06 | 33.73 | 58.21 | 0 | — | Rentals % | Percentage of occupied housing units that are rented |
| `EssnWrkP` | `Employment_Trends` | percent | **PASS** | 51 | 0 | 24.96 | 46.4 | 52.91 | 0 | — | Essential Workers % | Percentage of population employed in essential occupations. |
| `FemP` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 47.79 | 50.72 | 52.54 | 0 | — | % Population that is Female |  |
| `MaleP` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 47.46 | 49.28 | 52.21 | 0 | — | % Population that is Male |  |
| `OdMortRt` | `Opioid_Outcomes` | other | **PASS** | 51 | 0 | 6.9 | 21.2 | 51.5 | — | — | Overdose Mortality Rate | Overdose mortality rate |
| `Age15_44P` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 34.94 | 39.31 | 51.19 | 0 | — | % Population: Age 15-44 | Percentage of population below 45 years of age |
| `HisP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 1.5 | 9.22 | 48.54 | 0 | — | % Population with ethnicity identified as of Hispa |  |
| `HispP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 1.5 | 9.22 | 48.54 | 0 | — | % Hispanic/Latinx Population | Percentage of population with ethnicity identified as of Hispanic or Latinx orig… |
| `BlackP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.44 | 7.48 | 46.94 | 0 | — | % Black/African American Populationw | Percentage of population with race identified as Black or African American alone |
| `AmInHcvD` | `HepatitisC_Rates` | integer | **PASS** | 28 | 23 | 0 | 0 | 46 | — | — | Hepatitis C Deaths - American Indian | Hepatitis C deaths among American Indian populations |
| `EduHsP` | `Educational_Characteristics` | percent | **PASS** | 51 | 0 | 17.16 | 28.02 | 40.52 | 0 | — | % Population aged 25 years and over whose highest  |  |
| `AsianP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.76 | 2.76 | 37.75 | 0 | — | % Asian Population | Percentage of population with race identified as Asian alone |
| `MulHcvD` | `HepatitisC_Rates` | other | **PASS** | 25 | 26 | 0 | 0 | 37 | — | — | Hepatitis C deaths among Multiple Race populations |  |
| `LngTermP` | `Housing_Variables` | percent | **PASS** | 51 | 0 | 12.76 | 24.69 | 33.22 | 0 | — | Long-Term Occupancy % | Percentage of population who moved into their current housing more than 20 years… |
| `GradSclP` | `Educational_Characteristics` | percent | **PASS** | 51 | 0 | 7.92 | 10.95 | 33.17 | 0 | — | % Population aged 25 years and over with a graduat |  |
| `NonRelNfhhP` | `Household_Characteristics` | percent | **PASS** | 51 | 0 | 16.52 | 21.6 | 29.84 | 0 | — | % Nonrelatives in Non-family Households | Percent of people living in non-family households that are not related |
| `HghRskP` | `Employment_Trends` | percent | **PASS** | 51 | 0 | 4.46 | 20.61 | 27 | 0 | — | Employed % - High Risk of Injury | Percentage of population employed in following industries: agriculture, forestry… |
| `BachelorsP` | `Educational_Characteristics` | percent | **PASS** | 51 | 0 | 12.23 | 19.39 | 25.2 | 0 | — | % Persons aged 25 years and over with a bachelor’s |  |
| `OtherP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 2.16 | 5.21 | 25.11 | 0 | — | % Other (race) Population | Percentage of Population with race not mentioned in any of the options above (in… |
| `VacantP` | `Housing_Variables` | percent | **PASS** | 51 | 0 | 7.95 | 12.53 | 24.64 | 0 | — | Vacant Housing Units % | Percentage of vacant housing units |
| `TwoRaceP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 1.34 | 2.68 | 24.03 | 0 | — | % Population identifying as two or more races |  |
| `SomeCollegeP` | `Educational_Characteristics` | percent | **PASS** | 51 | 0 | 10.96 | 17.52 | 22.46 | 0 | — | % Population 25 years and over with some college,  |  |
| `PovP` | `Economic_Characteristics` | percent | **PASS** | 51 | 0 | 7.9 | 13.7 | 20.8 | 0 | — | Poverty % | Number of individuals earning below the poverty income threshold as a percentage… |
| `Ovr65P` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 10.52 | 15.64 | 19.73 | 0 | — | % Population: Age 65+ | Percentage of population over 65 |
| `DisbP` | `Population_withDisability` | percent | **PASS** | 51 | 0 | 9.6 | 12.9 | 19.5 | 0 | — | % Population with Disability | Percentage of civilian non institutionalized population with a disability |
| `ForDqP` | `Foreclosure_Rate` | percent | **PASS** | 51 | 0 | 4.08 | 9.29 | 19.26 | 0 | — | Foreclosure & Delinquency % | Estimated percent of mortgages to start foreclosure process or be seriously deli… |
| `HltCrP` | `Employment_Trends` | percent | **PASS** | 51 | 0 | 9 | 14.33 | 17.89 | 0 | — | Employed % - Health Care | Percentage of population employed in health care and social assistance industrie… |
| `EduNoHsP` | `Educational_Characteristics` | percent | **PASS** | 51 | 0 | 6.81 | 9.96 | 17.07 | 0 | — | % Population aged 25 years and over with less than |  |
| `MobileP` | `Housing_Variables` | percent | **PASS** | 51 | 0 | 0.07 | 6.21 | 16.96 | 0 | — | Mobile Homes % | Percentage of total housing units categorized as mobile housing structures |
| `AmIndP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.16 | 0.52 | 14.44 | 0 | — | % Native American/Alaska Native Population | Percentage of population with race identified as Native American or Alaska Nativ… |
| `NhPiHcvD` | `HepatitisC_Rates` | other | **PASS** | 46 | 5 | 0 | 0 | 14 | — | — | Hepatitis C deaths among Native Hawaiian and Pacif |  |
| `RetailP` | `Employment_Trends` | percent | **PASS** | 51 | 0 | 4.68 | 11.57 | 13.3 | 0 | — | Employed % - Retail | Percentage of population employed in retail trade industry |
| `VetP` | `Veteran_Population` | percent | **PASS** | 51 | 0 | 4.73 | 8.43 | 12.6 | 0 | — | % Veteran Population | Percent of population that are veterans |
| `PacIsP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.02 | 0.06 | 10.08 | 0 | — | % Native Hawaiian & Other PI Population | Percentage of population with race identified as Native Hawaiian and Other Pacif… |
| `UnempP` | `Economic_Characteristics` | percent | **PASS** | 51 | 0 | 2.8 | 5.8 | 8.2 | 0 | — | Unemployment % | The number of unemployed individuals as a percentage of the civilian labor force |
| `NonRelFhhP` | `Household_Characteristics` | percent | **PASS** | 51 | 0 | 2.11 | 2.69 | 4.36 | 0 | — | % Nonrelatives in Family Households | Percent of people living in family households that are not related to family |
| `AlcDens` | `Alcohol_Outlet_Density` | other | **PASS** | 51 | 0 | 0 | 0.01 | 2.55 | — | — | Alcohol Outlets Density | Number of alcohol outlets per square mile |
| `AnyNalxFr` | `Naloxone_Policy` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Naloxone Law allowing distribution through a stand | Fraction of year any type of Naloxone law is effective |
| `AnyPdmpFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Any PDMP (fraction of year in 2017) | Fraction of year that state has any prescription drug monitoring program operati… |
| `AnyPdmphFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 1 | 1 | 1 | — | — | Any Horowitz PDMP (fraction of year in 2017) | Fraction of year that state has prescription drug monitoring program enabling le… |
| `ElcPdmpFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Electronic PDMP (fraction of year in 2017) | Fraction of year that state has an electronic PDMP system operating. |
| `MdMarijLaw` | `Medical_Marijuana_Laws` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Laws authorizing medical marijuana use  | Dummy variable, indicating whether state has a law authorizing adults to use med… |
| `MedPolProp` | `Medicaid_Policy_Proportion` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Medicaid Expansion Proportion | Proportion of given year for which Medicaid Expansion was implemented / in effec… |
| `MsAcPdmpFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Must-Access PDMP (fraction of year in 2017) | Fraction of year that state has any legislation requiring Prescribers to access … |
| `NalxPrStFr` | `Naloxone_Policy` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Naloxone Law in Effect (fraction of year in 2017) | Fraction of year state has an effective Naloxone law allowing distribution throu… |
| `NalxPresFr` | `Naloxone_Policy` | other | **PASS** | 51 | 0 | 0 | 0 | 1 | — | — | Naloxone Law allowing pharmacists prescriptive aut | Fraction of year state has an effective Naloxone law allowing pharmacists prescr… |
| `OpPdmpFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Operational PDMP (fraction of year in 2017) | Fraction of year that state has a “modern system” operational and users could ac… |
| `IntrHspWht` | `Residential_Segregation` | other | **PASS** | 51 | 0 | 0.27 | 0.72 | 0.93 | — | — | Segregation: Interaction (Hispanic) | Interaction index for Hispanic and non-Hispanic White residents |
| `IntrAsWht` | `Residential_Segregation` | other | **PASS** | 51 | 0 | 0.22 | 0.69 | 0.92 | — | — | Segregation: Interaction (Asian) | Area (in square meters) of park or green space in a state). |
| `IntrBlkWht` | `Residential_Segregation` | other | **PASS** | 51 | 0 | 0.16 | 0.68 | 0.92 | — | — | Segregation: Interaction (Black) | Interaction index for Black and non-Hispanic White residents |
| `IsoBlk` | `Residential_Segregation` | other | **PASS** | 51 | 0 | 0.01 | 0.07 | 0.71 | — | — | Segregation: Isolation (Black) | Isolation index for Black and non-Hispanic White residents |
| `DsmBlk` | `Residential_Segregation` | other | **PASS** | 51 | 0 | 0.19 | 0.41 | 0.68 | — | — | Segregation: Dissimilarity (Black) | Dissimilarity index for Black and non-Hispanic White residents |
| `DsmAs` | `Residential_Segregation` | other | **PASS** | 51 | 0 | 0.21 | 0.41 | 0.55 | — | — | Segregation: Dissimilarity (Asian) | Dissimilarity index for Asian and non-Hispanic White residents |
| `GiniCoeff` | `Foreclosure_Rate` | other | **PASS** | 51 | 0 | 0.42 | 0.47 | 0.53 | — | — | Income Inequality (Gini Coefficient) | Income Inequality (Gini Coefficient) |
| `IsoHsp` | `Residential_Segregation` | other | **PASS** | 51 | 0 | 0.02 | 0.09 | 0.52 | — | — | Segregation: Isolation (Hispanic) | Isolation index for Hispanic and non-Hispanic White residents |
| `DsmHsp` | `Residential_Segregation` | other | **PASS** | 51 | 0 | 0.12 | 0.31 | 0.47 | — | — | Segregation: Dissimilarity (Hispanic) | Dissimilarity index for Hispanic and non-Hispanic White residents |
| `IsoAs` | `Residential_Segregation` | other | **PASS** | 51 | 0 | 0.01 | 0.03 | 0.36 | — | — | Segregation: Isolation (Asian) | Isolation index for Asian and non-Hispanic White residents |
| `Ndvi` | `Greenspace_Measures` | other | **PASS** | 45 | 6 | 0.05 | 0.17 | 0.27 | — | — | NDVI Average | Average normalized difference vegetation index, a measure of greenness used to d… |
| `AlcPerCap` | `Alcohol_Outlet_Density` | other | **PASS** | 51 | 0 | 0 | 0 | 0 | — | — | Alcohol Outlets per Capita | Number of alcohol outlets per capita |
| `AnyNalxDt` | `Naloxone_Policy` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Any Naloxone Law (date) | Date (MY) any type of Naloxone law effective |
| `AnyPdmpDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Any PDMP start date | Date when PDMP enabling legislation was first enacted for any type of PDMP in ef… |
| `AnyPdmphDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Any Horowitz PDMP start date | Date when PDMP enabling legislation was first enacted for any type of PDMP in ef… |
| `ElcPdmpDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Electronic PDMP start date | Date state began operating an electronic PDMP system. |
| `MsAcPdmpDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Must-Access PDMP start date | Date of legislation requiring Prescribers to access PDMP before prescribing as i… |
| `NalxPrStDt` | `Naloxone_Policy` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Naloxone Law allowing distribution through a stand | Date (MY) Naloxone law allowing distribution through a standing or protocol orde… |
| `NalxPresDt` | `Naloxone_Policy` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Naloxone Law allowing pharmacists prescriptive aut | Date (MY) Naloxone law allowing pharmacists prescriptive authority effective |
| `OpPdmpDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Operational PDMP start date | Date when a “modern system” became operational and users could access. Source: H… |

---

### `state-2019`

Audited columns: **52** | FAIL: **0**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `MedcdExp` | `Medical_Expenditures` | integer | **WARN** | 51 | 0 | 5.937e+08 | 8.598e+09 | 8.874e+10 | — | very large max: 8.874e+10 | Total Medicaid Spending | Total medicaid spending |
| `HlthExp` | `Public_Expenditures` | integer | **WARN** | 51 | 0 | 6.876e+05 | 8.158e+06 | 1.371e+08 | — | very large max: 1.371e+08 | Public health expenditures | Total expenditures on public health and hospitals |
| `WlfrExp` | `Public_Expenditures` | integer | **WARN** | 51 | 0 | 4.752e+05 | 7.175e+06 | 1.238e+08 | — | very large max: 1.238e+08 | Public welfare expenditures | Total expenditures on public welfare programs |
| `CrrctExp` | `Public_Expenditures` | integer | **WARN** | 51 | 0 | 6.399e+05 | 5.474e+06 | 9.199e+07 | — | very large max: 9.199e+07 | Corrections expenditures | Total expenditures on corrections system and operations |
| `PlcFyrExp` | `Public_Expenditures` | integer | **WARN** | 51 | 0 | 2.921e+05 | 1.966e+06 | 3.058e+07 | — | very large max: 3.058e+07 | Police & fire expenditures | Total expenditures on police and fire protection |
| `RxCtTmDr` | `Access_Pharmacies` | tract_count | **PASS** | 51 | 0 | 113 | 1086 | 7971 | — | — | Tracts with Pharmacy (30-min drive) | Number of tracts with pharmacy within a 30-min driving range |
| `HcvD` | `HepatitisC_Rates` | integer | **PASS** | 51 | 0 | 23 | 192 | 2114 | — | — | Hepatitis C Deaths | Total Hepatitis C deaths |
| `A50_74HcvD` | `HepatitisC_Rates` | integer | **PASS** | 47 | 4 | 10 | 176 | 1741 | — | — | Hepatitis C Deaths - 50 to 74 years old | Hepatitis C deaths among populations between 50 and 74 years of age |
| `MlHcvD` | `HepatitisC_Rates` | integer | **PASS** | 51 | 0 | 16 | 136 | 1503 | — | — | Hepatitis C Deaths - Men | Hepatitis C deaths among men |
| `WhtHcvD` | `HepatitisC_Rates` | other | **PASS** | 50 | 1 | 14 | 122 | 994 | — | — | Hepatitis C deaths among White populations |  |
| `HspHcvD` | `HepatitisC_Rates` | integer | **PASS** | 23 | 28 | 0 | 24 | 629 | — | — | Hepatitis C Deaths - Hispanic | Hepatitis C deaths among hispanic populations |
| `FlHcvD` | `HepatitisC_Rates` | integer | **PASS** | 44 | 7 | 10 | 59.5 | 611 | — | — | Hepatitis C Deaths - Women | Hepatitis C deaths among women |
| `BlkHcvD` | `HepatitisC_Rates` | integer | **PASS** | 43 | 8 | 0 | 35 | 276 | — | — | Hepatitis C Deaths - Black | Hepatitis C deaths among Black population |
| `O75HcvD` | `HepatitisC_Rates` | integer | **PASS** | 16 | 35 | 10 | 17 | 256 | — | — | Hepatitis C Deaths - Over 75 years old | Hepatitis C deaths among populations over 75 years of age |
| `AsHcvD` | `HepatitisC_Rates` | other | **PASS** | 19 | 32 | 0 | 0 | 109 | — | — | Hepatitis C deaths among Asian populations  |  |
| `U50HcvD` | `HepatitisC_Rates` | integer | **PASS** | 15 | 36 | 10 | 23 | 104 | — | — | Hepatitis C Deaths - Under 50 years old | Hepatitis C deaths in populations under 50 years of age |
| `RxAvTmDr` | `Access_Pharmacies` | time_minutes | **PASS** | 51 | 0 | 1.3 | 5.97 | 76.08 | — | — | Avg. Driving Time (min) to nearest Pharmacy  | Average driving time (minutes) across tracts in state to nearest pharmacy. |
| `OdMortRt` | `Opioid_Outcomes` | other | **PASS** | 51 | 0 | 8.7 | 21.1 | 52.8 | — | — | Overdose Mortality Rate | Overdose mortality rate |
| `AmInHcvD` | `HepatitisC_Rates` | integer | **PASS** | 25 | 26 | 0 | 0 | 42 | — | — | Hepatitis C Deaths - American Indian | Hepatitis C deaths among American Indian populations |
| `MulHcvD` | `HepatitisC_Rates` | other | **PASS** | 26 | 25 | 0 | 0 | 30 | — | — | Hepatitis C deaths among Multiple Race populations |  |
| `NoIntP` | `Internet_Access` | percent | **PASS** | 51 | 0 | 7.73 | 13.9 | 24.44 | 0 | — | Households without Internet Access % | Percentage of Households without Internet access |
| `AnyGslFr` | `Good_Samaritan_Laws` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Any Good Samaritan Law (fraction of year in 2018) | Fraction of year any type of Good Samaritan Law is effective |
| `AnyNalxFr` | `Naloxone_Policy` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Naloxone Law allowing distribution through a stand | Fraction of year any type of Naloxone law is effective |
| `AnyPdmpFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Any PDMP (fraction of year in 2017) | Fraction of year that state has any prescription drug monitoring program operati… |
| `AnyPdmphFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 1 | 1 | 1 | — | — | Any Horowitz PDMP (fraction of year in 2017) | Fraction of year that state has prescription drug monitoring program enabling le… |
| `ElcPdmpFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Electronic PDMP (fraction of year in 2017) | Fraction of year that state has an electronic PDMP system operating. |
| `ExpSsp` | `Syringe_Policy` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Syringe Service Program (SSP) Authorization Laws | Dummy variable indicating whether the state has law that explicitly authorizes S… |
| `GslArrFr` | `Good_Samaritan_Laws` | other | **PASS** | 51 | 0 | 0 | 0.28 | 1 | — | — | Good Samaritan Law Protecting Arrest (fraction of  | Fraction of year that Good Samaritan Law providing protection from arrest for co… |
| `MdMarijLaw` | `Medical_Marijuana_Laws` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Laws authorizing medical marijuana use  | Dummy variable, indicating whether state has a law authorizing adults to use med… |
| `MedPolP5Yr` | `Medicaid_Policy_Proportion` | other | **PASS** | 51 | 0 | 0 | 0.96 | 1 | — | — | Five-Year Medicaid Expansion Proportion | Proportion of the five-year period (ending in given year) for which Medicaid Exp… |
| `MedPolProp` | `Medicaid_Policy_Proportion` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Medicaid Expansion Proportion | Proportion of given year for which Medicaid Expansion was implemented / in effec… |
| `MsAcPdmpFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Must-Access PDMP (fraction of year in 2017) | Fraction of year that state has any legislation requiring Prescribers to access … |
| `NalxPrStFr` | `Naloxone_Policy` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Naloxone Law in Effect (fraction of year in 2017) | Fraction of year state has an effective Naloxone law allowing distribution throu… |
| `NalxPresFr` | `Naloxone_Policy` | other | **PASS** | 51 | 0 | 0 | 0 | 1 | — | — | Naloxone Law allowing pharmacists prescriptive aut | Fraction of year state has an effective Naloxone law allowing pharmacists prescr… |
| `NoLwRmUnc` | `Syringe_Policy` | other | **PASS** | 51 | 0 | 0 | 0 | 1 | — | — | Laws removing barriers to SSPs | Dummy variable indicating whether the state has no law removing barriers or unce… |
| `NoPrphLw` | `Syringe_Policy` | other | **PASS** | 51 | 0 | 0 | 0 | 1 | — | — | Drug Paraphernalia Laws | Dummy variable indicating whether the state has no state drug paraphernalia law … |
| `NtPrFrDsSy` | `Syringe_Policy` | other | **PASS** | 51 | 0 | 0 | 0 | 1 | — | — | Distribution of Syringes Laws | Dummy variable indicating whether the state law does not prohibit free distribut… |
| `OpPdmpFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Operational PDMP (fraction of year in 2017) | Fraction of year that state has a “modern system” operational and users could ac… |
| `PrExcInj` | `Syringe_Policy` | other | **PASS** | 51 | 0 | 0 | 0 | 1 | — | — | Paraphernalia exludes objects used for injecting d | Dummy variable indicating whether the paraphernalia definition in the state law … |
| `PrNtRefInj` | `Syringe_Policy` | other | **PASS** | 51 | 0 | 0 | 0 | 1 | — | — | Paraphernalia does not refer to objects used for i | Dummy variable indicating whether the paraphernalia definition in the state law … |
| `RxTmDrP` | `Access_Pharmacies` | percent | **WARN** | 51 | 0 | 0.77 | 0.97 | 1 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | % tracts with Pharmacy (30-min drive) | Percent of tracts with pharmacy within a 30-min driving range |
| `AnyGslDt` | `Good_Samaritan_Laws` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Any Good Samaritan Law (date) | Date (DMY) any type of GoodDate (DMY) any type of Good Samaritan Law is effectiv… |
| `AnyNalxDt` | `Naloxone_Policy` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Any Naloxone Law (date) | Date (MY) any type of Naloxone law effective |
| `AnyPdmpDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Any PDMP start date | Date when PDMP enabling legislation was first enacted for any type of PDMP in ef… |
| `AnyPdmphDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Any Horowitz PDMP start date | Date when PDMP enabling legislation was first enacted for any type of PDMP in ef… |
| `ElcPdmpDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Electronic PDMP start date | Date state began operating an electronic PDMP system. |
| `GslArrDt` | `Good_Samaritan_Laws` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Good Samaritan Law Protecting Arrest (date) | Date (DMY) that Good Samaritan Law providing protection from arrest for controll… |
| `MsAcPdmpDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Must-Access PDMP start date | Date of legislation requiring Prescribers to access PDMP before prescribing as i… |
| `NalxPrStDt` | `Naloxone_Policy` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Naloxone Law allowing distribution through a stand | Date (MY) Naloxone law allowing distribution through a standing or protocol orde… |
| `NalxPresDt` | `Naloxone_Policy` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Naloxone Law allowing pharmacists prescriptive aut | Date (MY) Naloxone law allowing pharmacists prescriptive authority effective |
| `NhPiHcvD` | `HepatitisC_Rates` | other | **PASS** | 43 | 8 | 0 | 0 | 0 | — | — | Hepatitis C deaths among Native Hawaiian and Pacif |  |
| `OpPdmpDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Operational PDMP start date | Date when a “modern system” became operational and users could access. Source: H… |

---

### `state-2020`

Audited columns: **64** | FAIL: **0**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `WlfrExp` | `Public_Expenditures` | integer | **WARN** | 51 | 0 | 1.882e+06 | 1.79e+07 | 2.826e+08 | — | very large max: 2.826e+08 | Public welfare expenditures | Total expenditures on public welfare programs |
| `CrrctExp` | `Public_Expenditures` | integer | **WARN** | 51 | 0 | 6.407e+05 | 5.804e+06 | 9.892e+07 | — | very large max: 9.892e+07 | Corrections expenditures | Total expenditures on corrections system and operations |
| `HlthExp` | `Public_Expenditures` | integer | **WARN** | 51 | 0 | 2.24e+05 | 4.031e+06 | 6.606e+07 | — | very large max: 6.606e+07 | Public health expenditures | Total expenditures on public health and hospitals |
| `PlcFyrExp` | `Public_Expenditures` | integer | **WARN** | 51 | 0 | 3.006e+05 | 2.077e+06 | 3.243e+07 | — | very large max: 3.243e+07 | Police & fire expenditures | Total expenditures on police and fire protection |
| `CntBupT` | `Access_MOUDs` | integer | **PASS** | 51 | 0 | 0 | 1004 | 7918 | — | — | Tracts with Buprenorphine Provider (30-min driving | Number of tracts with buprenorphine provider within a 30-min driving range |
| `FqhcCtTmDr` | `Access_FQHCs` | tract_count | **PASS** | 51 | 0 | 68 | 868 | 7881 | — | — | Count of Tracts within 30-min drive of Federally Q | Number of tracts with Federally Qualified Health Center within a 30-min driving … |
| `SutpCtTmDr` | `Access_SubstanceUseTreatment` | tract_count | **PASS** | 51 | 0 | 107 | 956 | 7866 | — | — | Tracts with Substance Use Treatment (SUT) program  | Number of tracts with Substance Use Treatment within a 30-min driving range. |
| `HospCtTmDr` | `Access_Hospitals` | tract_count | **PASS** | 51 | 0 | 107 | 987 | 7835 | — | — | Tracts with Hospital (30-min drive) | Number of tracts with hospital within a 30-min driving range |
| `MhCtTmDr` | `Access_Mental_Health` | tract_count | **PASS** | 51 | 0 | 99 | 987 | 7779 | — | — | Tracts with Mental Health Provider (30-min drive) | Number of tracts with a mental health provider within a 30-min driving range. |
| `CntNaltT` | `Access_MOUDs` | integer | **PASS** | 51 | 0 | 0 | 818 | 7648 | — | — | Tracts with Naltrexone Provider (30-min driving) | Number of tracts within 30 -min of naltrexone driving range |
| `CntMetT` | `Access_MOUDs` | integer | **PASS** | 51 | 0 | 0 | 666 | 7251 | — | — | Tracts with Methadone Provider (30-min driving) | Number of tracts with methadone provider within a 30-min driving range |
| `HcvD` | `HepatitisC_Rates` | integer | **PASS** | 51 | 0 | 20 | 202 | 2209 | — | — | Hepatitis C Deaths | Total Hepatitis C deaths |
| `A50_74HcvD` | `HepatitisC_Rates` | integer | **PASS** | 46 | 5 | 12 | 182 | 1787 | — | — | Hepatitis C Deaths - 50 to 74 years old | Hepatitis C deaths among populations between 50 and 74 years of age |
| `MlHcvD` | `HepatitisC_Rates` | integer | **PASS** | 51 | 0 | 16 | 139 | 1556 | — | — | Hepatitis C Deaths - Men | Hepatitis C deaths among men |
| `WhtHcvD` | `HepatitisC_Rates` | other | **PASS** | 50 | 1 | 17 | 139.5 | 1080 | — | — | Hepatitis C deaths among White populations |  |
| `HspHcvD` | `HepatitisC_Rates` | integer | **PASS** | 27 | 24 | 0 | 20 | 670 | — | — | Hepatitis C Deaths - Hispanic | Hepatitis C deaths among hispanic populations |
| `FlHcvD` | `HepatitisC_Rates` | integer | **PASS** | 47 | 4 | 10 | 67 | 653 | — | — | Hepatitis C Deaths - Women | Hepatitis C deaths among women |
| `O75HcvD` | `HepatitisC_Rates` | integer | **PASS** | 23 | 28 | 0 | 17 | 291 | — | — | Hepatitis C Deaths - Over 75 years old | Hepatitis C deaths among populations over 75 years of age |
| `BlkHcvD` | `HepatitisC_Rates` | integer | **PASS** | 40 | 11 | 0 | 43 | 261 | — | — | Hepatitis C Deaths - Black | Hepatitis C deaths among Black population |
| `AvMetTime` | `Access_MOUDs` | time_minutes | **PASS** | 49 | 2 | 6.21 | 28.8 | 130.1 | — | — | Driving Time to Methadone Provider (driving time a | Average driving time (minutes) across tracts in state to nearest methadone provi… |
| `AsHcvD` | `HepatitisC_Rates` | other | **PASS** | 25 | 26 | 0 | 0 | 123 | — | — | Hepatitis C deaths among Asian populations  |  |
| `U50HcvD` | `HepatitisC_Rates` | integer | **PASS** | 19 | 32 | 0 | 15 | 108 | — | — | Hepatitis C Deaths - Under 50 years old | Hepatitis C deaths in populations under 50 years of age |
| `OdMortRt` | `Opioid_Outcomes` | other | **PASS** | 51 | 0 | 10.3 | 27.7 | 81.4 | — | — | Overdose Mortality Rate | Overdose mortality rate |
| `OpRxRt` | `Opioid_Outcomes` | other | **PASS** | 51 | 0 | 27.3 | 43.1 | 80.4 | — | — | Opioid Prescription Rate | Opioid prescription rate |
| `SutpAvTmDr` | `Access_SubstanceUseTreatment` | time_minutes | **PASS** | 51 | 0 | 2.7 | 12.6 | 73.34 | — | — | Driving Time (min) to nearest Substance Use Treatm | Average driving time (minutes) across tracts in state to nearest Substance Use T… |
| `HospAvTmDr` | `Access_Hospitals` | time_minutes | **PASS** | 51 | 0 | 4.08 | 12.91 | 72.47 | — | — | Avg. Driving Time to nearest Hospital | Average driving time (minutes) across tracts in state to nearest hospital. |
| `AmInHcvD` | `HepatitisC_Rates` | integer | **PASS** | 21 | 30 | 0 | 0 | 68 | — | — | Hepatitis C Deaths - American Indian | Hepatitis C deaths among American Indian populations |
| `AvNaltTime` | `Access_MOUDs` | time_minutes | **PASS** | 49 | 2 | 5.16 | 15.86 | 56.4 | — | — | Driving Time to Naltrexone Provider (driving time  | Average driving time (minutes) across tracts in state to nearest naltrexone prov… |
| `OdMortRtAv` | `Opioid_Outcomes` | other | **PASS** | 51 | 0 | 10.26 | 19.26 | 51.12 | — | — | Overdose Mortality Rate Average (2016-2020) | Average overdose mortality rate from 2016-2020 |
| `MhAvTmDr` | `Access_Mental_Health` | time_minutes | **PASS** | 51 | 0 | 6.78 | 12.88 | 48.22 | — | — | Driving Time (min) to nearest Mental Health Provid | Average driving time (minutes) across tracts in state to nearest mental health p… |
| `FqhcAvTmDr` | `Access_FQHCs` | time_minutes | **PASS** | 51 | 0 | 2.17 | 13.69 | 47.57 | — | — | Average driving time to nearest Federally Qualifie | Average driving time (minutes) across tracts in state to nearest Federally Quali… |
| `AvBupTime` | `Access_MOUDs` | time_minutes | **PASS** | 49 | 2 | 1.53 | 9.98 | 36.97 | — | — | Driving Time to Buprenorphine Provider (driving ti | Average driving time (minutes) across tracts in state to nearest buprenorphine p… |
| `MulHcvD` | `HepatitisC_Rates` | other | **PASS** | 28 | 23 | 0 | 0 | 29 | — | — | Hepatitis C deaths among Multiple Race populations |  |
| `PrMsuseP` | `Opioid_Outcomes` | percent | **PASS** | 51 | 0 | 2.79 | 3.43 | 4.46 | 0 | — | % Self-Report Misuse of Prescription Pain Medicati | Percent of persons who self-report misusing prescription pain relief medication … |
| `AnyGslFr` | `Good_Samaritan_Laws` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Any Good Samaritan Law (fraction of year in 2018) | Fraction of year any type of Good Samaritan Law is effective |
| `AnyNalxFr` | `Naloxone_Policy` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Naloxone Law allowing distribution through a stand | Fraction of year any type of Naloxone law is effective |
| `AnyPdmpFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Any PDMP (fraction of year in 2017) | Fraction of year that state has any prescription drug monitoring program operati… |
| `AnyPdmphFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 1 | 1 | 1 | — | — | Any Horowitz PDMP (fraction of year in 2017) | Fraction of year that state has prescription drug monitoring program enabling le… |
| `ElcPdmpFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Electronic PDMP (fraction of year in 2017) | Fraction of year that state has an electronic PDMP system operating. |
| `FqhcTmDrP` | `Access_FQHCs` | percent | **WARN** | 51 | 0 | 0.51 | 0.91 | 1 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | % Tracts within 30-min drive of Federally Qualifie | Percent of tracts with Federally Qualified Health Center within a 30-min driving… |
| `GslArrFr` | `Good_Samaritan_Laws` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Good Samaritan Law Protecting Arrest (fraction of  | Fraction of year that Good Samaritan Law providing protection from arrest for co… |
| `HospTmDrP` | `Access_Hospitals` | percent | **WARN** | 51 | 0 | 0.73 | 0.93 | 1 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | % Tracts within 30-min Drive of Hospital | Percent of tracts with hospital within a 30-mini driving range |
| `MdMarijLaw` | `Medical_Marijuana_Laws` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Laws authorizing medical marijuana use  | Dummy variable, indicating whether state has a law authorizing adults to use med… |
| `MedPolProp` | `Medicaid_Policy_Proportion` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Medicaid Expansion Proportion | Proportion of given year for which Medicaid Expansion was implemented / in effec… |
| `MhTmDrP` | `Access_Mental_Health` | percent | **WARN** | 51 | 0 | 0.48 | 0.9 | 1 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | % Tracts with Mental Health Provider (30-min drive | Percent of tracts with a mental health provider within a 30-min driving range. |
| `MsAcPdmpFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Must-Access PDMP (fraction of year in 2017) | Fraction of year that state has any legislation requiring Prescribers to access … |
| `NalxPrStFr` | `Naloxone_Policy` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Naloxone Law in Effect (fraction of year in 2017) | Fraction of year state has an effective Naloxone law allowing distribution throu… |
| `NalxPresFr` | `Naloxone_Policy` | other | **PASS** | 51 | 0 | 0 | 0 | 1 | — | — | Naloxone Law allowing pharmacists prescriptive aut | Fraction of year state has an effective Naloxone law allowing pharmacists prescr… |
| `OpPdmpFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Operational PDMP (fraction of year in 2017) | Fraction of year that state has a “modern system” operational and users could ac… |
| `PctBupT` | `Access_MOUDs` | percent | **WARN** | 51 | 0 | 0 | 0.92 | 1 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | % Tracts within 30-min Drive of Buprenorphine Prov | Percent of tracts with buprenorphine provider within a 30-min driving range |
| `PctMetT` | `Access_MOUDs` | percent | **WARN** | 51 | 0 | 0 | 0.6 | 1 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | % Tracts within 30-min Drive of Methadone Provider | Percent of tracts with methadone provider within a 30-min driving range |
| `PctNaltT` | `Access_MOUDs` | percent | **WARN** | 51 | 0 | 0 | 0.84 | 1 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | % Tracts within 30-min Drive of Naltrexone Provide | Percent of tracts with naltrexone provider within a 30-min driving range |
| `SutpTmDrP` | `Access_SubstanceUseTreatment` | percent | **WARN** | 51 | 0 | 0.59 | 0.91 | 1 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | % tracts with Substance Use Treatment program (30- | Percent of tracts with Substance Use Treatment program within a 30-minute drivin… |
| `AnyGslDt` | `Good_Samaritan_Laws` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Any Good Samaritan Law (date) | Date (DMY) any type of GoodDate (DMY) any type of Good Samaritan Law is effectiv… |
| `AnyNalxDt` | `Naloxone_Policy` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Any Naloxone Law (date) | Date (MY) any type of Naloxone law effective |
| `AnyPdmpDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Any PDMP start date | Date when PDMP enabling legislation was first enacted for any type of PDMP in ef… |
| `AnyPdmphDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Any Horowitz PDMP start date | Date when PDMP enabling legislation was first enacted for any type of PDMP in ef… |
| `ElcPdmpDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Electronic PDMP start date | Date state began operating an electronic PDMP system. |
| `GslArrDt` | `Good_Samaritan_Laws` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Good Samaritan Law Protecting Arrest (date) | Date (DMY) that Good Samaritan Law providing protection from arrest for controll… |
| `MsAcPdmpDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Must-Access PDMP start date | Date of legislation requiring Prescribers to access PDMP before prescribing as i… |
| `NalxPrStDt` | `Naloxone_Policy` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Naloxone Law allowing distribution through a stand | Date (MY) Naloxone law allowing distribution through a standing or protocol orde… |
| `NalxPresDt` | `Naloxone_Policy` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Naloxone Law allowing pharmacists prescriptive aut | Date (MY) Naloxone law allowing pharmacists prescriptive authority effective |
| `NhPiHcvD` | `HepatitisC_Rates` | other | **PASS** | 44 | 7 | 0 | 0 | 0 | — | — | Hepatitis C deaths among Native Hawaiian and Pacif |  |
| `OpPdmpDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Operational PDMP start date | Date when a “modern system” became operational and users could access. Source: H… |

---

### `state-2021`

Audited columns: **43** | FAIL: **0**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `WlfrExp` | `Public_Expenditures` | integer | **WARN** | 51 | 0 | 1.971e+06 | 1.835e+07 | 3.124e+08 | — | very large max: 3.124e+08 | Public welfare expenditures | Total expenditures on public welfare programs |
| `CrrctExp` | `Public_Expenditures` | integer | **WARN** | 51 | 0 | 7.294e+05 | 6.292e+06 | 1.084e+08 | — | very large max: 1.084e+08 | Corrections expenditures | Total expenditures on corrections system and operations |
| `HlthExp` | `Public_Expenditures` | integer | **WARN** | 51 | 0 | 2.933e+05 | 4.163e+06 | 7.215e+07 | — | very large max: 7.215e+07 | Public health expenditures | Total expenditures on public health and hospitals |
| `PlcFyrExp` | `Public_Expenditures` | integer | **WARN** | 51 | 0 | 3.037e+05 | 2.111e+06 | 3.63e+07 | — | very large max: 3.63e+07 | Police & fire expenditures | Total expenditures on police and fire protection |
| `OtpCtTmDr` | `Access_MOUDs` | tract_count | **PASS** | 51 | 0 | 0 | 668 | 7448 | — | — | Tracts with Opioid Treatment Program (OTP) (30-min | Number of tracts within 30-min of opioid treatment program driving range |
| `HcvD` | `HepatitisC_Rates` | integer | **PASS** | 51 | 0 | 22 | 183 | 1972 | — | — | Hepatitis C Deaths | Total Hepatitis C deaths |
| `A50_74HcvD` | `HepatitisC_Rates` | integer | **PASS** | 48 | 3 | 10 | 149 | 1575 | — | — | Hepatitis C Deaths - 50 to 74 years old | Hepatitis C deaths among populations between 50 and 74 years of age |
| `MlHcvD` | `HepatitisC_Rates` | integer | **PASS** | 51 | 0 | 11 | 131 | 1403 | — | — | Hepatitis C Deaths - Men | Hepatitis C deaths among men |
| `WhtHcvD` | `HepatitisC_Rates` | other | **PASS** | 50 | 1 | 14 | 119.5 | 880 | — | — | Hepatitis C deaths among White populations |  |
| `HspHcvD` | `HepatitisC_Rates` | integer | **PASS** | 25 | 26 | 0 | 20 | 661 | — | — | Hepatitis C Deaths - Hispanic | Hepatitis C deaths among hispanic populations |
| `FlHcvD` | `HepatitisC_Rates` | integer | **PASS** | 47 | 4 | 10 | 59 | 569 | — | — | Hepatitis C Deaths - Women | Hepatitis C deaths among women |
| `O75HcvD` | `HepatitisC_Rates` | integer | **PASS** | 22 | 29 | 0 | 17 | 270 | — | — | Hepatitis C Deaths - Over 75 years old | Hepatitis C deaths among populations over 75 years of age |
| `BlkHcvD` | `HepatitisC_Rates` | integer | **PASS** | 41 | 10 | 0 | 41 | 244 | — | — | Hepatitis C Deaths - Black | Hepatitis C deaths among Black population |
| `U50HcvD` | `HepatitisC_Rates` | integer | **PASS** | 21 | 30 | 0 | 20 | 113 | — | — | Hepatitis C Deaths - Under 50 years old | Hepatitis C deaths in populations under 50 years of age |
| `AsHcvD` | `HepatitisC_Rates` | other | **PASS** | 17 | 34 | 0 | 0 | 106 | — | — | Hepatitis C deaths among Asian populations  |  |
| `OtpAvTmDr` | `Access_MOUDs` | time_minutes | **PASS** | 51 | 0 | 5.62 | 25.76 | 86.42 | — | — | Driving Time (min) to nearest Opioid Treatment Pro | Average driving time (minutes) across tracts to nearest opioid treatment program… |
| `AmInHcvD` | `HepatitisC_Rates` | integer | **PASS** | 23 | 28 | 0 | 0 | 79 | — | — | Hepatitis C Deaths - American Indian | Hepatitis C deaths among American Indian populations |
| `OdMortRt` | `Opioid_Outcomes` | other | **PASS** | 51 | 0 | 10.4 | 32.2 | 75.2 | — | — | Overdose Mortality Rate | Overdose mortality rate |
| `MulHcvD` | `HepatitisC_Rates` | other | **PASS** | 21 | 30 | 0 | 0 | 35 | — | — | Hepatitis C deaths among Multiple Race populations |  |
| `AnyGslFr` | `Good_Samaritan_Laws` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Any Good Samaritan Law (fraction of year in 2018) | Fraction of year any type of Good Samaritan Law is effective |
| `AnyNalxFr` | `Naloxone_Policy` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Naloxone Law allowing distribution through a stand | Fraction of year any type of Naloxone law is effective |
| `AnyPdmpFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 0.35 | 1 | 1 | — | — | Any PDMP (fraction of year in 2017) | Fraction of year that state has any prescription drug monitoring program operati… |
| `AnyPdmphFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 1 | 1 | 1 | — | — | Any Horowitz PDMP (fraction of year in 2017) | Fraction of year that state has prescription drug monitoring program enabling le… |
| `ElcPdmpFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Electronic PDMP (fraction of year in 2017) | Fraction of year that state has an electronic PDMP system operating. |
| `GslArrFr` | `Good_Samaritan_Laws` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Good Samaritan Law Protecting Arrest (fraction of  | Fraction of year that Good Samaritan Law providing protection from arrest for co… |
| `MdMarijLaw` | `Medical_Marijuana_Laws` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Laws authorizing medical marijuana use  | Dummy variable, indicating whether state has a law authorizing adults to use med… |
| `MedPolProp` | `Medicaid_Policy_Proportion` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Medicaid Expansion Proportion | Proportion of given year for which Medicaid Expansion was implemented / in effec… |
| `MsAcPdmpFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Must-Access PDMP (fraction of year in 2017) | Fraction of year that state has any legislation requiring Prescribers to access … |
| `NalxPrStFr` | `Naloxone_Policy` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Naloxone Law in Effect (fraction of year in 2017) | Fraction of year state has an effective Naloxone law allowing distribution throu… |
| `NalxPresFr` | `Naloxone_Policy` | other | **PASS** | 51 | 0 | 0 | 0 | 1 | — | — | Naloxone Law allowing pharmacists prescriptive aut | Fraction of year state has an effective Naloxone law allowing pharmacists prescr… |
| `OpPdmpFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Operational PDMP (fraction of year in 2017) | Fraction of year that state has a “modern system” operational and users could ac… |
| `OtpTmDrP` | `Access_MOUDs` | percent | **WARN** | 51 | 0 | 0 | 0.66 | 1 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | % Tracts with Opioid Treatment Program (OTP) (30-m | Percent of tracts within a 30-minute drive time of an opioid treatment program. |
| `AnyGslDt` | `Good_Samaritan_Laws` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Any Good Samaritan Law (date) | Date (DMY) any type of GoodDate (DMY) any type of Good Samaritan Law is effectiv… |
| `AnyNalxDt` | `Naloxone_Policy` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Any Naloxone Law (date) | Date (MY) any type of Naloxone law effective |
| `AnyPdmpDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Any PDMP start date | Date when PDMP enabling legislation was first enacted for any type of PDMP in ef… |
| `AnyPdmphDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Any Horowitz PDMP start date | Date when PDMP enabling legislation was first enacted for any type of PDMP in ef… |
| `ElcPdmpDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Electronic PDMP start date | Date state began operating an electronic PDMP system. |
| `GslArrDt` | `Good_Samaritan_Laws` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Good Samaritan Law Protecting Arrest (date) | Date (DMY) that Good Samaritan Law providing protection from arrest for controll… |
| `MsAcPdmpDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Must-Access PDMP start date | Date of legislation requiring Prescribers to access PDMP before prescribing as i… |
| `NalxPrStDt` | `Naloxone_Policy` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Naloxone Law allowing distribution through a stand | Date (MY) Naloxone law allowing distribution through a standing or protocol orde… |
| `NalxPresDt` | `Naloxone_Policy` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Naloxone Law allowing pharmacists prescriptive aut | Date (MY) Naloxone law allowing pharmacists prescriptive authority effective |
| `NhPiHcvD` | `HepatitisC_Rates` | other | **PASS** | 40 | 11 | 0 | 0 | 0 | — | — | Hepatitis C deaths among Native Hawaiian and Pacif |  |
| `OpPdmpDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Operational PDMP start date | Date when a “modern system” became operational and users could access. Source: H… |

---

### `state-2022`

Audited columns: **62** | FAIL: **1**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `AvFlHcvD` | `HepatitisC_Rates` | other | **FAIL** | 48 | 3 | -5 | 62.5 | 605 | — | negative values: 1 | Hepatitis C Deaths - Women (5-Year Averages) | Mean yearly Hepatitis C deaths among women from 2013-2017 |
| `ParkArea` | `Greenspace_Measures` | other | **PASS** | 51 | 0 | 2.555e+07 | 9.083e+09 | 4.69e+11 | — | — | Park Area | Area (in square meters) of park or green space in a state). |
| `WlfrExp` | `Public_Expenditures` | integer | **WARN** | 51 | 0 | 1.153e+06 | 1.02e+07 | 1.672e+08 | — | very large max: 1.672e+08 | Public welfare expenditures | Total expenditures on public welfare programs |
| `CrrctExp` | `Public_Expenditures` | integer | **WARN** | 51 | 0 | 7.838e+05 | 6.991e+06 | 1.128e+08 | — | very large max: 1.128e+08 | Corrections expenditures | Total expenditures on corrections system and operations |
| `HlthExp` | `Public_Expenditures` | integer | **WARN** | 51 | 0 | 3.167e+05 | 4.693e+06 | 7.693e+07 | — | very large max: 7.693e+07 | Public health expenditures | Total expenditures on public health and hospitals |
| `PlcFyrExp` | `Public_Expenditures` | integer | **WARN** | 51 | 0 | 2.986e+05 | 2.303e+06 | 3.551e+07 | — | very large max: 3.551e+07 | Police & fire expenditures | Total expenditures on police and fire protection |
| `TtlJlAdm` | `Jail_Incarceration_Rates` | other | **PASS** | 51 | 0 | 479 | 1.271e+05 | 8.512e+05 | — | — | Total Jail Admissions Count, ASJ/COJ Data | Total Jail Admissions Count, ASJ/COJ Data |
| `TtlPrPp` | `Prison_Incarceration_Rates` | integer | **PASS** | 51 | 0 | 814 | 1.377e+04 | 1.396e+05 | — | — | Total Prison Population Count | Total Prison Population Count |
| `TtlJlPp` | `Jail_Incarceration_Rates` | other | **PASS** | 51 | 0 | 546 | 8906 | 7.553e+04 | — | — | Total Jail Population Count, ASJ/COJ Data | Total Jail Population Count, ASJ/COJ Data |
| `TtlPrAPp` | `Prison_Incarceration_Rates` | integer | **PASS** | 50 | 1 | 479 | 5466 | 6.397e+04 | — | — | Prison Prison Admissions Count | Prison Prison Admissions Count |
| `TtlJlPrt` | `Jail_Incarceration_Rates` | other | **PASS** | 51 | 0 | 507 | 5813 | 6.048e+04 | — | — | Pretrial Jail Population Count | Pretrial Jail Population Count |
| `TtlJlAdmr` | `Jail_Incarceration_Rates` | other | **PASS** | 51 | 0 | 66.44 | 4285 | 1.317e+04 | — | — | Total jail admission rate | Total Jail Admissions Rate, ASJ/COJ Data |
| `AvHcvD` | `HepatitisC_Rates` | other | **PASS** | 51 | 0 | 26 | 196 | 2085 | — | — | Average Hepitatis C virus Deaths (5-Year Averages) | Mean total yearly Hepatitis C deaths from 2013-2017, 2018-2022 |
| `HcvD` | `HepatitisC_Rates` | integer | **PASS** | 51 | 0 | 27 | 166 | 1738 | — | — | Hepatitis C Deaths | Total Hepatitis C deaths |
| `AvA50_74HcvD` | `HepatitisC_Rates` | other | **PASS** | 50 | 1 | 2 | 158 | 1703 | — | — | Average Ages between 50 to 74 Hepitatis C virus De | Mean yearly Hepatitis C deaths among people between 50 and 74 years of age from … |
| `AvMlHcvD` | `HepatitisC_Rates` | other | **PASS** | 51 | 0 | 17 | 137 | 1479 | — | — | Hepatitis C Deaths - Men (5-Year Averages) | Mean yearly Hepatitis C deaths among men from 2013-2017 |
| `A50_74HcvD` | `HepatitisC_Rates` | integer | **PASS** | 48 | 3 | 10 | 150 | 1407 | — | — | Hepatitis C Deaths - 50 to 74 years old | Hepatitis C deaths among populations between 50 and 74 years of age |
| `MlHcvD` | `HepatitisC_Rates` | integer | **PASS** | 51 | 0 | 20 | 117 | 1236 | — | — | Hepatitis C Deaths - Men | Hepatitis C deaths among men |
| `TtlJlPpr` | `Jail_Incarceration_Rates` | other | **PASS** | 51 | 0 | 119.8 | 289.6 | 1073 | — | — | Total Jail Population Rate | Total Jail Population Rate, ASJ/COJ Data |
| `TtlPrPpr` | `Prison_Incarceration_Rates` | other | **PASS** | 51 | 0 | 129.6 | 466.8 | 1053 | — | — | Total Prison Population Rate | Total Prison Population Rate |
| `AvWhHcvD` | `HepatitisC_Rates` | other | **PASS** | 50 | 1 | 19 | 128.5 | 991 | — | — | Average White Hepitatis C virus Deaths | Mean yearly Hepatitis C deaths among White populations from 2018-2022 |
| `WhtHcvD` | `HepatitisC_Rates` | other | **PASS** | 50 | 1 | 13 | 113 | 827 | — | — | Hepatitis C deaths among White populations |  |
| `AvHspHcvD` | `HepatitisC_Rates` | other | **PASS** | 27 | 24 | 0 | 18 | 645 | — | — | Hepatitis C Deaths - Hispanic (5-Year Averages) | Mean yearly Hepatitis C deaths among Hispanic populations from 2013-2017 |
| `TtlPrAPpr` | `Prison_Incarceration_Rates` | other | **PASS** | 50 | 1 | 33.34 | 204.2 | 617.8 | — | — | Total Prison Admission Rate | Prison Prison Admissions Rate |
| `TtlJlPrtr` | `Jail_Incarceration_Rates` | other | **PASS** | 51 | 0 | 100.6 | 218.1 | 559.4 | — | — | Pretrial Jail Population Rate | Pretrial Jail Population Rate |
| `HspHcvD` | `HepatitisC_Rates` | integer | **PASS** | 22 | 29 | 0 | 22 | 534 | — | — | Hepatitis C Deaths - Hispanic | Hepatitis C deaths among hispanic populations |
| `FlHcvD` | `HepatitisC_Rates` | integer | **PASS** | 47 | 4 | 11 | 56 | 502 | — | — | Hepatitis C Deaths - Women | Hepatitis C deaths among women |
| `AvO75HcvD` | `HepatitisC_Rates` | other | **PASS** | 25 | 26 | 1 | 15 | 263 | — | — | Hepatitis C Deaths - Age Over 75  (5-Year Averages | Mean yearly Hepatitis C deaths among people over 75 years of age |
| `AvBlkHcvD` | `HepatitisC_Rates` | other | **PASS** | 42 | 9 | 0 | 39 | 253 | — | — | Hepatitis C Deaths - Black (5-Year Averages) | Mean yearly Hepatitis C deaths among Black populations from 2013-2017 |
| `O75HcvD` | `HepatitisC_Rates` | integer | **PASS** | 23 | 28 | 0 | 20 | 242 | — | — | Hepatitis C Deaths - Over 75 years old | Hepatitis C deaths among populations over 75 years of age |
| `BlkHcvD` | `HepatitisC_Rates` | integer | **PASS** | 39 | 12 | 0 | 41 | 212 | — | — | Hepatitis C Deaths - Black | Hepatitis C deaths among Black population |
| `AvU50HcvD` | `HepatitisC_Rates` | other | **PASS** | 25 | 26 | 1 | 11 | 108 | — | — | Hepatitis C Deaths - Age Under 50 (5-Year Averages | Mean yearly Hepatitis C deaths among people under 50 years of age from 2013-2017 |
| `AvAsHcvD` | `HepatitisC_Rates` | other | **PASS** | 25 | 26 | 0 | 0 | 106 | — | — | Mean yearly Hepatitis C deaths among Asian populat |  |
| `AsHcvD` | `HepatitisC_Rates` | other | **PASS** | 20 | 31 | 0 | 0 | 87 | — | — | Hepatitis C deaths among Asian populations  |  |
| `U50HcvD` | `HepatitisC_Rates` | integer | **PASS** | 16 | 35 | 10 | 20.5 | 85 | — | — | Hepatitis C Deaths - Under 50 years old | Hepatitis C deaths in populations under 50 years of age |
| `OdMortRt` | `Opioid_Outcomes` | other | **PASS** | 51 | 0 | 10.4 | 32.2 | 75.2 | — | — | Overdose Mortality Rate | Overdose mortality rate |
| `OpRxRt` | `Opioid_Outcomes` | other | **PASS** | 51 | 0 | 24.3 | 38.5 | 74.5 | — | — | Opioid Prescription Rate | Opioid prescription rate |
| `AvAmInHcvD` | `HepatitisC_Rates` | other | **PASS** | 30 | 21 | 0 | 0 | 58 | — | — | Hepatitis C Deaths - American Indian (5-Year Avera | Mean yearly Hepatitis C deaths among American Indian population from 2013-2017 |
| `AmInHcvD` | `HepatitisC_Rates` | integer | **PASS** | 29 | 22 | 0 | 0 | 57 | — | — | Hepatitis C Deaths - American Indian | Hepatitis C deaths among American Indian populations |
| `AvMulHcvD` | `HepatitisC_Rates` | other | **PASS** | 26 | 25 | 0 | 0 | 31 | — | — | Mean yearly Hepatitis C deaths among Multiple Race |  |
| `MulHcvD` | `HepatitisC_Rates` | other | **PASS** | 24 | 27 | 0 | 0 | 23 | — | — | Hepatitis C deaths among Multiple Race populations |  |
| `PrMsuseP` | `Opioid_Outcomes` | percent | **PASS** | 51 | 0 | 2.24 | 3.07 | 4.24 | 0 | — | % Self-Report Misuse of Prescription Pain Medicati | Percent of persons who self-report misusing prescription pain relief medication … |
| `AvNhPiHcvD` | `HepatitisC_Rates` | other | **PASS** | 48 | 3 | 0 | 0 | 2 | — | — | Mean yearly Hepatitis C deaths among Native Hawaii |  |
| `AnyNalxFr` | `Naloxone_Policy` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Naloxone Law allowing distribution through a stand | Fraction of year any type of Naloxone law is effective |
| `AnyPdmpFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 1 | 1 | 1 | — | — | Any PDMP (fraction of year in 2017) | Fraction of year that state has any prescription drug monitoring program operati… |
| `AnyPdmphFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 1 | 1 | 1 | — | — | Any Horowitz PDMP (fraction of year in 2017) | Fraction of year that state has prescription drug monitoring program enabling le… |
| `ElcPdmpFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Electronic PDMP (fraction of year in 2017) | Fraction of year that state has an electronic PDMP system operating. |
| `MdMarijLaw` | `Medical_Marijuana_Laws` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Laws authorizing medical marijuana use  | Dummy variable, indicating whether state has a law authorizing adults to use med… |
| `MedPolProp` | `Medicaid_Policy_Proportion` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Medicaid Expansion Proportion | Proportion of given year for which Medicaid Expansion was implemented / in effec… |
| `MsAcPdmpFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Must-Access PDMP (fraction of year in 2017) | Fraction of year that state has any legislation requiring Prescribers to access … |
| `NalxPrStFr` | `Naloxone_Policy` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Naloxone Law in Effect (fraction of year in 2017) | Fraction of year state has an effective Naloxone law allowing distribution throu… |
| `NalxPresFr` | `Naloxone_Policy` | other | **PASS** | 51 | 0 | 0 | 0 | 1 | — | — | Naloxone Law allowing pharmacists prescriptive aut | Fraction of year state has an effective Naloxone law allowing pharmacists prescr… |
| `OpPdmpFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Operational PDMP (fraction of year in 2017) | Fraction of year that state has a “modern system” operational and users could ac… |
| `AnyNalxDt` | `Naloxone_Policy` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Any Naloxone Law (date) | Date (MY) any type of Naloxone law effective |
| `AnyPdmpDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Any PDMP start date | Date when PDMP enabling legislation was first enacted for any type of PDMP in ef… |
| `AnyPdmphDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Any Horowitz PDMP start date | Date when PDMP enabling legislation was first enacted for any type of PDMP in ef… |
| `ElcPdmpDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Electronic PDMP start date | Date state began operating an electronic PDMP system. |
| `MsAcPdmpDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Must-Access PDMP start date | Date of legislation requiring Prescribers to access PDMP before prescribing as i… |
| `NalxPrStDt` | `Naloxone_Policy` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Naloxone Law allowing distribution through a stand | Date (MY) Naloxone law allowing distribution through a standing or protocol orde… |
| `NalxPresDt` | `Naloxone_Policy` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Naloxone Law allowing pharmacists prescriptive aut | Date (MY) Naloxone law allowing pharmacists prescriptive authority effective |
| `NhPiHcvD` | `HepatitisC_Rates` | other | **PASS** | 42 | 9 | 0 | 0 | 0 | — | — | Hepatitis C deaths among Native Hawaiian and Pacif |  |
| `OpPdmpDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Operational PDMP start date | Date when a “modern system” became operational and users could access. Source: H… |

---

### `state-2023`

Audited columns: **69** | FAIL: **1**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `Ovr65` | `Demographic_Characteristics` | percent | **FAIL** | 51 | 0 | 8.55e+04 | 7.68e+05 | 5.994e+06 | 51 | max 5.994e+06 > 100; rows > 100: 51 | % Population: Age 65+ | Percentage of population between ages of 15 & 24 |
| `MedcdExp` | `Medical_Expenditures` | integer | **WARN** | 51 | 0 | 7.355e+08 | 1.038e+10 | 1.228e+11 | — | very large max: 1.228e+11 | Total Medicaid Spending | Total medicaid spending |
| `TradFedExp` | `Medical_Expenditures` | integer | **WARN** | 51 | 0 | 4.32e+08 | 6.116e+09 | 5.071e+10 | — | very large max: 5.071e+10 | Traditional Medicaid Federal Spending | Traditional medicaid - federal spending |
| `TradSttExp` | `Medical_Expenditures` | integer | **WARN** | 51 | 0 | 3.035e+08 | 2.374e+09 | 4.003e+10 | — | very large max: 4.003e+10 | Traditional Medicaid State Spending | Traditional medicaid - state spending |
| `ExpnFedExp` | `Medical_Expenditures` | integer | **WARN** | 40 | 11 | 1.177e+07 | 2.504e+09 | 2.878e+10 | — | very large max: 2.878e+10 | Expansion Medicaid Federal Spending | Expansion Group - Federal Spending |
| `ExpnSttExp` | `Medical_Expenditures` | integer | **WARN** | 40 | 11 | 9.6e+05 | 2.795e+08 | 3.268e+09 | — | very large max: 3.268e+09 | Expansion Medicaid State Spending | Expansion Group - State Spending |
| `TotPop` | `Demographic_Characteristics` | integer | **WARN** | 51 | 0 | 5.798e+05 | 4.511e+06 | 3.924e+07 | — | very large max: 3.924e+07 | Total Population | Total population |
| `Ovr16` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 4.622e+05 | 3.605e+06 | 3.155e+07 | — | — | Count persons over 16 years |  |
| `Ovr18` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 4.474e+05 | 3.488e+06 | 3.051e+07 | — | — | Count persons over 18 years |  |
| `Ovr21` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 3.925e+05 | 3.029e+06 | 2.649e+07 | — | — | Count persons over 21 years |  |
| `WhiteE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 2.625e+05 | 3.061e+06 | 1.725e+07 | — | — | Count White Population | Count persons with race identified as white alone. Estimated count in non-decenn… |
| `HisE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 1.606e+04 | 4.577e+05 | 1.563e+07 | — | — | Count Hispanic/Latinx Population | Count persons with ethnicity identified as of Hispanic or Latinx origin. Estimat… |
| `OtherE` | `Race_Ethnicity` | count | **WARN** | 51 | 0 | 4413 | 1.428e+05 | 6.82e+06 | — | very large max: 6.82e+06 | Count Other (race) Population | Count of Population with race not mentioned in any of the options above (include… |
| `TwoRaceE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 3.103e+04 | 3.765e+05 | 6.41e+06 | — | — | Count Population identifying as two or more races | Count persons identifying as two or more races. Estimated count in non-decennial… |
| `AsianE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 4792 | 1.278e+05 | 5.997e+06 | — | — | Count Asian Population | Count population with race identified as Asian alone. Estimated count in non-dec… |
| `BlackE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 4982 | 3.552e+05 | 3.626e+06 | — | — | Count Black/African American Populationw | Count population with race identified as Black or African American alone. Estima… |
| `AmIndE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 1273 | 2.392e+04 | 4.452e+05 | — | — | Count Native American/Alaska Native Population | Count population with race identified as Native American or Alaska Native alone.… |
| `PacIsE` | `Race_Ethnicity` | other | **PASS** | 51 | 0 | 120 | 3098 | 1.49e+05 | — | — | Count Native Hawaiian & Other PI Population | Count population with race identified as Native Hawaiian and Other Pacific Islan… |
| `TtlJlPp` | `Jail_Incarceration_Rates` | other | **PASS** | 45 | 6 | 1245 | 1.082e+04 | 7.396e+04 | — | — | Total Jail Population Count, ASJ/COJ Data | Total Jail Population Count, ASJ/COJ Data |
| `TtlJlPrt` | `Jail_Incarceration_Rates` | other | **PASS** | 45 | 6 | 795.4 | 6762 | 6.135e+04 | — | — | Pretrial Jail Population Count | Pretrial Jail Population Count |
| `TtlJlPpr` | `Jail_Incarceration_Rates` | other | **PASS** | 45 | 6 | 126.4 | 308.8 | 1086 | — | — | Total Jail Population Rate | Total Jail Population Rate, ASJ/COJ Data |
| `TtlJlPrtr` | `Jail_Incarceration_Rates` | other | **PASS** | 45 | 6 | 87.51 | 227 | 563.6 | — | — | Pretrial Jail Population Rate | Pretrial Jail Population Rate |
| `SRatio18` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 87.39 | 96.15 | 112 | — | — | Sex ratio among adults aged 18 and older (males pe |  |
| `SRatio` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 90.89 | 98.32 | 110.5 | — | — | Sex ratio for the total population (males per 100  |  |
| `SRatio65` | `Demographic_Characteristics` | other | **PASS** | 51 | 0 | 71.19 | 82.35 | 99.78 | — | — | Sex ratio among seniors aged 65 and older (males p |  |
| `EngProf` | `Educational_Characteristics` | other | **PASS** | 51 | 0 | 82.72 | 95.32 | 99.33 | — | — | Proportion of the population aged 5+ who speak a l |  |
| `WhiteP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 22.51 | 70.86 | 91.41 | 0 | — | % White Population | Percentage of population with race identified as white alone |
| `Ovr16P` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 74.99 | 80.55 | 84.15 | 0 | — | % Population over 16 years |  |
| `Ovr18P` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 71.66 | 77.94 | 81.84 | 0 | — | % Population over 18 years |  |
| `Ovr21P` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 61.98 | 67.68 | 72.39 | 0 | — | % Population over 21 years |  |
| `MaleP` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 47.61 | 49.58 | 52.5 | 0 | — | % Population that is Male |  |
| `FemP` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 47.5 | 50.42 | 52.39 | 0 | — | % Population that is Female |  |
| `HisP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 2.02 | 10.7 | 48.15 | 0 | — | % Population with ethnicity identified as of Hispa |  |
| `BlackP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.54 | 7.07 | 43.26 | 0 | — | % Black/African American Populationw | Percentage of population with race identified as Black or African American alone |
| `EduHsP` | `Educational_Characteristics` | percent | **PASS** | 51 | 0 | 14.52 | 27.01 | 39.48 | 0 | — | % Population aged 25 years and over whose highest  |  |
| `GradSclP` | `Educational_Characteristics` | percent | **PASS** | 51 | 0 | 9.23 | 12.58 | 37.49 | 0 | — | % Population aged 25 years and over with a graduat |  |
| `AsianP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.75 | 2.88 | 37.27 | 0 | — | % Asian Population | Percentage of population with race identified as Asian alone |
| `BachelorsP` | `Educational_Characteristics` | percent | **PASS** | 51 | 0 | 13.86 | 21.52 | 27.68 | 0 | — | % Persons aged 25 years and over with a bachelor’s |  |
| `TwoRaceP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 3.6 | 7.59 | 26.05 | 0 | — | % Population identifying as two or more races |  |
| `Ovr65P` | `Demographic_Characteristics` | percent | **PASS** | 51 | 0 | 11.62 | 17.33 | 21.86 | 0 | — | % Population: Age 65+ | Percentage of population over 65 |
| `SomeCollegeP` | `Educational_Characteristics` | percent | **PASS** | 51 | 0 | 10.19 | 16.81 | 20.85 | 0 | — | % Population 25 years and over with some college,  |  |
| `OtherP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.68 | 3.43 | 17.38 | 0 | — | % Other (race) Population | Percentage of Population with race not mentioned in any of the options above (in… |
| `EduNoHsP` | `Educational_Characteristics` | percent | **PASS** | 51 | 0 | 5.43 | 8.61 | 15.4 | 0 | — | % Population aged 25 years and over with less than |  |
| `AmIndP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.09 | 0.46 | 13.79 | 0 | — | % Native American/Alaska Native Population | Percentage of population with race identified as Native American or Alaska Nativ… |
| `PacIsP` | `Race_Ethnicity` | percent | **PASS** | 51 | 0 | 0.02 | 0.06 | 10.31 | 0 | — | % Native Hawaiian & Other PI Population | Percentage of population with race identified as Native Hawaiian and Other Pacif… |
| `AnyPdmpFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 1 | 1 | 1 | — | — | Any PDMP (fraction of year in 2017) | Fraction of year that state has any prescription drug monitoring program operati… |
| `AnyPdmphFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 1 | 1 | 1 | — | — | Any Horowitz PDMP (fraction of year in 2017) | Fraction of year that state has prescription drug monitoring program enabling le… |
| `BupPolP` | `Bup_Policy_Proportion` | other | **PASS** | 51 | 0 | 0 | 0 | 1 | — | — | Buprenorphine Policy Proportion | Proportion of Year with State-Level Buprenorphine Policy in Effect |
| `EdBupPolP` | `Bup_Policy_Proportion` | other | **PASS** | 51 | 0 | 0 | 0 | 1 | — | — | Entire Data Period Buprenorphine Policy Proportion | Proportion of Entire Data Period with State-Level Buprenorphine Policy in Effect |
| `ElcPdmpFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 0.05 | 1 | 1 | — | — | Electronic PDMP (fraction of year in 2017) | Fraction of year that state has an electronic PDMP system operating. |
| `MdMarijLaw` | `Medical_Marijuana_Laws` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Laws authorizing medical marijuana use  | Dummy variable, indicating whether state has a law authorizing adults to use med… |
| `MedPolProp` | `Medicaid_Policy_Proportion` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Medicaid Expansion Proportion | Proportion of given year for which Medicaid Expansion was implemented / in effec… |
| `MsAcPdmpFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 0 | 1 | 1 | — | — | Must-Access PDMP (fraction of year in 2017) | Fraction of year that state has any legislation requiring Prescribers to access … |
| `OpPdmpFr` | `PDMP_Presence` | other | **PASS** | 51 | 0 | 0.05 | 1 | 1 | — | — | Operational PDMP (fraction of year in 2017) | Fraction of year that state has a “modern system” operational and users could ac… |
| `IntrAsWht` | `Residential_Segregation` | other | **PASS** | 51 | 0 | 0.2 | 0.67 | 0.9 | — | — | Segregation: Interaction (Asian) | Area (in square meters) of park or green space in a state). |
| `IntrBlkWht` | `Residential_Segregation` | other | **PASS** | 51 | 0 | 0.17 | 0.66 | 0.9 | — | — | Segregation: Interaction (Black) | Interaction index for Black and non-Hispanic White residents |
| `IntrHspWht` | `Residential_Segregation` | other | **PASS** | 51 | 0 | 0.25 | 0.7 | 0.9 | — | — | Segregation: Interaction (Hispanic) | Interaction index for Hispanic and non-Hispanic White residents |
| `IsoBlk` | `Residential_Segregation` | other | **PASS** | 51 | 0 | 0.01 | 0.07 | 0.67 | — | — | Segregation: Isolation (Black) | Isolation index for Black and non-Hispanic White residents |
| `DsmBlk` | `Residential_Segregation` | other | **PASS** | 51 | 0 | 0.2 | 0.44 | 0.66 | — | — | Segregation: Dissimilarity (Black) | Dissimilarity index for Black and non-Hispanic White residents |
| `DsmAs` | `Residential_Segregation` | other | **PASS** | 51 | 0 | 0.16 | 0.44 | 0.59 | — | — | Segregation: Dissimilarity (Asian) | Dissimilarity index for Asian and non-Hispanic White residents |
| `IsoHsp` | `Residential_Segregation` | other | **PASS** | 51 | 0 | 0.03 | 0.11 | 0.53 | — | — | Segregation: Isolation (Hispanic) | Isolation index for Hispanic and non-Hispanic White residents |
| `DsmHsp` | `Residential_Segregation` | other | **PASS** | 51 | 0 | 0.13 | 0.33 | 0.48 | — | — | Segregation: Dissimilarity (Hispanic) | Dissimilarity index for Hispanic and non-Hispanic White residents |
| `IsoAs` | `Residential_Segregation` | other | **PASS** | 51 | 0 | 0.01 | 0.03 | 0.38 | — | — | Segregation: Isolation (Asian) | Isolation index for Asian and non-Hispanic White residents |
| `AnyPdmpDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Any PDMP start date | Date when PDMP enabling legislation was first enacted for any type of PDMP in ef… |
| `AnyPdmphDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Any Horowitz PDMP start date | Date when PDMP enabling legislation was first enacted for any type of PDMP in ef… |
| `ElcPdmpDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Electronic PDMP start date | Date state began operating an electronic PDMP system. |
| `MsAcPdmpDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Must-Access PDMP start date | Date of legislation requiring Prescribers to access PDMP before prescribing as i… |
| `OpPdmpDt` | `PDMP_Presence` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Operational PDMP start date | Date when a “modern system” became operational and users could access. Source: H… |
| `PerImpBupP` | `Bup_Policy_Proportion` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Periods of Buprenorphine Policy Implementation | Periods of Implementation of State-Level Buprenorphine Policy (Associated Date R… |

---

### `state-2024`

Audited columns: **7** | FAIL: **0**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `TtlPrPp` | `Prison_Incarceration_Rates` | integer | **PASS** | 50 | 6 | 1374 | 1.516e+04 | 1.504e+05 | — | — | Total Prison Population Count | Total Prison Population Count |
| `TtlPrPpr` | `Prison_Incarceration_Rates` | other | **PASS** | 50 | 6 | 135 | 478.6 | 1044 | — | — | Total Prison Population Rate | Total Prison Population Rate |
| `BupPolP` | `Bup_Policy_Proportion` | other | **PASS** | 51 | 5 | 0 | 0 | 1 | — | — | Buprenorphine Policy Proportion | Proportion of Year with State-Level Buprenorphine Policy in Effect |
| `EdBupPolP` | `Bup_Policy_Proportion` | other | **PASS** | 51 | 5 | 0 | 0 | 1 | — | — | Entire Data Period Buprenorphine Policy Proportion | Proportion of Entire Data Period with State-Level Buprenorphine Policy in Effect |
| `MedPolP5Yr` | `Medicaid_Policy_Proportion` | other | **PASS** | 51 | 5 | 0 | 1 | 1 | — | — | Five-Year Medicaid Expansion Proportion | Proportion of the five-year period (ending in given year) for which Medicaid Exp… |
| `MedPolProp` | `Medicaid_Policy_Proportion` | other | **PASS** | 51 | 5 | 0 | 1 | 1 | — | — | Medicaid Expansion Proportion | Proportion of given year for which Medicaid Expansion was implemented / in effec… |
| `PerImpBupP` | `Bup_Policy_Proportion` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Periods of Buprenorphine Policy Implementation | Periods of Implementation of State-Level Buprenorphine Policy (Associated Date R… |

---

### `state-2025`

Audited columns: **34** | FAIL: **0**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `TotTracts` | `Access_FQHCs` | tract_total | **PASS** | 56 | 4 | 18 | 966.5 | 9109 | — | — | Total Census Tract Count | Total number of census tracts within the state. |
| `BupCtTmDr` | `Access_MOUDs` | tract_count | **PASS** | 56 | 4 | 0 | 774 | 8655 | — | — | Tracts with Buprenorphine Provider within 30-min ( | Number of tracts with buprenorphine provider within a 30-min driving range |
| `OtpCtTmDr` | `Access_MOUDs` | tract_count | **PASS** | 56 | 4 | 0 | 724 | 8562 | — | — | Tracts with Opioid Treatment Program (OTP) (30-min | Number of tracts within 30-min of opioid treatment program driving range |
| `MetCtTmDr` | `Access_MOUDs` | tract_count | **PASS** | 56 | 4 | 0 | 598 | 8445 | — | — | Tracts with Methadone Provider within 30-min (driv | Number of tracts with methadone provider within a 30-min driving range |
| `NaltCtTmDr` | `Access_MOUDs` | tract_count | **PASS** | 56 | 4 | 0 | 780 | 8263 | — | — | Tracts with Naltrexone Provider within 30-min (dri | Number of tracts with naltrexone provider within a 30-min driving range |
| `BupCtTmDr2` | `Access_MOUDs` | tract_count | **PASS** | 56 | 4 | 0 | 659 | 7921 | — | — | Count of Tracts within 30-min drive of Buprenorphi | Number of tracts with Buprenorphine Provider within a 30-min driving range, with… |
| `OtpCtTmDr2` | `Access_MOUDs` | tract_count | **PASS** | 56 | 4 | 0 | 565 | 7670 | — | — | Count of Tracts within 30-min drive of Opioid Trea | Number of tracts with Opioid Treatment Provider within a 30-min driving range, w… |
| `NaltCtTmDr2` | `Access_MOUDs` | tract_count | **PASS** | 56 | 4 | 0 | 653.5 | 7414 | — | — | Count of Tracts within 30-min drive of Naltrexone  | Number of tracts with Naltrexone Provider within a 30-min driving range, with Im… |
| `MetCtTmDr2` | `Access_MOUDs` | tract_count | **PASS** | 56 | 4 | 0 | 442 | 7247 | — | — | Count of Tracts within 30-min drive of Methadone P | Number of tracts with Methadone Providerwithin a 30-min driving range, with Impe… |
| `SutCtTmDr` | `Access_SubstanceUseTreatment` | tract_count | **PASS** | 56 | 4 | 0 | 206.5 | 5045 | — | — | Tracts with Substance Use Treatment (SUT) program  | Number of tracts with Substance Use Treatment within a 30-min driving range. |
| `SutCtTmDr2` | `Access_SubstanceUseTreatment` | tract_count | **PASS** | 56 | 4 | 0 | 78 | 2418 | — | — | Count of Tracts within 30-min drive of Substance U | Number of tracts with Substance Use Treatment Provider within a 30-min driving r… |
| `SutAvTmDr2` | `Access_SubstanceUseTreatment` | time_minutes | **PASS** | 46 | 14 | 31.84 | 70.5 | 173.3 | — | — | Average driving time to nearest Substance Use Trea |  Average driving time (minutes) across tracts in state to nearestSubstance Use T… |
| `MetAvTmDr2` | `Access_MOUDs` | time_minutes | **PASS** | 50 | 10 | 7.99 | 41.35 | 110 | — | — | Average driving time to nearest Methadone Provider | Average driving time (minutes) across tracts in state to nearest Methadone Provi… |
| `OtpAvTmDr2` | `Access_MOUDs` | time_minutes | **PASS** | 50 | 10 | 7.38 | 38 | 110 | — | — | Average driving time to nearest Opioid Treatment P | Average driving time (minutes) across tracts in state to nearest Opioid Treatmen… |
| `BupTmDrP` | `Access_MOUDs` | percent | **PASS** | 56 | 4 | 0 | 86.81 | 100 | 0 | — | % Tracts With Buprenorphine Provider (30-min drive | Percent of tracts with buprenorphine provider within a 30-min driving range |
| `BupTmDrP2` | `Access_MOUDs` | percent | **PASS** | 56 | 4 | 0 | 69.51 | 100 | 0 | — | % Tracts within 30-min drive of Buprenorphine Prov | Percent of tracts with Buprenorphine Provider within a 30-min driving range, wit… |
| `MetTmDrP` | `Access_MOUDs` | percent | **PASS** | 56 | 4 | 0 | 61.89 | 100 | 0 | — | % Tracts With Methadone Provider (30-min drive) | Percent of tracts with methadone provider within a 30-min driving range |
| `MetTmDrP2` | `Access_MOUDs` | percent | **PASS** | 56 | 4 | 0 | 44.59 | 100 | 0 | — | % Tracts within 30-min drive of Methadone Provider | Percent of tracts with Methadone Providerwithin a 30-min driving range, with Imp… |
| `NaltTmDrP` | `Access_MOUDs` | percent | **PASS** | 56 | 4 | 0 | 84.91 | 100 | 0 | — | % Tracts With Naltrexone Provider (30-min drive) | Percent of tracts with naltrexone provider within a 30-min driving range |
| `NaltTmDrP2` | `Access_MOUDs` | percent | **PASS** | 56 | 4 | 0 | 66.8 | 100 | 0 | — | % Tracts within 30-min drive of Naltrexone Provide | Percent of tracts with Naltrexone Provider within a 30-min driving range, with I… |
| `OtpTmDrP` | `Access_MOUDs` | percent | **PASS** | 56 | 4 | 0 | 70.84 | 100 | 0 | — | % Tracts with Opioid Treatment Program (OTP) (30-m | Percent of tracts within a 30-minute drive time of an opioid treatment program. |
| `OtpTmDrP2` | `Access_MOUDs` | percent | **PASS** | 56 | 4 | 0 | 50.18 | 100 | 0 | — | % Tracts within 30-min drive of Opioid Treatment P | Percent of tracts with Opioid Treatment Provider within a 30-min driving range, … |
| `SutTmDrP` | `Access_SubstanceUseTreatment` | percent | **PASS** | 56 | 4 | 0 | 23.26 | 100 | 0 | — | % tracts with Substance Use Treatment program (30- | Percent of tracts with Substance Use Treatment program within a 30-minute drivin… |
| `SutAvTmDr` | `Access_SubstanceUseTreatment` | time_minutes | **PASS** | 46 | 14 | 15.92 | 35.25 | 86.63 | — | — | Driving Time (min) to nearest Substance Use Treatm | Average driving time (minutes) across tracts in state to nearest Substance Use T… |
| `BupAvTmDr2` | `Access_MOUDs` | time_minutes | **PASS** | 50 | 10 | 5.9 | 26.85 | 74.42 | — | — | Average driving time to nearest Buprenorphine Prov | Average driving time (minutes) across tracts in state to nearest Buprenorphine P… |
| `TlBupTmBk` | `Access_MOUDs` | time_minutes | **PASS** | 47 | 13 | 12 | 31.16 | 70.11 | — | — | Biking time to nearest telehealth buprenorphine pr | Estimated biking time (in minutes) to the nearest provider offering buprenorphin… |
| `NaltAvTmDr2` | `Access_MOUDs` | time_minutes | **PASS** | 50 | 10 | 6.37 | 26.79 | 68.15 | — | — | Average driving time to nearest Naltrexone Provide | Average driving time (minutes) across tracts in state to nearest Naltrexone Prov… |
| `SutTmDrP2` | `Access_SubstanceUseTreatment` | percent | **PASS** | 56 | 4 | 0 | 8.15 | 62.64 | 0 | — | % Tracts within 30-min drive of Substance Use Trea | Percent of tracts with Substance Use Treatment Provider within a 30-min driving … |
| `MetAvTmDr` | `Access_MOUDs` | time_minutes | **PASS** | 50 | 10 | 4 | 20.67 | 55.03 | — | — | Driving Time (min) to Nearest Methadone Provider | Average driving time (minutes) across tracts in county to nearest methadone prov… |
| `TlBupTmWk` | `Access_MOUDs` | time_minutes | **PASS** | 45 | 15 | 21.83 | 42.46 | 55.03 | — | — | Walking time to nearest telehealth buprenorphine p | Estimated walking time (in minutes) to the nearest provider offering buprenorphi… |
| `OtpAvTmDr` | `Access_MOUDs` | time_minutes | **PASS** | 50 | 10 | 3.69 | 19 | 54.99 | — | — | Driving Time (min) to nearest Opioid Treatment Pro | Average driving time (minutes) across tracts to nearest opioid treatment program… |
| `BupAvTmDr` | `Access_MOUDs` | time_minutes | **PASS** | 50 | 10 | 2.95 | 13.43 | 37.21 | — | — | Driving Time (min) to Nearest Buprenorphine Provid | Average driving time (minutes) across tracts in county to nearest buprenorphine … |
| `NaltAvTmDr` | `Access_MOUDs` | time_minutes | **PASS** | 50 | 10 | 3.18 | 13.39 | 34.07 | — | — | Driving Time (min) to Nearest Naltrexone Provider | Average driving time (minutes) across tracts in county to nearest naltrexone pro… |
| `SmokeP` | `Smoking_Population` | percent | **WARN** | 51 | 9 | 0.07 | 0.15 | 0.22 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | Percentage of Smoking Population | Percentage of Smoking Population |

---

### `state-providers-2010`

Audited columns: **2** | FAIL: **0**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `TotSp` | `Healthcare_Provider_Access` | count | **PASS** | 51 | 5 | 620 | 5597 | 4.988e+04 | — | — | Count of Specialty Physicians | Number of specialty physicians in area |
| `TotPcp` | `Healthcare_Provider_Access` | count | **PASS** | 51 | 5 | 375 | 2991 | 2.881e+04 | — | — | Count of Primary Care Physicians (PCPs) | Number of primary care providers in area |

---

### `tract-1980`

Audited columns: **40** | FAIL: **3**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `Age15_44` | `Demographic_Characteristics` | percent | **FAIL** | 59187 | 0 | 0 | 1369 | 2.106e+04 | 56450 | max 2.106e+04 > 100; rows > 100: 56450 | % Population: Age 15-44 | Total population between age 15-44 |
| `Ovr65` | `Demographic_Characteristics` | percent | **FAIL** | 59187 | 0 | 0 | 267 | 6446 | 45894 | max 6446 > 100; rows > 100: 45894 | % Population: Age 65+ | Percentage of population between ages of 15 & 24 |
| `ChildrenP` | `Demographic_Characteristics` | percent | **FAIL** | 58683 | 504 | -inf | 28.89 | 67.48 | 0 | negative values: 34 | Children % | Percentage of population under age 18 |
| `TotPop` | `Demographic_Characteristics` | integer | **PASS** | 59187 | 0 | 0 | 2974 | 2.673e+04 | — | — | Total Population | Total population |
| `Ovr16` | `Demographic_Characteristics` | other | **PASS** | 59187 | 0 | 0 | 2249 | 2.248e+04 | — | — | Count persons over 16 years |  |
| `Ovr18` | `Demographic_Characteristics` | other | **PASS** | 59187 | 0 | 0 | 2137 | 2.164e+04 | — | — | Count persons over 18 years |  |
| `Ovr21` | `Demographic_Characteristics` | other | **PASS** | 59187 | 0 | 0 | 1966 | 2.051e+04 | — | — | Count persons over 21 years |  |
| `WhiteE` | `Race_Ethnicity` | other | **PASS** | 59187 | 0 | 0 | 2356 | 1.806e+04 | — | — | Count White Population | Count persons with race identified as white alone. Estimated count in non-decenn… |
| `BlackE` | `Race_Ethnicity` | other | **PASS** | 59187 | 0 | 0 | 38.78 | 1.304e+04 | — | — | Count Black/African American Populationw | Count population with race identified as Black or African American alone. Estima… |
| `HisE` | `Race_Ethnicity` | other | **PASS** | 59187 | 0 | 0 | 45.25 | 1.226e+04 | — | — | Count Hispanic/Latinx Population | Count persons with ethnicity identified as of Hispanic or Latinx origin. Estimat… |
| `TotUnits` | `Housing_Variables` | count | **PASS** | 59187 | 0 | 0 | 1129 | 1.095e+04 | — | — | Total Occupied Housing Units | Count of total occupied housing units |
| `AsianE` | `Race_Ethnicity` | other | **PASS** | 59187 | 0 | 0 | 13.5 | 7581 | — | — | Count Asian Population | Count population with race identified as Asian alone. Estimated count in non-dec… |
| `AmIndE` | `Race_Ethnicity` | other | **PASS** | 59187 | 0 | 0 | 4.701 | 7271 | — | — | Count Native American/Alaska Native Population | Count population with race identified as Native American or Alaska Native alone.… |
| `PacIsE` | `Race_Ethnicity` | other | **PASS** | 59187 | 0 | 0 | 0.0119 | 3632 | — | — | Count Native Hawaiian & Other PI Population | Count population with race identified as Native Hawaiian and Other Pacific Islan… |
| `SRatio65` | `Demographic_Characteristics` | other | **PASS** | 58004 | 1183 | 0 | 70.68 | 1860 | — | — | Sex ratio among seniors aged 65 and older (males p |  |
| `SRatio18` | `Demographic_Characteristics` | other | **PASS** | 58528 | 659 | 5.14 | 92.41 | 1254 | — | — | Sex ratio among adults aged 18 and older (males pe |  |
| `SRatio` | `Demographic_Characteristics` | other | **PASS** | 58556 | 631 | 6.13 | 95.69 | 993 | — | — | Sex ratio for the total population (males per 100  |  |
| `Age15_44P` | `Demographic_Characteristics` | percent | **PASS** | 58732 | 455 | 0 | 46.79 | 100 | 0 | — | % Population: Age 15-44 | Percentage of population below 45 years of age |
| `BlackP` | `Race_Ethnicity` | percent | **PASS** | 58962 | 225 | 0 | 1.63 | 100 | 0 | — | % Black/African American Populationw | Percentage of population with race identified as Black or African American alone |
| `EduNoHsP` | `Educational_Characteristics` | percent | **PASS** | 58935 | 252 | 0 | 28.89 | 100 | 0 | — | % Population aged 25 years and over with less than |  |
| `HispP` | `Race_Ethnicity` | percent | **PASS** | 58962 | 225 | 0 | 1.78 | 100 | 0 | — | % Hispanic/Latinx Population | Percentage of population with ethnicity identified as of Hispanic or Latinx orig… |
| `MaleP` | `Demographic_Characteristics` | percent | **PASS** | 58962 | 225 | 0 | 48.9 | 100 | 0 | — | % Population that is Male |  |
| `Ovr16P` | `Demographic_Characteristics` | percent | **PASS** | 58962 | 225 | 0 | 74.93 | 100 | 0 | — | % Population over 16 years |  |
| `Ovr21P` | `Demographic_Characteristics` | percent | **PASS** | 58962 | 225 | 0 | 65.56 | 100 | 0 | — | % Population over 21 years |  |
| `PacIsP` | `Race_Ethnicity` | percent | **PASS** | 58962 | 225 | 0 | 0 | 100 | 0 | — | % Native Hawaiian & Other PI Population | Percentage of population with race identified as Native Hawaiian and Other Pacif… |
| `PovP` | `Economic_Characteristics` | percent | **PASS** | 58919 | 268 | 0 | 7.95 | 100 | 0 | — | Poverty % | Number of individuals earning below the poverty income threshold as a percentage… |
| `VacantP` | `Housing_Variables` | percent | **PASS** | 58932 | 255 | 0 | 5.42 | 100 | 0 | — | Vacant Housing Units % | Percentage of vacant housing units |
| `WhiteP` | `Race_Ethnicity` | percent | **PASS** | 58962 | 225 | 0 | 93.68 | 100 | 0 | — | % White Population | Percentage of population with race identified as white alone |
| `AmIndP` | `Race_Ethnicity` | percent | **PASS** | 58962 | 225 | 0 | 0.19 | 99.64 | 0 | — | % Native American/Alaska Native Population | Percentage of population with race identified as Native American or Alaska Nativ… |
| `SomeCollegeP` | `Educational_Characteristics` | percent | **PASS** | 58935 | 252 | 0 | 16.79 | 96.86 | 0 | — | % Population 25 years and over with some college,  |  |
| `Ovr65P` | `Demographic_Characteristics` | percent | **PASS** | 58962 | 225 | 0 | 9.22 | 95.33 | 0 | — | % Population: Age 65+ | Percentage of population over 65 |
| `AsianP` | `Race_Ethnicity` | percent | **PASS** | 58962 | 225 | 0 | 0.54 | 94.68 | 0 | — | % Asian Population | Percentage of population with race identified as Asian alone |
| `FemP` | `Demographic_Characteristics` | percent | **PASS** | 58962 | 225 | 0 | 51.09 | 94.23 | 0 | — | % Population that is Female |  |
| `OtherP` | `Race_Ethnicity` | percent | **PASS** | 58962 | 225 | 0 | 0.72 | 85.97 | 0 | — | % Other (race) Population | Percentage of Population with race not mentioned in any of the options above (in… |
| `EduHsP` | `Educational_Characteristics` | percent | **PASS** | 58935 | 252 | 0 | 35.11 | 84.29 | 0 | — | % Population aged 25 years and over whose highest  |  |
| `UnempP` | `Economic_Characteristics` | percent | **PASS** | 58919 | 268 | 0 | 5.42 | 59.84 | 0 | — | Unemployment % | The number of unemployed individuals as a percentage of the civilian labor force |
| `MetRm30` | `Access_MOUDs` | other | **PASS** | 53403 | 5784 | 0.042 | 1.952 | 13.08 | — | — | Methadone access 30 minutes (RAAM) | Methadone access 30 minutes (RAAM) |
| `MetRm60` | `Access_MOUDs` | other | **PASS** | 53403 | 5784 | 0.2 | 1.559 | 7.371 | — | — | Methadone access 60 minutes (RAAM) | Methadone access 60 minutes (RAAM) |
| `MetRm90` | `Access_MOUDs` | other | **PASS** | 53403 | 5784 | 0.209 | 1.402 | 5.465 | — | — | Methadone access 90 minutes (RAAM) | Methadone access 90 minutes (RAAM) |
| `Ovr18P` | `Demographic_Characteristics` | percent | **WARN** | 58962 | 225 | 0 | 0.71 | 1 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | % Population over 18 years |  |

---

### `tract-1990`

Audited columns: **43** | FAIL: **5**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `OtherP` | `Race_Ethnicity` | percent | **FAIL** | 72583 | 109 | 0 | 0.02 | inf | 33 | max inf > 100; rows > 100: 33 | % Other (race) Population | Percentage of Population with race not mentioned in any of the options above (in… |
| `EduNoHsP` | `Educational_Characteristics` | percent | **FAIL** | 72538 | 154 | 0 | 45.52 | 3.287e+09 | 15617 | max 3.287e+09 > 100; rows > 100: 15617 | % Population aged 25 years and over with less than |  |
| `Age15_44` | `Demographic_Characteristics` | percent | **FAIL** | 72692 | 0 | 0 | 1530 | 2.762e+04 | 71340 | max 2.762e+04 > 100; rows > 100: 71340 | % Population: Age 15-44 | Total population between age 15-44 |
| `Ovr65` | `Demographic_Characteristics` | percent | **FAIL** | 72692 | 0 | 0 | 380 | 1.145e+04 | 64806 | max 1.145e+04 > 100; rows > 100: 64806 | % Population: Age 65+ | Percentage of population between ages of 15 & 24 |
| `ChildrenP` | `Demographic_Characteristics` | percent | **FAIL** | 72514 | 178 | -25 | 26.01 | 100 | 0 | negative values: 2 | Children % | Percentage of population under age 18 |
| `TotPop` | `Demographic_Characteristics` | integer | **PASS** | 72692 | 0 | 0 | 3328 | 3.572e+04 | — | — | Total Population | Total population |
| `Ovr16` | `Demographic_Characteristics` | other | **PASS** | 72692 | 0 | 0 | 2561 | 2.78e+04 | — | — | Count persons over 16 years |  |
| `Ovr18` | `Demographic_Characteristics` | other | **PASS** | 72692 | 0 | 0 | 2470 | 2.748e+04 | — | — | Count persons over 18 years |  |
| `WhiteE` | `Race_Ethnicity` | other | **PASS** | 72692 | 0 | 0 | 2673 | 2.314e+04 | — | — | Count White Population | Count persons with race identified as white alone. Estimated count in non-decenn… |
| `Ovr21` | `Demographic_Characteristics` | other | **PASS** | 72692 | 0 | 0 | 2318 | 1.967e+04 | — | — | Count persons over 21 years |  |
| `HisE` | `Race_Ethnicity` | other | **PASS** | 72692 | 0 | 0 | 59.27 | 1.387e+04 | — | — | Count Hispanic/Latinx Population | Count persons with ethnicity identified as of Hispanic or Latinx origin. Estimat… |
| `BlackE` | `Race_Ethnicity` | other | **PASS** | 72692 | 0 | 0 | 68.03 | 1.24e+04 | — | — | Count Black/African American Populationw | Count population with race identified as Black or African American alone. Estima… |
| `TotUnits` | `Housing_Variables` | count | **PASS** | 72692 | 0 | 0 | 1368 | 1.19e+04 | — | — | Total Occupied Housing Units | Count of total occupied housing units |
| `AsianE` | `Race_Ethnicity` | other | **PASS** | 72692 | 0 | 0 | 22.9 | 7927 | — | — | Count Asian Population | Count population with race identified as Asian alone. Estimated count in non-dec… |
| `AmIndE` | `Race_Ethnicity` | other | **PASS** | 72692 | 0 | 0 | 8.021 | 7263 | — | — | Count Native American/Alaska Native Population | Count population with race identified as Native American or Alaska Native alone.… |
| `PacIsE` | `Race_Ethnicity` | other | **PASS** | 72692 | 0 | 0 | 18 | 7051 | — | — | Count Native Hawaiian & Other PI Population | Count population with race identified as Native Hawaiian and Other Pacific Islan… |
| `SRatio65` | `Demographic_Characteristics` | other | **PASS** | 72045 | 647 | 0 | 70.61 | 2691 | — | — | Sex ratio among seniors aged 65 and older (males p |  |
| `SRatio18` | `Demographic_Characteristics` | other | **PASS** | 72362 | 330 | 0 | 92.46 | 1260 | — | — | Sex ratio among adults aged 18 and older (males pe |  |
| `SRatio` | `Demographic_Characteristics` | other | **PASS** | 72379 | 313 | 0 | 95.52 | 943.8 | — | — | Sex ratio for the total population (males per 100  |  |
| `Age15_44P` | `Demographic_Characteristics` | percent | **PASS** | 72514 | 178 | 0 | 46.22 | 100 | 0 | — | % Population: Age 15-44 | Percentage of population below 45 years of age |
| `AmIndP` | `Race_Ethnicity` | percent | **PASS** | 72555 | 137 | 0 | 0.27 | 100 | 0 | — | % Native American/Alaska Native Population | Percentage of population with race identified as Native American or Alaska Nativ… |
| `BachelorsP` | `Educational_Characteristics` | percent | **PASS** | 72538 | 154 | 0 | 10.58 | 100 | 0 | — | % Persons aged 25 years and over with a bachelor’s |  |
| `BlackP` | `Race_Ethnicity` | percent | **PASS** | 72555 | 137 | 0 | 2.29 | 100 | 0 | — | % Black/African American Populationw | Percentage of population with race identified as Black or African American alone |
| `EduHsP` | `Educational_Characteristics` | percent | **PASS** | 72538 | 154 | 0 | 30.29 | 100 | 0 | — | % Population aged 25 years and over whose highest  |  |
| `FemP` | `Demographic_Characteristics` | percent | **PASS** | 72555 | 137 | 0 | 51.14 | 100 | 0 | — | % Population that is Female |  |
| `HisP` | `Race_Ethnicity` | percent | **PASS** | 72555 | 137 | 0 | 2.04 | 100 | 0 | — | % Population with ethnicity identified as of Hispa |  |
| `HispP` | `Race_Ethnicity` | percent | **PASS** | 72555 | 137 | 0 | 2.04 | 100 | 0 | — | % Hispanic/Latinx Population | Percentage of population with ethnicity identified as of Hispanic or Latinx orig… |
| `MaleP` | `Demographic_Characteristics` | percent | **PASS** | 72555 | 137 | 0 | 48.86 | 100 | 0 | — | % Population that is Male |  |
| `Ovr16P` | `Demographic_Characteristics` | percent | **PASS** | 72555 | 137 | 40 | 76.82 | 100 | 0 | — | % Population over 16 years |  |
| `Ovr18P` | `Demographic_Characteristics` | percent | **PASS** | 72555 | 137 | 37.45 | 73.99 | 100 | 0 | — | % Population over 18 years |  |
| `Ovr21P` | `Demographic_Characteristics` | percent | **PASS** | 72555 | 137 | 10.69 | 69.69 | 100 | 0 | — | % Population over 21 years |  |
| `Ovr65P` | `Demographic_Characteristics` | percent | **PASS** | 72555 | 137 | 0 | 11.72 | 100 | 0 | — | % Population: Age 65+ | Percentage of population over 65 |
| `PovP` | `Economic_Characteristics` | percent | **PASS** | 72512 | 180 | 0 | 9.56 | 100 | 0 | — | Poverty % | Number of individuals earning below the poverty income threshold as a percentage… |
| `SomeCollegeP` | `Educational_Characteristics` | percent | **PASS** | 72538 | 154 | 0 | 24.98 | 100 | 0 | — | % Population 25 years and over with some college,  |  |
| `VacantP` | `Housing_Variables` | percent | **PASS** | 72505 | 187 | 0 | 6.79 | 100 | 0 | — | Vacant Housing Units % | Percentage of vacant housing units |
| `WhiteP` | `Race_Ethnicity` | percent | **PASS** | 72555 | 137 | 0 | 91.5 | 100 | 0 | — | % White Population | Percentage of population with race identified as white alone |
| `PacIsP` | `Race_Ethnicity` | percent | **PASS** | 72555 | 137 | 0 | 0.01 | 98.26 | 0 | — | % Native Hawaiian & Other PI Population | Percentage of population with race identified as Native Hawaiian and Other Pacif… |
| `AsianP` | `Race_Ethnicity` | percent | **PASS** | 72555 | 137 | 0 | 0.79 | 93.64 | 0 | — | % Asian Population | Percentage of population with race identified as Asian alone |
| `GradSclP` | `Educational_Characteristics` | percent | **PASS** | 72538 | 154 | 0 | 4.81 | 86.54 | 0 | — | % Population aged 25 years and over with a graduat |  |
| `UnempP` | `Economic_Characteristics` | percent | **PASS** | 72512 | 180 | 0 | 5.4 | 63.91 | 0 | — | Unemployment % | The number of unemployed individuals as a percentage of the civilian labor force |
| `MetRm30` | `Access_MOUDs` | other | **PASS** | 53403 | 19289 | 0.042 | 1.952 | 13.08 | — | — | Methadone access 30 minutes (RAAM) | Methadone access 30 minutes (RAAM) |
| `MetRm60` | `Access_MOUDs` | other | **PASS** | 53403 | 19289 | 0.2 | 1.559 | 7.371 | — | — | Methadone access 60 minutes (RAAM) | Methadone access 60 minutes (RAAM) |
| `MetRm90` | `Access_MOUDs` | other | **PASS** | 53403 | 19289 | 0.209 | 1.402 | 5.465 | — | — | Methadone access 90 minutes (RAAM) | Methadone access 90 minutes (RAAM) |

---

### `tract-2000`

Audited columns: **44** | FAIL: **5**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `OtherP` | `Race_Ethnicity` | percent | **FAIL** | 72692 | 0 | 0 | 1.111e+04 | 1.027e+06 | 72248 | max 1.027e+06 > 100; rows > 100: 72248 | % Other (race) Population | Percentage of Population with race not mentioned in any of the options above (in… |
| `Age15_44` | `Demographic_Characteristics` | percent | **FAIL** | 72692 | 0 | 0 | 1618 | 2.782e+04 | 71798 | max 2.782e+04 > 100; rows > 100: 71798 | % Population: Age 15-44 | Total population between age 15-44 |
| `Ovr65` | `Demographic_Characteristics` | percent | **FAIL** | 72692 | 0 | 0 | 430 | 6702 | 68802 | max 6702 > 100; rows > 100: 68802 | % Population: Age 65+ | Percentage of population between ages of 15 & 24 |
| `DisbP` | `Population_withDisability` | percent | **FAIL** | 72564 | 128 | 0 | 33 | 406 | 68 | max 406 > 100; rows > 100: 68 | % Population with Disability | Percentage of civilian non institutionalized population with a disability |
| `ChildrenP` | `Demographic_Characteristics` | percent | **FAIL** | 72540 | 152 | -0.25 | 25.72 | 100 | 0 | negative values: 1 | Children % | Percentage of population under age 18 |
| `TotPop` | `Demographic_Characteristics` | integer | **PASS** | 72692 | 0 | 0 | 3769 | 3.621e+04 | — | — | Total Population | Total population |
| `Ovr16` | `Demographic_Characteristics` | other | **PASS** | 72692 | 0 | 0 | 2906 | 2.805e+04 | — | — | Count persons over 16 years |  |
| `Ovr18` | `Demographic_Characteristics` | other | **PASS** | 72692 | 0 | 0 | 2797 | 2.774e+04 | — | — | Count persons over 18 years |  |
| `WhiteE` | `Race_Ethnicity` | other | **PASS** | 72692 | 0 | 0 | 2847 | 2.306e+04 | — | — | Count White Population | Count persons with race identified as white alone. Estimated count in non-decenn… |
| `Ovr21` | `Demographic_Characteristics` | other | **PASS** | 72692 | 0 | 0 | 2636 | 2.016e+04 | — | — | Count persons over 21 years |  |
| `BlackE` | `Race_Ethnicity` | other | **PASS** | 72692 | 0 | 0 | 108 | 1.448e+04 | — | — | Count Black/African American Populationw | Count population with race identified as Black or African American alone. Estima… |
| `HisE` | `Race_Ethnicity` | other | **PASS** | 72692 | 0 | 0 | 124.4 | 1.339e+04 | — | — | Count Hispanic/Latinx Population | Count persons with ethnicity identified as of Hispanic or Latinx origin. Estimat… |
| `TotUnits` | `Housing_Variables` | count | **PASS** | 72692 | 0 | 0 | 1546 | 1.237e+04 | — | — | Total Occupied Housing Units | Count of total occupied housing units |
| `AsianE` | `Race_Ethnicity` | other | **PASS** | 72692 | 0 | 0 | 37 | 9424 | — | — | Count Asian Population | Count population with race identified as Asian alone. Estimated count in non-dec… |
| `AmIndE` | `Race_Ethnicity` | other | **PASS** | 72692 | 0 | 0 | 12 | 8497 | — | — | Count Native American/Alaska Native Population | Count population with race identified as Native American or Alaska Native alone.… |
| `PacIsE` | `Race_Ethnicity` | other | **PASS** | 72692 | 0 | 0 | 1 | 3174 | — | — | Count Native Hawaiian & Other PI Population | Count population with race identified as Native Hawaiian and Other Pacific Islan… |
| `SRatio65` | `Demographic_Characteristics` | other | **PASS** | 72134 | 558 | 0 | 71.89 | 2022 | — | — | Sex ratio among seniors aged 65 and older (males p |  |
| `SRatio18` | `Demographic_Characteristics` | other | **PASS** | 72397 | 295 | 0 | 92.91 | 1210 | — | — | Sex ratio among adults aged 18 and older (males pe |  |
| `SRatio` | `Demographic_Characteristics` | other | **PASS** | 72414 | 278 | 0 | 95.88 | 1000 | — | — | Sex ratio for the total population (males per 100  |  |
| `Age15_44P` | `Demographic_Characteristics` | percent | **PASS** | 72540 | 152 | 0 | 42.93 | 100 | 0 | — | % Population: Age 15-44 | Percentage of population below 45 years of age |
| `BachelorsP` | `Educational_Characteristics` | percent | **PASS** | 72527 | 165 | 0 | 12.67 | 100 | 0 | — | % Persons aged 25 years and over with a bachelor’s |  |
| `BlackP` | `Race_Ethnicity` | percent | **PASS** | 72564 | 128 | 0 | 3.03 | 100 | 0 | — | % Black/African American Populationw | Percentage of population with race identified as Black or African American alone |
| `EduHsP` | `Educational_Characteristics` | percent | **PASS** | 72527 | 165 | 0 | 29.28 | 100 | 0 | — | % Population aged 25 years and over whose highest  |  |
| `EduNoHsP` | `Educational_Characteristics` | percent | **PASS** | 72527 | 165 | 0 | 17.19 | 100 | 0 | — | % Population aged 25 years and over with less than |  |
| `FemP` | `Demographic_Characteristics` | percent | **PASS** | 72564 | 128 | 0 | 51.05 | 100 | 0 | — | % Population that is Female |  |
| `GradSclP` | `Educational_Characteristics` | percent | **PASS** | 72527 | 165 | 0 | 5.91 | 100 | 0 | — | % Population aged 25 years and over with a graduat |  |
| `HisP` | `Race_Ethnicity` | percent | **PASS** | 72564 | 128 | 0 | 3.61 | 100 | 0 | — | % Population with ethnicity identified as of Hispa |  |
| `HispP` | `Race_Ethnicity` | percent | **PASS** | 72564 | 128 | 0 | 3.61 | 100 | 0 | — | % Hispanic/Latinx Population | Percentage of population with ethnicity identified as of Hispanic or Latinx orig… |
| `MaleP` | `Demographic_Characteristics` | percent | **PASS** | 72564 | 128 | 0 | 48.95 | 100 | 0 | — | % Population that is Male |  |
| `Ovr16P` | `Demographic_Characteristics` | percent | **PASS** | 72564 | 128 | 38.82 | 77.26 | 100 | 0 | — | % Population over 16 years |  |
| `Ovr18P` | `Demographic_Characteristics` | percent | **PASS** | 72564 | 128 | 29.73 | 74.29 | 100 | 0 | — | % Population over 18 years |  |
| `Ovr21P` | `Demographic_Characteristics` | percent | **PASS** | 72564 | 128 | 5.43 | 70.36 | 100 | 0 | — | % Population over 21 years |  |
| `Ovr65P` | `Demographic_Characteristics` | percent | **PASS** | 72564 | 128 | 0 | 11.87 | 100 | 0 | — | % Population: Age 65+ | Percentage of population over 65 |
| `PovP` | `Economic_Characteristics` | percent | **PASS** | 72490 | 202 | 0 | 9.57 | 100 | 0 | — | Poverty % | Number of individuals earning below the poverty income threshold as a percentage… |
| `SomeCollegeP` | `Educational_Characteristics` | percent | **PASS** | 72527 | 165 | 0 | 20.16 | 100 | 0 | — | % Population 25 years and over with some college,  |  |
| `UnempP` | `Economic_Characteristics` | percent | **PASS** | 72494 | 198 | 0 | 4.77 | 100 | 0 | — | Unemployment % | The number of unemployed individuals as a percentage of the civilian labor force |
| `VacantP` | `Housing_Variables` | percent | **PASS** | 72533 | 159 | 0 | 5.95 | 100 | 0 | — | Vacant Housing Units % | Percentage of vacant housing units |
| `WhiteP` | `Race_Ethnicity` | percent | **PASS** | 72564 | 128 | 0 | 85.37 | 100 | 0 | — | % White Population | Percentage of population with race identified as white alone |
| `AmIndP` | `Race_Ethnicity` | percent | **PASS** | 72564 | 128 | 0 | 0.33 | 99.3 | 0 | — | % Native American/Alaska Native Population | Percentage of population with race identified as Native American or Alaska Nativ… |
| `AsianP` | `Race_Ethnicity` | percent | **PASS** | 72564 | 128 | 0 | 1.06 | 90.23 | 0 | — | % Asian Population | Percentage of population with race identified as Asian alone |
| `PacIsP` | `Race_Ethnicity` | percent | **PASS** | 72564 | 128 | 0 | 0.03 | 66.88 | 0 | — | % Native Hawaiian & Other PI Population | Percentage of population with race identified as Native Hawaiian and Other Pacif… |
| `MetRm30` | `Access_MOUDs` | other | **PASS** | 53403 | 19289 | 0.042 | 1.952 | 13.08 | — | — | Methadone access 30 minutes (RAAM) | Methadone access 30 minutes (RAAM) |
| `MetRm60` | `Access_MOUDs` | other | **PASS** | 53403 | 19289 | 0.2 | 1.559 | 7.371 | — | — | Methadone access 60 minutes (RAAM) | Methadone access 60 minutes (RAAM) |
| `MetRm90` | `Access_MOUDs` | other | **PASS** | 53403 | 19289 | 0.209 | 1.402 | 5.465 | — | — | Methadone access 90 minutes (RAAM) | Methadone access 90 minutes (RAAM) |

---

### `tract-2010`

Audited columns: **46** | FAIL: **1**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `Age15_44` | `Demographic_Characteristics` | percent | **FAIL** | 72611 | 0 | 0 | 1573 | 2.839e+04 | 72045 | max 2.839e+04 > 100; rows > 100: 72045 | % Population: Age 15-44 | Total population between age 15-44 |
| `SRatio` | `Demographic_Characteristics` | other | **PASS** | 72377 | 234 | 0 | 104.9 | inf | — | — | Sex ratio for the total population (males per 100  |  |
| `SRatio18` | `Demographic_Characteristics` | other | **PASS** | 72448 | 163 | 0 | 93.44 | inf | — | — | Sex ratio among adults aged 18 and older (males pe |  |
| `SRatio65` | `Demographic_Characteristics` | other | **PASS** | 72268 | 343 | 0 | 76.39 | inf | — | — | Sex ratio among seniors aged 65 and older (males p |  |
| `PciE` | `Economic_Characteristics` | integer | **PASS** | 72308 | 303 | 16 | 2.478e+04 | 2.529e+05 | — | — | Per Capita Income | Per capita income for individuals in the past 12 months (in 2018 inflation-adjus… |
| `MedInc` | `Economic_Characteristics` | integer | **PASS** | 72325 | 286 | 2499 | 2.62e+04 | 1.318e+05 | — | — | Median Income | Median income for individuals in the past 12 months (in 2018 inflation-adjusted … |
| `TotPop` | `Demographic_Characteristics` | integer | **PASS** | 72611 | 0 | 0 | 4008 | 3.745e+04 | — | — | Total Population | Total population |
| `WhiteE` | `Race_Ethnicity` | other | **PASS** | 72611 | 0 | 0 | 2910 | 2.898e+04 | — | — | Count White Population | Count persons with race identified as white alone. Estimated count in non-decenn… |
| `TotUnits` | `Housing_Variables` | count | **PASS** | 72611 | 0 | 0 | 1710 | 1.958e+04 | — | — | Total Occupied Housing Units | Count of total occupied housing units |
| `BlackE` | `Race_Ethnicity` | other | **PASS** | 72611 | 0 | 0 | 160 | 1.68e+04 | — | — | Count Black/African American Populationw | Count population with race identified as Black or African American alone. Estima… |
| `AsianE` | `Race_Ethnicity` | other | **PASS** | 72611 | 0 | 0 | 57 | 1.048e+04 | — | — | Count Asian Population | Count population with race identified as Asian alone. Estimated count in non-dec… |
| `HisE` | `Race_Ethnicity` | other | **PASS** | 72611 | 0 | 0 | 158 | 1.014e+04 | — | — | Count Hispanic/Latinx Population | Count persons with ethnicity identified as of Hispanic or Latinx origin. Estimat… |
| `AmIndE` | `Race_Ethnicity` | other | **PASS** | 72611 | 0 | 0 | 15 | 9009 | — | — | Count Native American/Alaska Native Population | Count population with race identified as Native American or Alaska Native alone.… |
| `OtherE` | `Race_Ethnicity` | count | **PASS** | 72611 | 0 | 0 | 74 | 8437 | — | — | Count Other (race) Population | Count of Population with race not mentioned in any of the options above (include… |
| `TotVetPop` | `Veteran_Population` | integer | **PASS** | 72611 | 0 | 0 | 265 | 7027 | — | — | Total Veteran Population | Total Veteran population |
| `TwoRaceE` | `Race_Ethnicity` | other | **PASS** | 72611 | 0 | 0 | 93 | 4378 | — | — | Count Population identifying as two or more races | Count persons identifying as two or more races. Estimated count in non-decennial… |
| `PacIsE` | `Race_Ethnicity` | other | **PASS** | 72611 | 0 | 0 | 1 | 3491 | — | — | Count Native Hawaiian & Other PI Population | Count population with race identified as Native Hawaiian and Other Pacific Islan… |
| `Age15_44P` | `Demographic_Characteristics` | percent | **PASS** | 72448 | 163 | 0 | 39.12 | 100 | 0 | — | % Population: Age 15-44 | Percentage of population below 45 years of age |
| `AmIndP` | `Race_Ethnicity` | percent | **PASS** | 72448 | 163 | 0 | 0.39 | 100 | 0 | — | % Native American/Alaska Native Population | Percentage of population with race identified as Native American or Alaska Nativ… |
| `AsianP` | `Race_Ethnicity` | percent | **PASS** | 72448 | 163 | 0 | 1.47 | 100 | 0 | — | % Asian Population | Percentage of population with race identified as Asian alone |
| `BachelorsP` | `Educational_Characteristics` | percent | **PASS** | 72291 | 320 | 0 | 14.8 | 100 | 0 | — | % Persons aged 25 years and over with a bachelor’s |  |
| `BlackP` | `Race_Ethnicity` | percent | **PASS** | 72448 | 163 | 0 | 3.99 | 100 | 0 | — | % Black/African American Populationw | Percentage of population with race identified as Black or African American alone |
| `DisbP` | `Population_withDisability` | percent | **PASS** | 72259 | 352 | 0 | 11.9 | 100 | 0 | — | % Population with Disability | Percentage of civilian non institutionalized population with a disability |
| `EduHsP` | `Educational_Characteristics` | percent | **PASS** | 72291 | 320 | 0 | 30.03 | 100 | 0 | — | % Population aged 25 years and over whose highest  |  |
| `EduNoHsP` | `Educational_Characteristics` | percent | **PASS** | 72291 | 320 | 0 | 12.59 | 100 | 0 | — | % Population aged 25 years and over with less than |  |
| `GradSclP` | `Educational_Characteristics` | percent | **PASS** | 72291 | 320 | 0 | 7.01 | 100 | 0 | — | % Population aged 25 years and over with a graduat |  |
| `HispP` | `Race_Ethnicity` | percent | **PASS** | 72448 | 163 | 0 | 4.08 | 100 | 0 | — | % Hispanic/Latinx Population | Percentage of population with ethnicity identified as of Hispanic or Latinx orig… |
| `MaleP` | `Demographic_Characteristics` | percent | **PASS** | 72448 | 163 | 0 | 13.5 | 100 | 0 | — | % Population that is Male |  |
| `OtherP` | `Race_Ethnicity` | percent | **PASS** | 72448 | 163 | 0 | 4.74 | 100 | 0 | — | % Other (race) Population | Percentage of Population with race not mentioned in any of the options above (in… |
| `Ovr16P` | `Demographic_Characteristics` | percent | **PASS** | 72448 | 163 | 20 | 79.29 | 100 | 0 | — | % Population over 16 years |  |
| `Ovr18P` | `Demographic_Characteristics` | percent | **PASS** | 72448 | 163 | 9.2 | 76.38 | 100 | 0 | — | % Population over 18 years |  |
| `Ovr21P` | `Demographic_Characteristics` | percent | **PASS** | 72448 | 163 | 0 | 72.43 | 100 | 0 | — | % Population over 21 years |  |
| `Ovr65P` | `Demographic_Characteristics` | percent | **PASS** | 72448 | 163 | 0 | 12.91 | 100 | 0 | — | % Population: Age 65+ | Percentage of population over 65 |
| `PovP` | `Economic_Characteristics` | percent | **PASS** | 72223 | 388 | 0 | 12.56 | 100 | 0 | — | Poverty % | Number of individuals earning below the poverty income threshold as a percentage… |
| `SomeCollegeP` | `Educational_Characteristics` | percent | **PASS** | 72291 | 320 | 0 | 16.94 | 100 | 0 | — | % Population 25 years and over with some college,  |  |
| `TwoRaceP` | `Race_Ethnicity` | percent | **PASS** | 72448 | 163 | 0 | 2.38 | 100 | 0 | — | % Population identifying as two or more races |  |
| `UnempP` | `Economic_Characteristics` | percent | **PASS** | 72260 | 351 | 0 | 7.73 | 100 | 0 | — | Unemployment % | The number of unemployed individuals as a percentage of the civilian labor force |
| `VacantP` | `Housing_Variables` | percent | **PASS** | 72192 | 419 | 0 | 9.32 | 100 | 0 | — | Vacant Housing Units % | Percentage of vacant housing units |
| `VetP` | `Veteran_Population` | percent | **PASS** | 72332 | 279 | 0 | 9.22 | 100 | 0 | — | % Veteran Population | Percent of population that are veterans |
| `WhiteP` | `Race_Ethnicity` | percent | **PASS** | 72448 | 163 | 0 | 80.83 | 100 | 0 | — | % White Population | Percentage of population with race identified as white alone |
| `PacIsP` | `Race_Ethnicity` | percent | **PASS** | 72448 | 163 | 0 | 0.03 | 85.88 | 0 | — | % Native Hawaiian & Other PI Population | Percentage of population with race identified as Native Hawaiian and Other Pacif… |
| `FemP` | `Demographic_Characteristics` | percent | **PASS** | 72448 | 163 | 0 | 12.81 | 80 | 0 | — | % Population that is Female |  |
| `MetRm30` | `Access_MOUDs` | other | **PASS** | 53369 | 19242 | 0.042 | 1.952 | 13.08 | — | — | Methadone access 30 minutes (RAAM) | Methadone access 30 minutes (RAAM) |
| `MetRm60` | `Access_MOUDs` | other | **PASS** | 53369 | 19242 | 0.2 | 1.559 | 7.371 | — | — | Methadone access 60 minutes (RAAM) | Methadone access 60 minutes (RAAM) |
| `MetRm90` | `Access_MOUDs` | other | **PASS** | 53369 | 19242 | 0.209 | 1.402 | 5.465 | — | — | Methadone access 90 minutes (RAAM) | Methadone access 90 minutes (RAAM) |
| `GiniCoeff` | `Foreclosure_Rate` | other | **PASS** | 72092 | 519 | 0.0122 | 0.4079 | 0.9196 | — | — | Income Inequality (Gini Coefficient) | Income Inequality (Gini Coefficient) |

---

### `tract-2018`

Audited columns: **77** | FAIL: **4**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `Ovr65` | `Demographic_Characteristics` | percent | **FAIL** | 72615 | 0 | 0 | 608 | 3.107e+04 | 70841 | max 3.107e+04 > 100; rows > 100: 70841 | % Population: Age 65+ | Percentage of population between ages of 15 & 24 |
| `Age15_44` | `Demographic_Characteristics` | percent | **FAIL** | 72615 | 0 | 0 | 1580 | 3.063e+04 | 72039 | max 3.063e+04 > 100; rows > 100: 72039 | % Population: Age 15-44 | Total population between age 15-44 |
| `SocCapInd` | `Social_Capital` | other | **FAIL** | 72175 | 440 | -0.87 | -0.02 | 50.06 | — | negative values: 36961 | Social Capital Index | Composite index of LngTermP, LibPerCap, RlgPerCap |
| `Ndvi` | `Greenspace_Measures` | other | **FAIL** | 71826 | 789 | -0.06 | 0.13 | 0.38 | — | negative values: 171 | NDVI Average | Average normalized difference vegetation index, a measure of greenness used to d… |
| `AlcPerCap` | `Alcohol_Outlet_Density` | other | **PASS** | 25453 | 47162 | 0 | 0 | inf | — | — | Alcohol Outlets per Capita | Number of alcohol outlets per capita |
| `SRatio` | `Demographic_Characteristics` | other | **PASS** | 72335 | 280 | 0 | 96.49 | inf | — | — | Sex ratio for the total population (males per 100  |  |
| `SRatio18` | `Demographic_Characteristics` | other | **PASS** | 72333 | 282 | 0 | 94.1 | inf | — | — | Sex ratio among adults aged 18 and older (males pe |  |
| `SRatio65` | `Demographic_Characteristics` | other | **PASS** | 72070 | 545 | 0 | 80.17 | inf | — | — | Sex ratio among seniors aged 65 and older (males p |  |
| `PciE` | `Economic_Characteristics` | integer | **PASS** | 72284 | 331 | 42 | 2.856e+04 | 2.271e+05 | — | — | Per Capita Income | Per capita income for individuals in the past 12 months (in 2018 inflation-adjus… |
| `UnitDens` | `Housing_Variables` | other | **PASS** | 72613 | 2 | 0 | 945.7 | 1.931e+05 | — | — | Housing Unit Density | Number of housing units per square mile of land area |
| `MedInc` | `Economic_Characteristics` | integer | **PASS** | 72248 | 367 | 2499 | 2.945e+04 | 1.479e+05 | — | — | Median Income | Median income for individuals in the past 12 months (in 2018 inflation-adjusted … |
| `AreaSqMi` | `Alcohol_Outlet_Density` | other | **PASS** | 72615 | 0 | 0 | 1.89 | 8.555e+04 | — | — | Land Area (Square Miles) | Land area of geography in sq miles |
| `TotPop` | `Demographic_Characteristics` | integer | **PASS** | 72615 | 0 | 0 | 4134 | 7.027e+04 | — | — | Total Population | Total population |
| `TotPopHh` | `Household_Characteristics` | integer | **PASS** | 72615 | 0 | 0 | 4027 | 7.01e+04 | — | — | Total Population in Households | Total number of people in households |
| `Ovr16` | `Demographic_Characteristics` | other | **PASS** | 72606 | 9 | 0 | 3314 | 4.773e+04 | — | — | Count persons over 16 years |  |
| `Ovr18` | `Demographic_Characteristics` | other | **PASS** | 72615 | 0 | 0 | 3209 | 4.485e+04 | — | — | Count persons over 18 years |  |
| `WhiteE` | `Race_Ethnicity` | other | **PASS** | 72615 | 0 | 0 | 3014 | 4.398e+04 | — | — | Count White Population | Count persons with race identified as white alone. Estimated count in non-decenn… |
| `Ovr21` | `Demographic_Characteristics` | other | **PASS** | 72615 | 0 | 0 | 2762 | 3.897e+04 | — | — | Count persons over 21 years |  |
| `HisE` | `Race_Ethnicity` | other | **PASS** | 72615 | 0 | 0 | 300 | 3.145e+04 | — | — | Count Hispanic/Latinx Population | Count persons with ethnicity identified as of Hispanic or Latinx origin. Estimat… |
| `TotWrkE` | `Employment_Trends` | count | **PASS** | 72606 | 9 | 0 | 1938 | 3.097e+04 | — | — | Count of Working Population | Estimated count of working population |
| `TotUnits` | `Housing_Variables` | count | **PASS** | 72615 | 0 | 0 | 1755 | 2.644e+04 | — | — | Total Occupied Housing Units | Count of total occupied housing units |
| `BlackE` | `Race_Ethnicity` | other | **PASS** | 72615 | 0 | 0 | 175 | 1.705e+04 | — | — | Count Black/African American Populationw | Count population with race identified as Black or African American alone. Estima… |
| `AsianE` | `Race_Ethnicity` | other | **PASS** | 72615 | 0 | 0 | 63 | 1.524e+04 | — | — | Count Asian Population | Count population with race identified as Asian alone. Estimated count in non-dec… |
| `EssnWrkE` | `Employment_Trends` | count | **PASS** | 72606 | 9 | 0 | 859 | 1.119e+04 | — | — | Count of Essential Workers | Estimated count of population employed in essential occupations. |
| `AmIndE` | `Race_Ethnicity` | other | **PASS** | 72615 | 0 | 0 | 2 | 9783 | — | — | Count Native American/Alaska Native Population | Count population with race identified as Native American or Alaska Native alone.… |
| `TotVetPop` | `Veteran_Population` | integer | **PASS** | 72615 | 0 | 0 | 214 | 8281 | — | — | Total Veteran Population | Total Veteran population |
| `OtherE` | `Race_Ethnicity` | count | **PASS** | 72615 | 0 | 0 | 50 | 7703 | — | — | Count Other (race) Population | Count of Population with race not mentioned in any of the options above (include… |
| `TwoRaceE` | `Race_Ethnicity` | other | **PASS** | 72615 | 0 | 0 | 96 | 4265 | — | — | Count Population identifying as two or more races | Count persons identifying as two or more races. Estimated count in non-decennial… |
| `PacIsE` | `Race_Ethnicity` | other | **PASS** | 72615 | 0 | 0 | 0 | 3625 | — | — | Count Native Hawaiian & Other PI Population | Count population with race identified as Native Hawaiian and Other Pacific Islan… |
| `ForDqTot` | `Foreclosure_Rate` | other | **PASS** | 51605 | 21010 | 0 | 53 | 986 | — | — | Foreclosure & Delinquency Count | Estimated number of mortgages to start foreclosure process or be seriously delin… |
| `AlcDens` | `Alcohol_Outlet_Density` | other | **PASS** | 25453 | 47162 | 0 | 0.76 | 120.5 | — | — | Alcohol Outlets Density | Number of alcohol outlets per square mile |
| `Age15_44P` | `Demographic_Characteristics` | percent | **PASS** | 72335 | 280 | 0 | 38.25 | 100 | 0 | — | % Population: Age 15-44 | Percentage of population below 45 years of age |
| `AmIndP` | `Race_Ethnicity` | percent | **PASS** | 72335 | 280 | 0 | 0.06 | 100 | 0 | — | % Native American/Alaska Native Population | Percentage of population with race identified as Native American or Alaska Nativ… |
| `AsianP` | `Race_Ethnicity` | percent | **PASS** | 72335 | 280 | 0 | 1.58 | 100 | 0 | — | % Asian Population | Percentage of population with race identified as Asian alone |
| `BachelorsP` | `Educational_Characteristics` | percent | **PASS** | 72325 | 290 | 0 | 16.65 | 100 | 0 | — | % Persons aged 25 years and over with a bachelor’s |  |
| `BlackP` | `Race_Ethnicity` | percent | **PASS** | 72335 | 280 | 0 | 4.28 | 100 | 0 | — | % Black/African American Populationw | Percentage of population with race identified as Black or African American alone |
| `DisbP` | `Population_withDisability` | percent | **PASS** | 72247 | 368 | 0 | 12.5 | 100 | 0 | — | % Population with Disability | Percentage of civilian non institutionalized population with a disability |
| `EduHsP` | `Educational_Characteristics` | percent | **PASS** | 72325 | 290 | 0 | 28.56 | 100 | 0 | — | % Population aged 25 years and over whose highest  |  |
| `EduNoHsP` | `Educational_Characteristics` | percent | **PASS** | 72325 | 290 | 0 | 10.07 | 100 | 0 | — | % Population aged 25 years and over with less than |  |
| `EngProf` | `Educational_Characteristics` | other | **PASS** | 72335 | 280 | 10.98 | 96.48 | 100 | — | — | Proportion of the population aged 5+ who speak a l |  |
| `EssnWrkP` | `Employment_Trends` | percent | **PASS** | 72230 | 385 | 0 | 47.87 | 100 | 0 | — | Essential Workers % | Percentage of population employed in essential occupations. |
| `FemP` | `Demographic_Characteristics` | percent | **PASS** | 72335 | 280 | 0 | 50.89 | 100 | 0 | — | % Population that is Female |  |
| `GradSclP` | `Educational_Characteristics` | percent | **PASS** | 72325 | 290 | 0 | 8.36 | 100 | 0 | — | % Population aged 25 years and over with a graduat |  |
| `HghRskP` | `Employment_Trends` | percent | **PASS** | 72230 | 385 | 0 | 18.38 | 100 | 0 | — | Employed % - High Risk of Injury | Percentage of population employed in following industries: agriculture, forestry… |
| `HispP` | `Race_Ethnicity` | percent | **PASS** | 72335 | 280 | 0 | 7.47 | 100 | 0 | — | % Hispanic/Latinx Population | Percentage of population with ethnicity identified as of Hispanic or Latinx orig… |
| `HltCrP` | `Employment_Trends` | percent | **PASS** | 72230 | 385 | 0 | 13.62 | 100 | 0 | — | Employed % - Health Care | Percentage of population employed in health care and social assistance industrie… |
| `LngTermP` | `Housing_Variables` | percent | **PASS** | 72175 | 440 | 0 | 25.47 | 100 | 0 | — | Long-Term Occupancy % | Percentage of population who moved into their current housing more than 20 years… |
| `MaleP` | `Demographic_Characteristics` | percent | **PASS** | 72335 | 280 | 0 | 49.11 | 100 | 0 | — | % Population that is Male |  |
| `MobileP` | `Housing_Variables` | percent | **PASS** | 72194 | 421 | 0 | 0.68 | 100 | 0 | — | Mobile Homes % | Percentage of total housing units categorized as mobile housing structures |
| `OtherP` | `Race_Ethnicity` | percent | **PASS** | 72335 | 280 | 0 | 4.64 | 100 | 0 | — | % Other (race) Population | Percentage of Population with race not mentioned in any of the options above (in… |
| `Ovr16P` | `Demographic_Characteristics` | percent | **PASS** | 72326 | 289 | 28.72 | 80.41 | 100 | 0 | — | % Population over 16 years |  |
| `Ovr18P` | `Demographic_Characteristics` | percent | **PASS** | 72335 | 280 | 12.38 | 77.78 | 100 | 0 | — | % Population over 18 years |  |
| `Ovr21P` | `Demographic_Characteristics` | percent | **PASS** | 72335 | 280 | 0 | 66.94 | 100 | 0 | — | % Population over 21 years |  |
| `Ovr65P` | `Demographic_Characteristics` | percent | **PASS** | 72335 | 280 | 0 | 15.24 | 100 | 0 | — | % Population: Age 65+ | Percentage of population over 65 |
| `PovP` | `Economic_Characteristics` | percent | **PASS** | 72200 | 415 | 0 | 12 | 100 | 0 | — | Poverty % | Number of individuals earning below the poverty income threshold as a percentage… |
| `RentalP` | `Housing_Variables` | percent | **PASS** | 72175 | 440 | 0 | 12.07 | 100 | 0 | — | Rentals % | Percentage of occupied housing units that are rented |
| `RetailP` | `Employment_Trends` | percent | **PASS** | 72230 | 385 | 0 | 10.99 | 100 | 0 | — | Employed % - Retail | Percentage of population employed in retail trade industry |
| `SomeCollegeP` | `Educational_Characteristics` | percent | **PASS** | 72325 | 290 | 0 | 17.31 | 100 | 0 | — | % Population 25 years and over with some college,  |  |
| `UnempP` | `Economic_Characteristics` | percent | **PASS** | 72236 | 379 | 0 | 5.3 | 100 | 0 | — | Unemployment % | The number of unemployed individuals as a percentage of the civilian labor force |
| `VacantP` | `Housing_Variables` | percent | **PASS** | 72194 | 421 | 0 | 8.99 | 100 | 0 | — | Vacant Housing Units % | Percentage of vacant housing units |
| `VetP` | `Veteran_Population` | percent | **PASS** | 72330 | 285 | 0 | 7.21 | 100 | 0 | — | % Veteran Population | Percent of population that are veterans |
| `WhiteP` | `Race_Ethnicity` | percent | **PASS** | 72335 | 280 | 0 | 80.93 | 100 | 0 | — | % White Population | Percentage of population with race identified as white alone |
| `NonRelNfhhP` | `Household_Characteristics` | percent | **PASS** | 72095 | 520 | 0 | 18.63 | 85.41 | 0 | — | % Nonrelatives in Non-family Households | Percent of people living in non-family households that are not related |
| `NonRelFhhP` | `Household_Characteristics` | percent | **PASS** | 72124 | 491 | 0 | 2.49 | 83.24 | 0 | — | % Nonrelatives in Family Households | Percent of people living in family households that are not related to family |
| `PacIsP` | `Race_Ethnicity` | percent | **PASS** | 72335 | 280 | 0 | 0 | 76.22 | 0 | — | % Native Hawaiian & Other PI Population | Percentage of population with race identified as Native Hawaiian and Other Pacif… |
| `ForDqP` | `Foreclosure_Rate` | percent | **PASS** | 51619 | 20996 | 0 | 9.9 | 54.8 | 0 | — | Foreclosure & Delinquency % | Estimated percent of mortgages to start foreclosure process or be seriously deli… |
| `AlcTot` | `Alcohol_Outlet_Density` | integer | **PASS** | 25453 | 47162 | 1 | 1 | 39 | — | — | Total Alcohol Outlets | Total number of alcohol outlets |
| `SviSmryRnk` | `Social_Vulnerability_Indices` | other | **PASS** | 72121 | 494 | 0 | 0.5 | 1 | — | — | Social Vulnerability Index (SVI) Summary Ranking | Overall summary ranking |
| `SviTh1` | `Social_Vulnerability_Indices` | other | **PASS** | 72149 | 466 | 0 | 0.5 | 1 | — | — | Social Vulnerability Index (SVI) 1 | SVI Ranking, Theme 1: Socioeconomic |
| `SviTh2` | `Social_Vulnerability_Indices` | other | **PASS** | 72247 | 368 | 0 | 0.5 | 1 | — | — | Social Vulnerability Index (SVI) 2 | SVI Ranking, Theme 2: Household Composition & Disability |
| `SviTh3` | `Social_Vulnerability_Indices` | other | **PASS** | 72335 | 280 | 0 | 0.5 | 1 | — | — | Social Vulnerability Index (SVI) 3 | SVI Ranking, Theme 3: Minority Status & Language |
| `SviTh4` | `Social_Vulnerability_Indices` | other | **PASS** | 72175 | 440 | 0 | 0.5 | 1 | — | — | Social Vulnerability Index (SVI) 4 | SVI Ranking, Theme 4: Housing Type & Transportation |
| `GiniCoeff` | `Foreclosure_Rate` | other | **PASS** | 72090 | 525 | 0.01 | 0.42 | 0.89 | — | — | Income Inequality (Gini Coefficient) | Income Inequality (Gini Coefficient) |
| `ChildrenP` | `Demographic_Characteristics` | percent | **WARN** | 72335 | 280 | 0 | 0.22 | 0.88 | 0 | values look like 0–1 proportion; registry title implies percent 0–100 | Children % | Percentage of population under age 18 |
| `RlgPerCap` | `Social_Capital` | other | **PASS** | 72175 | 440 | 0 | 0 | 0.45 | — | — | Religious institutions per capita | Religious institutions per capita by census tract |
| `LibPerCap` | `Social_Capital` | other | **PASS** | 72175 | 440 | 0 | 0 | 0.33 | — | — | Libraries per Capita | Libraries per capita by census tract |
| `MedHsgTen` | `Social_Capital` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Median Housing Tenure | Median time period occupant moved into housing unit by tract |

---

### `tract-2019`

Audited columns: **4** | FAIL: **0**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `RxCntDr` | `Access_Pharmacies` | count | **PASS** | 72615 | 0 | 0 | 101 | 3431 | — | — | Count of Pharmacies (30-min drive) | Count of pharmacies within a 30-minute driving threshold |
| `RxTmDr` | `Access_Pharmacies` | time_minutes | **WARN** | 72598 | 17 | 0 | 1.56 | 3212 | — | max minutes 3212 > 1440 | Driving Time (min) to nearest Pharmacy | Driving time from tract/zip origin centroid to the nearest tract/zip pharmacy de… |
| `RxMinDis` | `Access_Pharmacies` | distance_miles | **WARN** | 72615 | 0 | 0 | 1.06 | 1125 | — | max miles 1125 > 500 | Distance (mi) to nearest Pharmacy | Euclidean distance* from tract/zip centroid to nearest pharmacy, in miles |
| `NoIntP` | `Internet_Access` | percent | **PASS** | 72173 | 442 | 0 | 13.22 | 100 | 0 | — | Households without Internet Access % | Percentage of Households without Internet access |

---

### `tract-2020`

Audited columns: **121** | FAIL: **1**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `RentalP` | `Housing_Variables` | percent | **FAIL** | 83351 | 12469 | 0 | 74.7 | 950 | 29557 | max 950 > 100; rows > 100: 29557 | Rentals % | Percentage of occupied housing units that are rented |
| `UnitDens` | `Housing_Variables` | other | **PASS** | 84079 | 11741 | 0 | 901.9 | inf | — | — | Housing Unit Density | Number of housing units per square mile of land area |
| `PciE` | `Economic_Characteristics` | integer | **PASS** | 83546 | 12274 | 14 | 3.099e+04 | 4.896e+05 | — | — | Per Capita Income | Per capita income for individuals in the past 12 months (in 2018 inflation-adjus… |
| `MedInc` | `Economic_Characteristics` | integer | **PASS** | 83359 | 12461 | 2499 | 3.81e+04 | 2.5e+05 | — | — | Median Income | Median income for individuals in the past 12 months (in 2018 inflation-adjusted … |
| `SRatio` | `Demographic_Characteristics` | other | **PASS** | 83498 | 12322 | 0.2 | 96.7 | 2.43e+05 | — | — | Sex ratio for the total population (males per 100  |  |
| `SRatio18` | `Demographic_Characteristics` | other | **PASS** | 83494 | 12326 | 0.2 | 94.5 | 2.43e+05 | — | — | Sex ratio among adults aged 18 and older (males pe |  |
| `TotPop` | `Demographic_Characteristics` | integer | **PASS** | 84414 | 11406 | 0 | 3719 | 3.937e+04 | — | — | Total Population | Total population |
| `SRatio65` | `Demographic_Characteristics` | other | **PASS** | 82649 | 13171 | 1.6 | 81 | 2.47e+04 | — | — | Sex ratio among seniors aged 65 and older (males p |  |
| `TotPopHh` | `Household_Characteristics` | integer | **PASS** | 84414 | 11406 | 0 | 3634 | 2.342e+04 | — | — | Total Population in Households | Total number of people in households |
| `TotVetPop` | `Veteran_Population` | integer | **PASS** | 84414 | 11406 | 0 | 2883 | 1.545e+04 | — | — | Total Veteran Population | Total Veteran population |
| `TotUnits` | `Housing_Variables` | count | **PASS** | 84414 | 11406 | 0 | 1587 | 1.304e+04 | — | — | Total Occupied Housing Units | Count of total occupied housing units |
| `TotWrkE` | `Employment_Trends` | count | **PASS** | 84414 | 11406 | 0 | 1755 | 9758 | — | — | Count of Working Population | Estimated count of working population |
| `HsdTot` | `Household_Characteristics` | other | **PASS** | 84414 | 11406 | 0 | 1402 | 8078 | — | — | Total households |  |
| `NaltTmWk` | `Access_MOUDs` | time_minutes | **WARN** | 61244 | 34576 | 0 | 49.74 | 7923 | — | max minutes 7923 > 1440 | Walking Time (min) to nearest Naltrexone Provider | Walking time (minutes) to nearest naltrexone provider |
| `BupTmWk` | `Access_MOUDs` | time_minutes | **WARN** | 68972 | 26848 | 0 | 28.59 | 5504 | — | max minutes 5504 > 1440 | Walking Time (min) to nearest Buprenorphine Provid | Walking time (minutes) to nearest buprenorphine provider |
| `SutTmDr` | `Access_SubstanceUseTreatment` | time_minutes | **WARN** | 72595 | 23225 | 0 | 6.72 | 3767 | — | max minutes 3767 > 1440 | Driving time (min) to Substance Use Treatment (SUT | Driving time from tract/zip origin centroid to the nearest tract/zip SUT destina… |
| `HospTmDr` | `Access_Hospitals` | time_minutes | **WARN** | 72607 | 23213 | 0 | 8.44 | 3212 | — | max minutes 3212 > 1440 | Driving time (min) to nearest Hospital | Driving time from tract/zip origin centroid to the nearest tract/zip hospital de… |
| `MhTmDr` | `Access_Mental_Health` | time_minutes | **WARN** | 72592 | 23228 | 0 | 7.42 | 3212 | — | max minutes 3212 > 1440 | Driving Time (min) to nearest Mental Health Provid | Driving time from tract/zip origin centroid to the nearest tract/zip mental heal… |
| `NaltTmBk` | `Access_MOUDs` | time_minutes | **WARN** | 69953 | 25867 | 0 | 21.34 | 2933 | — | max minutes 2933 > 1440 | Biking Time (min) to nearest Naltrexone Provider | Biking time (minutes) to nearest naltrexone provider |
| `BupCntDr30` | `Access_MOUDs` | time_minutes | **WARN** | 72615 | 23205 | 0 | 76 | 2646 | — | max minutes 2646 > 1440 | Count of Buprenorphine Providers (30-min drive) | Count of Buprenorphine providers in 30 minute drive time threshold |
| `MetTmWk` | `Access_MOUDs` | time_minutes | **WARN** | 42852 | 52968 | 0 | 75.19 | 2382 | — | max minutes 2382 > 1440 | Walking Time (min) to nearest Methadone Provider | Walking time (minutes) to nearest methadone provider |
| `MetTmBk` | `Access_MOUDs` | time_minutes | **WARN** | 64065 | 31755 | 0 | 41.8 | 1734 | — | max minutes 1734 > 1440 | Biking Time (min) to nearest Methadone Provider | Biking time (minutes) to nearest methadone provider |
| `BupCntBk60` | `Access_MOUDs` | time_minutes | **WARN** | 72615 | 23205 | 0 | 25 | 1554 | — | max minutes 1554 > 1440 | Count of Buprenorphine Providers (60-min bike) | Count of buprenorphine providers in 60 minute biking time threshold |
| `BupTmBk` | `Access_MOUDs` | time_minutes | **WARN** | 71905 | 23915 | 0 | 11.65 | 1441 | — | max minutes 1441 > 1440 | Biking Time (min) to nearest Buprenorphine Provide | Biking time (minutes) to nearest buprenorphine provider |
| `MetTmDr` | `Access_MOUDs` | time_minutes | **PASS** | 70215 | 25605 | 0 | 14.57 | 1218 | — | — | Driving Time (min) to nearest Methadone Provider | Driving time (minutes) to nearest methadone provider |
| `NaltTmDr` | `Access_MOUDs` | time_minutes | **PASS** | 71853 | 23967 | 0 | 8.03 | 1212 | — | — | Driving Time (min) to nearest Naltrexone Provider | Driving time (minutes) to nearest naltrexone provider |
| `BupTmDr` | `Access_MOUDs` | time_minutes | **PASS** | 72123 | 23697 | 0 | 4.72 | 1211 | — | — | Driving Time (min) to nearest Buprenorphine Provid | Driving time (minutes) to nearest buprenorphine provider |
| `BupCntBk30` | `Access_MOUDs` | time_minutes | **PASS** | 72615 | 23205 | 0 | 6 | 893 | — | — | Count of Buprenorphine Providers (30-min bike) | Count of buprenorphine providers in 30 minute biking time threshold |
| `BupCntWk60` | `Access_MOUDs` | time_minutes | **PASS** | 72615 | 23205 | 0 | 3 | 835 | — | — | Count of Buprenorphine Providers (60-min walk) | Count of buprenorphine providers in 60 minute walking time threshold |
| `HospMinDis` | `Access_Hospitals` | distance_miles | **WARN** | 72615 | 23205 | 0.02 | 3.36 | 707 | — | max miles 707 > 500 | Distance (mi) to nearest Hospital | Euclidean distance* from tract/zip centroid to nearest hospital, in miles |
| `FqhcTmDr` | `Access_FQHCs` | time_minutes | **PASS** | 72577 | 23243 | 0 | 8.13 | 667.4 | — | — | Driving time (min) to nearest Federally Qualified  | Driving time from tract/zip origin centroid to the nearest tract/zip FQHC destin… |
| `MhMinDis` | `Access_Mental_Health` | distance_miles | **WARN** | 72615 | 23205 | 0 | 2.88 | 579.9 | — | max miles 579.9 > 500 | Distance (mi) to nearest Mental Health Provider | Euclidean distance* from tract/zip centroid to nearest mental health provider, i… |
| `FqhcMinDis` | `Access_FQHCs` | distance_miles | **WARN** | 72615 | 23205 | 0 | 3.37 | 531.6 | — | max miles 531.6 > 500 | Distance (mi) to nearest Federally Qualified Healt | Euclidean distance* from tract/zip centroid to nearest Federally Qualified Healt… |
| `FqhcCntDr` | `Access_FQHCs` | count | **PASS** | 72615 | 23205 | 0 | 13 | 521 | — | — | Count of Federally Qualified Health Centers (FQHCs | Count of Federally Qualified Health Centers (FQHCs) within a 30-minute driving t… |
| `SutMinDis` | `Access_SubstanceUseTreatment` | distance_miles | **PASS** | 72606 | 23214 | 0 | 2.01 | 376.4 | — | — | Distance (mi) to Substance Use Treatment (SUT) fac | Euclidean distance* from tract/zip centroid to nearest SUT service location, in … |
| `BupCntWk30` | `Access_MOUDs` | time_minutes | **PASS** | 72615 | 23205 | 0 | 0 | 376 | — | — | Count of Buprenorphine Providers (30-min walk) | Count of buprenorphine providers in 30 minute walking time threshold |
| `MetMinDis` | `Access_MOUDs` | distance_miles | **PASS** | 72126 | 23694 | 0.02 | 7.28 | 372.6 | — | — | Distance (mi) to nearest Methadone Provider | Euclidean distance (miles) to nearest methadone provider |
| `SutCntDr` | `Access_SubstanceUseTreatment` | count | **PASS** | 72615 | 23205 | 0 | 20 | 371 | — | — | Count of Substance Use Treatment (SUT) facility (3 | Count of SUT services within a 30-minute driving threshold |
| `MhCntDr` | `Access_Mental_Health` | count | **PASS** | 72615 | 23205 | 0 | 14 | 365 | — | — | Count of Mental Health Providers (30-min drive) | Count of MH providers within a 30-minute driving threshold |
| `NaltCntDr30` | `Access_MOUDs` | time_minutes | **PASS** | 72615 | 23205 | 0 | 13 | 249 | — | — | Count of Naltrexone Providers (30-min drive) | Count of naltrexone providers in 30 minute drive time threshold |
| `NaltMinDis` | `Access_MOUDs` | distance_miles | **PASS** | 72126 | 23694 | 0.01 | 3.15 | 224.6 | — | — | Distance (mi) to nearest Naltrexone Provider | Euclidean distance (miles) to nearest naltrexone/Vivitrol provider |
| `NaltCntBk60` | `Access_MOUDs` | time_minutes | **PASS** | 72615 | 23205 | 0 | 5 | 151 | — | — | Count of Naltrexone Providers (60-min bike) | Count of naltrexone providers in 60 minute biking time threshold |
| `BupMinDis` | `Access_MOUDs` | distance_miles | **PASS** | 72126 | 23694 | 0 | 1.7 | 139 | — | — | Distance (mi) to nearest Buprenorphine Provider | Euclidean distance (miles) to nearest buprenorphine provider |
| `MoudMinDis` | `Access_MOUDs` | distance_miles | **PASS** | 72126 | 23694 | 0 | 1.55 | 138.4 | — | — | Distance (mi) to nearest MOUD (any) | Euclidean distance (miles) to nearest MOUD (all types) |
| `HospCntDr` | `Access_Hospitals` | count | **PASS** | 72615 | 23205 | 0 | 9 | 111 | — | — | Count of Hospitals (30-min drive) | Count of hospitals within a 30-minute driving threshold |
| `AmIndP` | `Race_Ethnicity` | percent | **PASS** | 83598 | 12222 | 0 | 0 | 100 | 0 | — | % Native American/Alaska Native Population | Percentage of population with race identified as Native American or Alaska Nativ… |
| `BachelorsP` | `Educational_Characteristics` | percent | **PASS** | 83576 | 12244 | 0 | 17.7 | 100 | 0 | — | % Persons aged 25 years and over with a bachelor’s |  |
| `BlackP` | `Race_Ethnicity` | percent | **PASS** | 83598 | 12222 | 0 | 4.2 | 100 | 0 | — | % Black/African American Populationw | Percentage of population with race identified as Black or African American alone |
| `DisbP` | `Population_withDisability` | percent | **PASS** | 83454 | 12366 | 0 | 12.4 | 100 | 0 | — | % Population with Disability | Percentage of civilian non institutionalized population with a disability |
| `DivrcdP` | `Marital_Status` | percent | **PASS** | 83576 | 12244 | 0 | 9 | 100 | 0 | — | % Males 15 years and over who are divorced |  |
| `EduHsP` | `Educational_Characteristics` | percent | **PASS** | 83576 | 12244 | 0 | 27.7 | 100 | 0 | — | % Population aged 25 years and over whose highest  |  |
| `EduNoHsP` | `Educational_Characteristics` | percent | **PASS** | 83576 | 12244 | 0 | 9 | 100 | 0 | — | % Population aged 25 years and over with less than |  |
| `EssnWrkP` | `Employment_Trends` | percent | **PASS** | 83451 | 12369 | 0 | 46.9 | 100 | 0 | — | Essential Workers % | Percentage of population employed in essential occupations. |
| `FemP` | `Demographic_Characteristics` | percent | **PASS** | 83598 | 12222 | 0 | 50.8 | 100 | 0 | — | % Population that is Female |  |
| `GradSclP` | `Educational_Characteristics` | percent | **PASS** | 83576 | 12244 | 0 | 9 | 100 | 0 | — | % Population aged 25 years and over with a graduat |  |
| `HghRskP` | `Employment_Trends` | percent | **PASS** | 83451 | 12369 | 0 | 18.3 | 100 | 0 | — | Employed % - High Risk of Injury | Percentage of population employed in following industries: agriculture, forestry… |
| `HhldFA` | `Household_Characteristics` | percent | **PASS** | 83351 | 12469 | 0 | 14.1 | 100 | 0 | — | % Female householder with no spouse/partner living |  |
| `HhldFS` | `Household_Characteristics` | percent | **PASS** | 83351 | 12469 | 0 | 6.5 | 100 | 0 | — | % Female householder 65 years and over living alon |  |
| `HhldMA` | `Household_Characteristics` | percent | **PASS** | 83351 | 12469 | 0 | 11.5 | 100 | 0 | — | % Male householder with no spouse/partner living a |  |
| `HhldMS` | `Household_Characteristics` | percent | **PASS** | 83351 | 12469 | 0 | 3 | 100 | 0 | — | % Male householder 65 years and over living alone |  |
| `HisP` | `Race_Ethnicity` | percent | **PASS** | 83598 | 12222 | 0 | 92.1 | 100 | 0 | — | % Population with ethnicity identified as of Hispa |  |
| `HltCrP` | `Employment_Trends` | percent | **PASS** | 83451 | 12369 | 0 | 13.5 | 100 | 0 | — | Employed % - Health Care | Percentage of population employed in health care and social assistance industrie… |
| `HsdTypCo` | `Household_Characteristics` | percent | **PASS** | 83351 | 12469 | 0 | 5.7 | 100 | 0 | — | % Cohabiting couple household |  |
| `HsdTypM` | `Household_Characteristics` | percent | **PASS** | 83351 | 12469 | 0 | 48.8 | 100 | 0 | — | % Married-couple household  |  |
| `LngTermP` | `Housing_Variables` | percent | **PASS** | 83351 | 12469 | 0 | 21.9 | 100 | 0 | — | Long-Term Occupancy % | Percentage of population who moved into their current housing more than 20 years… |
| `MaleP` | `Demographic_Characteristics` | percent | **PASS** | 83598 | 12222 | 0 | 49.2 | 100 | 0 | — | % Population that is Male |  |
| `MobileP` | `Housing_Variables` | percent | **PASS** | 83372 | 12448 | 0 | 0.6 | 100 | 0 | — | Mobile Homes % | Percentage of total housing units categorized as mobile housing structures |
| `MrrdP` | `Marital_Status` | percent | **PASS** | 83576 | 12244 | 0 | 50.9 | 100 | 0 | — | % Males aged 15 or older who are married and livin |  |
| `NvMrrdP` | `Marital_Status` | percent | **PASS** | 83576 | 12244 | 0 | 34.2 | 100 | 0 | — | % Males aged 15 or older who never got married |  |
| `OccupantP` | `Household_Characteristics` | percent | **PASS** | 83372 | 12448 | 0 | 91.7 | 100 | 0 | — | % Occupied housing units |  |
| `Ovr16P` | `Demographic_Characteristics` | percent | **PASS** | 83598 | 12222 | 30.8 | 80.7 | 100 | 0 | — | % Population over 16 years |  |
| `Ovr18P` | `Demographic_Characteristics` | percent | **PASS** | 83598 | 12222 | 0 | 78.1 | 100 | 0 | — | % Population over 18 years |  |
| `Ovr21P` | `Demographic_Characteristics` | percent | **PASS** | 83598 | 12222 | 0 | 74.5 | 100 | 0 | — | % Population over 21 years |  |
| `Ovr62P` | `Demographic_Characteristics` | percent | **PASS** | 83598 | 12222 | 0 | 19.5 | 100 | 0 | — | % Population over 62 years |  |
| `Ovr65P` | `Demographic_Characteristics` | percent | **PASS** | 83598 | 12222 | 0 | 15.7 | 100 | 0 | — | % Population: Age 65+ | Percentage of population over 65 |
| `PovP` | `Economic_Characteristics` | percent | **PASS** | 83400 | 12420 | 0 | 10.6 | 100 | 0 | — | Poverty % | Number of individuals earning below the poverty income threshold as a percentage… |
| `RetailP` | `Employment_Trends` | percent | **PASS** | 83451 | 12369 | 0 | 10.5 | 100 | 0 | — | Employed % - Retail | Percentage of population employed in retail trade industry |
| `SomeCollegeP` | `Educational_Characteristics` | percent | **PASS** | 83576 | 12244 | 0 | 20.3 | 100 | 0 | — | % Population 25 years and over with some college,  |  |
| `Und18P` | `Demographic_Characteristics` | percent | **PASS** | 83598 | 12222 | 0 | 21.9 | 100 | 0 | — | % Population under 18 years old |  |
| `UnempP` | `Economic_Characteristics` | percent | **PASS** | 83455 | 12365 | 0 | 4.6 | 100 | 0 | — | Unemployment % | The number of unemployed individuals as a percentage of the civilian labor force |
| `VacantP` | `Housing_Variables` | percent | **PASS** | 83372 | 12448 | 0 | 8.3 | 100 | 0 | — | Vacant Housing Units % | Percentage of vacant housing units |
| `VetP` | `Veteran_Population` | percent | **PASS** | 83591 | 12229 | 0 | 6.7 | 100 | 0 | — | % Veteran Population | Percent of population that are veterans |
| `WhiteP` | `Race_Ethnicity` | percent | **PASS** | 83598 | 12222 | 0 | 78.1 | 100 | 0 | — | % White Population | Percentage of population with race identified as white alone |
| `MedAge` | `Demographic_Characteristics` | other | **PASS** | 83561 | 12259 | 10 | 39.3 | 89.2 | — | — | Median age |  |
| `MetCntDr30` | `Access_MOUDs` | time_minutes | **PASS** | 72615 | 23205 | 0 | 2 | 89 | — | — | Count of Methadone Providers (30-min drive) | Count of methadone providers in 30 minute drive time threshold |
| `NaltCntBk30` | `Access_MOUDs` | time_minutes | **PASS** | 72615 | 23205 | 0 | 1 | 82 | — | — | Count of Naltrexone Providers (30-min bike) | Count of naltrexone providers in 30 minute biking time threshold |
| `NonRelNfhhP` | `Household_Characteristics` | percent | **PASS** | 83351 | 12469 | 0 | 2.6 | 82 | 0 | — | % Nonrelatives in Non-family Households | Percent of people living in non-family households that are not related |
| `NaltCntWk60` | `Access_MOUDs` | time_minutes | **PASS** | 72615 | 23205 | 0 | 0 | 75 | — | — | Count of Naltrexone Providers (60-min walk) | Count of naltrexone providers in 60 minute walking time threshold |
| `NonRelFhhP` | `Household_Characteristics` | percent | **PASS** | 83351 | 12469 | 0 | 5.9 | 72 | 0 | — | % Nonrelatives in Family Households | Percent of people living in family households that are not related to family |
| `WidwdP` | `Marital_Status` | percent | **PASS** | 83576 | 12244 | 0 | 2.2 | 66.7 | 0 | — | % Population aged 15 and over who are widowed |  |
| `SepartedP` | `Marital_Status` | percent | **PASS** | 83576 | 12244 | 0 | 0.9 | 65 | 0 | — | % Males aged 15 years and over who are separated f |  |
| `MetCntBk60` | `Access_MOUDs` | time_minutes | **PASS** | 72615 | 23205 | 0 | 1 | 61 | — | — | Count of Methadone Providers (60-min bike) | Count of methadone providers in 60 minute biking time threshold |
| `OtherP` | `Race_Ethnicity` | percent | **PASS** | 83598 | 12222 | 0 | 0.1 | 43.5 | 0 | — | % Other (race) Population | Percentage of Population with race not mentioned in any of the options above (in… |
| `MetRm30` | `Access_MOUDs` | other | **PASS** | 69944 | 25876 | 0.126 | 1.881 | 41.9 | — | — | Methadone access 30 minutes (RAAM) | Methadone access 30 minutes (RAAM) |
| `NaltRm30` | `Access_MOUDs` | other | **PASS** | 71580 | 24240 | 0.039 | 1.655 | 41.1 | — | — | Naltrexone access 30 minutes (RAAM) | Naltrexone access 30 minutes (RAAM) |
| `TwoRaceP` | `Race_Ethnicity` | percent | **PASS** | 83598 | 12222 | 0 | 0.1 | 41 | 0 | — | % Population identifying as two or more races |  |
| `BupRm30` | `Access_MOUDs` | other | **PASS** | 71848 | 23972 | 0.014 | 1.487 | 40.58 | — | — | Buprenorphine access 30 minutes (RAAM) | Buprenorphine access 30 minutes (RAAM) |
| `NaltCntWk30` | `Access_MOUDs` | time_minutes | **PASS** | 72615 | 23205 | 0 | 0 | 38 | — | — | Count of Naltrexone Providers (30-min walk) | Count of naltrexone providers in 30 minute walking time threshold |
| `MetCntBk30` | `Access_MOUDs` | time_minutes | **PASS** | 72615 | 23205 | 0 | 0 | 32 | — | — | Count of methadone providers (30-min bike) | Count of methadone providers in 30 minute biking time threshold |
| `MetCntWk60` | `Access_MOUDs` | time_minutes | **PASS** | 72615 | 23205 | 0 | 0 | 28 | — | — | Count of Methadone Providers (30-min walk) | Count of methadone providers in 30 minute walking time threshold |
| `PacIsP` | `Race_Ethnicity` | percent | **PASS** | 83598 | 12222 | 0 | 0 | 25.8 | 0 | — | % Native Hawaiian & Other PI Population | Percentage of population with race identified as Native Hawaiian and Other Pacif… |
| `BupRm90` | `Access_MOUDs` | other | **PASS** | 71848 | 23972 | 0.056 | 1.279 | 23.08 | — | — | Buprenorphine access 90 minutes (RAAM) | Buprenorphine access 90 minutes (RAAM) |
| `MetRm60` | `Access_MOUDs` | other | **PASS** | 69944 | 25876 | 0.166 | 1.547 | 21.46 | — | — | Methadone access 60 minutes (RAAM) | Methadone access 60 minutes (RAAM) |
| `NaltRm60` | `Access_MOUDs` | other | **PASS** | 71580 | 24240 | 0.039 | 1.422 | 21.01 | — | — | Naltrexone access 60 minutes (RAAM) | Naltrexone access 60 minutes (RAAM) |
| `BupRm60` | `Access_MOUDs` | other | **PASS** | 71848 | 23972 | 0.034 | 1.342 | 20.52 | — | — | Buprenorphine access 60 minutes (RAAM) | Buprenorphine access 60 minutes (RAAM) |
| `NaltRm90` | `Access_MOUDs` | other | **PASS** | 71580 | 24240 | 0.042 | 1.327 | 17.33 | — | — | Naltrexone access 90 minutes (RAAM) | Naltrexone access 90 minutes (RAAM) |
| `MetRm90` | `Access_MOUDs` | other | **PASS** | 69944 | 25876 | 0.184 | 1.42 | 14.62 | — | — | Methadone access 90 minutes (RAAM) | Methadone access 90 minutes (RAAM) |
| `MetCntWk30` | `Access_MOUDs` | time_minutes | **PASS** | 72615 | 23205 | 0 | 0 | 12 | — | — | Count of Methadone Providers (60-min walk) | Count of methadone providers in 60 minute walking time threshold |
| `FamSize` | `Household_Characteristics` | other | **PASS** | 83284 | 12536 | 1.44 | 3.13 | 9.86 | — | — | Average family size |  |
| `HHSize` | `Household_Characteristics` | other | **PASS** | 83317 | 12503 | 1.05 | 2.56 | 9.5 | — | — | Average household size |  |
| `CrowdHsng` | `Household_Characteristics` | other | **PASS** | 83351 | 12469 | 0 | 0.02 | 1 | — | — | Proportion of occupied housing units that are cons |  |
| `EngProf` | `Educational_Characteristics` | other | **PASS** | 83598 | 12222 | 0 | 0.012 | 1 | — | — | Proportion of the population aged 5+ who speak a l |  |
| `SviSmryRnk` | `Social_Vulnerability_Indices` | other | **PASS** | 83331 | 12489 | 0 | 0.5 | 1 | — | — | Social Vulnerability Index (SVI) Summary Ranking | Overall summary ranking |
| `SviTh1` | `Social_Vulnerability_Indices` | other | **PASS** | 83414 | 12406 | 0 | 0.5 | 1 | — | — | Social Vulnerability Index (SVI) 1 | SVI Ranking, Theme 1: Socioeconomic |
| `SviTh2` | `Social_Vulnerability_Indices` | other | **PASS** | 83454 | 12366 | 0 | 0.4999 | 1 | — | — | Social Vulnerability Index (SVI) 2 | SVI Ranking, Theme 2: Household Composition & Disability |
| `SviTh4` | `Social_Vulnerability_Indices` | other | **PASS** | 83351 | 12469 | 0 | 0.5 | 1 | — | — | Social Vulnerability Index (SVI) 4 | SVI Ranking, Theme 4: Housing Type & Transportation |
| `SviTh3` | `Social_Vulnerability_Indices` | other | **PASS** | 83598 | 12222 | 0 | 0.4994 | 0.9959 | — | — | Social Vulnerability Index (SVI) 3 | SVI Ranking, Theme 3: Minority Status & Language |
| `GiniCoeff` | `Foreclosure_Rate` | other | **PASS** | 83267 | 12553 | 0.0052 | 0.4131 | 0.8913 | — | — | Income Inequality (Gini Coefficient) | Income Inequality (Gini Coefficient) |
| `HhldFC` | `Household_Characteristics` | percent | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | % Female householder with no spouse/partner living |  |
| `HhldMC` | `Household_Characteristics` | percent | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | % Male householder with no spouse/partner living w |  |
| `HsdTypMC` | `Household_Characteristics` | percent | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | % Married-couple household With children under 18  |  |

---

### `tract-2021`

Audited columns: **3** | FAIL: **0**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `OtpMinDis` | `Access_MOUDs` | distance_miles | **WARN** | 72615 | 0 | 0.01 | 6.28 | 1523 | — | max miles 1523 > 500 | Distance to nearest OTP | Euclidean distance* from tract/zip centroid to nearest OTP service location, in … |
| `OtpTmDr` | `Access_MOUDs` | time_minutes | **PASS** | 70841 | 1774 | 0 | 13.18 | 1216 | — | — | Driving Time (min) to nearest Opioid Treatment Pro | Driving time from tract/zip origin centroid to the nearest tract/zip OTP destina… |
| `OtpCntDr` | `Access_MOUDs` | count | **PASS** | 72615 | 0 | 0 | 3 | 92 | — | — | Count of Opioid Treatment Programs (OTP) (30-min d | Count of OTPs within a 30-minute driving threshold |

---

### `tract-2022`

Audited columns: **5** | FAIL: **0**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `SviSmryRnk` | `Social_Vulnerability_Indices` | other | **PASS** | 83342 | 2724 | 0 | 0.5 | 1 | — | — | Social Vulnerability Index (SVI) Summary Ranking | Overall summary ranking |
| `SviTh1` | `Social_Vulnerability_Indices` | other | **PASS** | 83356 | 2710 | 0 | 0.4999 | 1 | — | — | Social Vulnerability Index (SVI) 1 | SVI Ranking, Theme 1: Socioeconomic |
| `SviTh2` | `Social_Vulnerability_Indices` | other | **PASS** | 83611 | 2455 | 0 | 0.501 | 1 | — | — | Social Vulnerability Index (SVI) 2 | SVI Ranking, Theme 2: Household Composition & Disability |
| `SviTh4` | `Social_Vulnerability_Indices` | other | **PASS** | 83342 | 2724 | 0 | 0.5001 | 1 | — | — | Social Vulnerability Index (SVI) 4 | SVI Ranking, Theme 4: Housing Type & Transportation |
| `SviTh3` | `Social_Vulnerability_Indices` | other | **PASS** | 83359 | 2707 | 0 | 0.4981 | 0.9954 | — | — | Social Vulnerability Index (SVI) 3 | SVI Ranking, Theme 3: Minority Status & Language |

---

### `tract-2023`

Audited columns: **83** | FAIL: **3**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `Ovr65` | `Demographic_Characteristics` | percent | **FAIL** | 84400 | 0 | 0 | 607 | 1.046e+04 | 81721 | max 1.046e+04 > 100; rows > 100: 81721 | % Population: Age 65+ | Percentage of population between ages of 15 & 24 |
| `RentalP` | `Housing_Variables` | percent | **FAIL** | 83364 | 1036 | 0 | 69.2 | 1050 | 26923 | max 1050 > 100; rows > 100: 26923 | Rentals % | Percentage of occupied housing units that are rented |
| `SocCapInd` | `Social_Capital` | other | **FAIL** | 83364 | 1036 | -0.68 | -0.03 | 64.54 | — | negative values: 44399 | Social Capital Index | Composite index of LngTermP, LibPerCap, RlgPerCap |
| `UnitDens` | `Housing_Variables` | other | **PASS** | 83186 | 1214 | 0 | 934.8 | inf | — | — | Housing Unit Density | Number of housing units per square mile of land area |
| `PciE` | `Economic_Characteristics` | integer | **WARN** | 83542 | 858 | 0 | 3.775e+04 | 6.912e+05 | — | very large max: 6.912e+05 | Per Capita Income | Per capita income for individuals in the past 12 months (in 2018 inflation-adjus… |
| `MedInc` | `Economic_Characteristics` | integer | **PASS** | 83343 | 1057 | 2499 | 4.614e+04 | 2.5e+05 | — | — | Median Income | Median income for individuals in the past 12 months (in 2018 inflation-adjusted … |
| `SRatio` | `Demographic_Characteristics` | other | **PASS** | 83500 | 900 | 5 | 98 | 1.335e+05 | — | — | Sex ratio for the total population (males per 100  |  |
| `SRatio18` | `Demographic_Characteristics` | other | **PASS** | 83494 | 906 | 5 | 96 | 1.335e+05 | — | — | Sex ratio among adults aged 18 and older (males pe |  |
| `SRatio65` | `Demographic_Characteristics` | other | **PASS** | 82808 | 1592 | 1.1 | 83.1 | 4.18e+04 | — | — | Sex ratio among seniors aged 65 and older (males p |  |
| `TotPop` | `Demographic_Characteristics` | integer | **PASS** | 84400 | 0 | 0 | 3756 | 4.048e+04 | — | — | Total Population | Total population |
| `TotPopHh` | `Household_Characteristics` | integer | **PASS** | 84400 | 0 | 0 | 3665 | 3.485e+04 | — | — | Total Population in Households | Total number of people in households |
| `Ovr16` | `Demographic_Characteristics` | other | **PASS** | 84400 | 0 | 0 | 3035 | 3.232e+04 | — | — | Count persons over 16 years |  |
| `Ovr18` | `Demographic_Characteristics` | other | **PASS** | 84400 | 0 | 0 | 2938 | 3.206e+04 | — | — | Count persons over 18 years |  |
| `TotVetPop` | `Veteran_Population` | integer | **PASS** | 84400 | 0 | 0 | 2926 | 2.313e+04 | — | — | Total Veteran Population | Total Veteran population |
| `Ovr21` | `Demographic_Characteristics` | other | **PASS** | 84400 | 0 | 0 | 2551 | 2.25e+04 | — | — | Count persons over 21 years |  |
| `WhiteE` | `Race_Ethnicity` | other | **PASS** | 84400 | 0 | 0 | 2348 | 2.224e+04 | — | — | Count White Population | Count persons with race identified as white alone. Estimated count in non-decenn… |
| `HisE` | `Race_Ethnicity` | other | **PASS** | 84400 | 0 | 0 | 327 | 1.879e+04 | — | — | Count Hispanic/Latinx Population | Count persons with ethnicity identified as of Hispanic or Latinx origin. Estimat… |
| `TotWrkE` | `Employment_Trends` | count | **PASS** | 84400 | 0 | 0 | 1787 | 1.61e+04 | — | — | Count of Working Population | Estimated count of working population |
| `TotUnits` | `Housing_Variables` | count | **PASS** | 84400 | 0 | 0 | 1621 | 1.292e+04 | — | — | Total Occupied Housing Units | Count of total occupied housing units |
| `AsianE` | `Race_Ethnicity` | other | **PASS** | 84400 | 0 | 0 | 57 | 1.086e+04 | — | — | Count Asian Population | Count population with race identified as Asian alone. Estimated count in non-dec… |
| `HsdTot` | `Household_Characteristics` | other | **PASS** | 84400 | 0 | 0 | 1449 | 1.047e+04 | — | — | Total households |  |
| `AmIndE` | `Race_Ethnicity` | other | **PASS** | 84400 | 0 | 0 | 0 | 1.019e+04 | — | — | Count Native American/Alaska Native Population | Count population with race identified as Native American or Alaska Native alone.… |
| `TwoRaceE` | `Race_Ethnicity` | other | **PASS** | 84400 | 0 | 0 | 277 | 9052 | — | — | Count Population identifying as two or more races | Count persons identifying as two or more races. Estimated count in non-decennial… |
| `BlackE` | `Race_Ethnicity` | other | **PASS** | 84400 | 0 | 0 | 153 | 8963 | — | — | Count Black/African American Populationw | Count population with race identified as Black or African American alone. Estima… |
| `OtherE` | `Race_Ethnicity` | count | **PASS** | 84400 | 0 | 0 | 82 | 6280 | — | — | Count Other (race) Population | Count of Population with race not mentioned in any of the options above (include… |
| `PacIsE` | `Race_Ethnicity` | other | **PASS** | 84400 | 0 | 0 | 0 | 3362 | — | — | Count Native Hawaiian & Other PI Population | Count population with race identified as Native Hawaiian and Other Pacific Islan… |
| `BachelorsP` | `Educational_Characteristics` | percent | **PASS** | 83596 | 804 | 0 | 18.8 | 100 | 0 | — | % Persons aged 25 years and over with a bachelor’s |  |
| `BlackP` | `Race_Ethnicity` | percent | **PASS** | 83611 | 789 | 0 | 4.2 | 100 | 0 | — | % Black/African American Populationw | Percentage of population with race identified as Black or African American alone |
| `DisbP` | `Population_withDisability` | percent | **PASS** | 83468 | 932 | 0 | 12.8 | 100 | 0 | — | % Population with Disability | Percentage of civilian non institutionalized population with a disability |
| `DivrcdP` | `Marital_Status` | percent | **PASS** | 83594 | 806 | 0 | 8.8 | 100 | 0 | — | % Males 15 years and over who are divorced |  |
| `EduHsP` | `Educational_Characteristics` | percent | **PASS** | 83596 | 804 | 0 | 27.3 | 100 | 0 | — | % Population aged 25 years and over whose highest  |  |
| `EduNoHsP` | `Educational_Characteristics` | percent | **PASS** | 83596 | 804 | 0 | 8.3 | 100 | 0 | — | % Population aged 25 years and over with less than |  |
| `EssnWrkP` | `Employment_Trends` | percent | **PASS** | 83456 | 944 | 0 | 46.1 | 100 | 0 | — | Essential Workers % | Percentage of population employed in essential occupations. |
| `FemP` | `Demographic_Characteristics` | percent | **PASS** | 83611 | 789 | 0 | 50.5 | 100 | 0 | — | % Population that is Female |  |
| `GradSclP` | `Educational_Characteristics` | percent | **PASS** | 83596 | 804 | 0 | 10 | 100 | 0 | — | % Population aged 25 years and over with a graduat |  |
| `HghRskP` | `Employment_Trends` | percent | **PASS** | 83456 | 944 | 0 | 18.5 | 100 | 0 | — | Employed % - High Risk of Injury | Percentage of population employed in following industries: agriculture, forestry… |
| `HhldFA` | `Household_Characteristics` | percent | **PASS** | 83364 | 1036 | 0 | 14.3 | 100 | 0 | — | % Female householder with no spouse/partner living |  |
| `HhldFC` | `Household_Characteristics` | percent | **PASS** | 83364 | 1036 | 0 | 3.7 | 100 | 0 | — | % Female householder with no spouse/partner living |  |
| `HhldFS` | `Household_Characteristics` | percent | **PASS** | 83364 | 1036 | 0 | 6.7 | 100 | 0 | — | % Female householder 65 years and over living alon |  |
| `HhldMA` | `Household_Characteristics` | percent | **PASS** | 83364 | 1036 | 0 | 12 | 100 | 0 | — | % Male householder with no spouse/partner living a |  |
| `HhldMC` | `Household_Characteristics` | percent | **PASS** | 83364 | 1036 | 0 | 0.6 | 100 | 0 | — | % Male householder with no spouse/partner living w |  |
| `HhldMS` | `Household_Characteristics` | percent | **PASS** | 83364 | 1036 | 0 | 3.4 | 100 | 0 | — | % Male householder 65 years and over living alone |  |
| `HisP` | `Race_Ethnicity` | percent | **PASS** | 83611 | 789 | 0 | 9.1 | 100 | 0 | — | % Population with ethnicity identified as of Hispa |  |
| `HltCrP` | `Employment_Trends` | percent | **PASS** | 83456 | 944 | 0 | 13.5 | 100 | 0 | — | Employed % - Health Care | Percentage of population employed in health care and social assistance industrie… |
| `HsdTypCo` | `Household_Characteristics` | percent | **PASS** | 83364 | 1036 | 0 | 6.2 | 100 | 0 | — | % Cohabiting couple household |  |
| `HsdTypM` | `Household_Characteristics` | percent | **PASS** | 83364 | 1036 | 0 | 47.7 | 100 | 0 | — | % Married-couple household  |  |
| `HsdTypMC` | `Household_Characteristics` | percent | **PASS** | 83364 | 1036 | 0 | 16.7 | 100 | 0 | — | % Married-couple household With children under 18  |  |
| `LngTermP` | `Housing_Variables` | percent | **PASS** | 83364 | 1036 | 0 | 17.7 | 100 | 0 | — | Long-Term Occupancy % | Percentage of population who moved into their current housing more than 20 years… |
| `MaleP` | `Demographic_Characteristics` | percent | **PASS** | 83611 | 789 | 0 | 49.5 | 100 | 0 | — | % Population that is Male |  |
| `MobileP` | `Housing_Variables` | percent | **PASS** | 83388 | 1012 | 0 | 0.5 | 100 | 0 | — | Mobile Homes % | Percentage of total housing units categorized as mobile housing structures |
| `MrrdP` | `Marital_Status` | percent | **PASS** | 83594 | 806 | 0 | 50.5 | 100 | 0 | — | % Males aged 15 or older who are married and livin |  |
| `NvMrrdP` | `Marital_Status` | percent | **PASS** | 83594 | 806 | 0 | 34.9 | 100 | 0 | — | % Males aged 15 or older who never got married |  |
| `OccupantP` | `Household_Characteristics` | percent | **PASS** | 83388 | 1012 | 0 | 92.5 | 100 | 0 | — | % Occupied housing units |  |
| `OtherP` | `Race_Ethnicity` | percent | **PASS** | 83611 | 789 | 0 | 2.3 | 100 | 0 | — | % Other (race) Population | Percentage of Population with race not mentioned in any of the options above (in… |
| `Ovr16P` | `Demographic_Characteristics` | percent | **PASS** | 83611 | 789 | 34.6 | 81 | 100 | 0 | — | % Population over 16 years |  |
| `Ovr18P` | `Demographic_Characteristics` | percent | **PASS** | 83611 | 789 | 0 | 78.4 | 100 | 0 | — | % Population over 18 years |  |
| `Ovr21P` | `Demographic_Characteristics` | percent | **PASS** | 83611 | 789 | 0 | 74.8 | 100 | 0 | — | % Population over 21 years |  |
| `Ovr62P` | `Demographic_Characteristics` | percent | **PASS** | 83611 | 789 | 0 | 20.6 | 100 | 0 | — | % Population over 62 years |  |
| `Ovr65P` | `Demographic_Characteristics` | percent | **PASS** | 83611 | 789 | 0 | 16.6 | 100 | 0 | — | % Population: Age 65+ | Percentage of population over 65 |
| `PovP` | `Economic_Characteristics` | percent | **PASS** | 83421 | 979 | 0 | 10.5 | 100 | 0 | — | Poverty % | Number of individuals earning below the poverty income threshold as a percentage… |
| `RetailP` | `Employment_Trends` | percent | **PASS** | 83456 | 944 | 0 | 10.3 | 100 | 0 | — | Employed % - Retail | Percentage of population employed in retail trade industry |
| `SepartedP` | `Marital_Status` | percent | **PASS** | 83594 | 806 | 0 | 0.8 | 100 | 0 | — | % Males aged 15 years and over who are separated f |  |
| `SomeCollegeP` | `Educational_Characteristics` | percent | **PASS** | 83596 | 804 | 0 | 19.4 | 100 | 0 | — | % Population 25 years and over with some college,  |  |
| `Und18P` | `Demographic_Characteristics` | percent | **PASS** | 83611 | 789 | 0 | 21.6 | 100 | 0 | — | % Population under 18 years old |  |
| `UnempP` | `Economic_Characteristics` | percent | **PASS** | 83460 | 940 | 0 | 4.4 | 100 | 0 | — | Unemployment % | The number of unemployed individuals as a percentage of the civilian labor force |
| `VacantP` | `Housing_Variables` | percent | **PASS** | 83388 | 1012 | 0 | 7.5 | 100 | 0 | — | Vacant Housing Units % | Percentage of vacant housing units |
| `VetP` | `Veteran_Population` | percent | **PASS** | 83600 | 800 | 0 | 6 | 100 | 0 | — | % Veteran Population | Percent of population that are veterans |
| `WhiteP` | `Race_Ethnicity` | percent | **PASS** | 83611 | 789 | 0 | 70.7 | 100 | 0 | — | % White Population | Percentage of population with race identified as white alone |
| `AmIndP` | `Race_Ethnicity` | percent | **PASS** | 83611 | 789 | 0 | 0 | 99.7 | 0 | — | % Native American/Alaska Native Population | Percentage of population with race identified as Native American or Alaska Nativ… |
| `MedAge` | `Demographic_Characteristics` | other | **PASS** | 83564 | 836 | 4 | 39.7 | 85.1 | — | — | Median age |  |
| `TwoRaceP` | `Race_Ethnicity` | percent | **PASS** | 83611 | 789 | 0 | 7.7 | 84.3 | 0 | — | % Population identifying as two or more races |  |
| `WidwdP` | `Marital_Status` | percent | **PASS** | 83594 | 806 | 0 | 2.2 | 76.2 | 0 | — | % Population aged 15 and over who are widowed |  |
| `NonRelFhhP` | `Household_Characteristics` | percent | **PASS** | 83364 | 1036 | 0 | 5.6 | 74.6 | 0 | — | % Nonrelatives in Family Households | Percent of people living in family households that are not related to family |
| `NonRelNfhhP` | `Household_Characteristics` | percent | **PASS** | 83364 | 1036 | 0 | 2.3 | 73.3 | 0 | — | % Nonrelatives in Non-family Households | Percent of people living in non-family households that are not related |
| `PacIsP` | `Race_Ethnicity` | percent | **PASS** | 83611 | 789 | 0 | 0 | 58.2 | 0 | — | % Native Hawaiian & Other PI Population | Percentage of population with race identified as Native Hawaiian and Other Pacif… |
| `FamSize` | `Household_Characteristics` | other | **PASS** | 83298 | 1102 | 1.08 | 3.09 | 23 | — | — | Average family size |  |
| `HHSize` | `Household_Characteristics` | other | **PASS** | 83315 | 1085 | 1.02 | 2.52 | 10.5 | — | — | Average household size |  |
| `CrowdHsng` | `Household_Characteristics` | other | **PASS** | 83364 | 1036 | 0 | 0.02 | 1 | — | — | Proportion of occupied housing units that are cons |  |
| `EngProf` | `Educational_Characteristics` | other | **PASS** | 83611 | 789 | 0 | 0.013 | 0.884 | — | — | Proportion of the population aged 5+ who speak a l |  |
| `GiniCoeff` | `Foreclosure_Rate` | other | **PASS** | 83262 | 1138 | 0.0089 | 0.4162 | 0.8662 | — | — | Income Inequality (Gini Coefficient) | Income Inequality (Gini Coefficient) |
| `RlgPerCap` | `Social_Capital` | other | **PASS** | 83364 | 1036 | 0 | 0 | 0.83 | — | — | Religious institutions per capita | Religious institutions per capita by census tract |
| `LibPerCap` | `Social_Capital` | other | **PASS** | 83364 | 1036 | 0 | 0 | 0.67 | — | — | Libraries per Capita | Libraries per capita by census tract |
| `MedHsgTen` | `Social_Capital` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Median Housing Tenure | Median time period occupant moved into housing unit by tract |

---

### `tract-2025`

Audited columns: **86** | FAIL: **0**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `SutMinDis` | `Access_SubstanceUseTreatment` | distance_miles | **WARN** | 81326 | 12160 | 0.03 | 29.22 | 9447 | — | max miles 9447 > 500 | Distance (mi) to Substance Use Treatment (SUT) fac | Euclidean distance* from tract/zip centroid to nearest SUT service location, in … |
| `MoudMinDis` | `Access_MOUDs` | distance_miles | **WARN** | 71089 | 22397 | 0 | 29.2 | 9446 | — | max miles 9446 > 500 | Distance (mi) to nearest MOUD (any) | Euclidean distance (miles) to nearest MOUD (all types) |
| `NaltMinDis` | `Access_MOUDs` | distance_miles | **WARN** | 71089 | 22397 | 0 | 3 | 7744 | — | max miles 7744 > 500 | Distance (mi) to nearest Naltrexone Provider | Euclidean distance (miles) to nearest naltrexone/Vivitrol provider |
| `OtpMinDis` | `Access_MOUDs` | distance_miles | **WARN** | 71090 | 22396 | 0 | 5 | 7730 | — | max miles 7730 > 500 | Distance to nearest OTP | Euclidean distance* from tract/zip centroid to nearest OTP service location, in … |
| `BupMinDis` | `Access_MOUDs` | distance_miles | **WARN** | 71090 | 22396 | 0 | 2.9 | 7729 | — | max miles 7729 > 500 | Distance (mi) to nearest Buprenorphine Provider | Euclidean distance (miles) to nearest buprenorphine provider |
| `MetMinDis` | `Access_MOUDs` | distance_miles | **WARN** | 71089 | 22397 | 0 | 6.2 | 7729 | — | max miles 7729 > 500 | Distance (mi) to nearest Methadone Provider | Euclidean distance (miles) to nearest methadone provider |
| `HcvMinDis` | `Access_HCVTesting` | distance_miles | **WARN** | 81326 | 12160 | 0 | 3.75 | 7729 | — | max miles 7729 > 500 | Distance to nearest HCV Provider | Euclidean distance* from tract/zip centroid to nearest HCV testing provider (mil… |
| `TlBupMinDis` | `Access_MOUDs` | distance_miles | **WARN** | 81326 | 12160 | 0.01 | 3.38 | 7729 | — | max miles 7729 > 500 | Minimum distance to telehealth buprenorphine provi | Euclidean distance (in miles) to the nearest provider offering buprenorphine tre… |
| `MhMinDis` | `Access_Mental_Health` | distance_miles | **WARN** | 81326 | 12160 | 0.01 | 2.35 | 7697 | — | max miles 7697 > 500 | Distance (mi) to nearest Mental Health Provider | Euclidean distance* from tract/zip centroid to nearest mental health provider, i… |
| `HivMinDis` | `Access_HIVTesting` | distance_miles | **WARN** | 81327 | 12159 | 0 | 3.68 | 7696 | — | max miles 7696 > 500 | Distance to nearest HIV Provider | Euclidean distance* from tract/zip centroid to nearest HIV testing provider (mil… |
| `HospMinDis` | `Access_Hospitals` | distance_miles | **WARN** | 81326 | 12160 | 0 | 3.21 | 7681 | — | max miles 7681 > 500 | Distance (mi) to nearest Hospital | Euclidean distance* from tract/zip centroid to nearest hospital, in miles |
| `BupTmBk` | `Access_MOUDs` | time_minutes | **WARN** | 68292 | 25194 | 0 | 23.8 | 2645 | — | max minutes 2645 > 1440 | Biking Time (min) to nearest Buprenorphine Provide | Biking time (minutes) to nearest buprenorphine provider |
| `NaltTmBk` | `Access_MOUDs` | time_minutes | **WARN** | 67934 | 25552 | 0 | 25 | 2645 | — | max minutes 2645 > 1440 | Biking Time (min) to nearest Naltrexone Provider | Biking time (minutes) to nearest naltrexone provider |
| `RxCntDr` | `Access_Pharmacies` | count | **PASS** | 82205 | 11281 | 0 | 76 | 2196 | — | — | Count of Pharmacies (30-min drive) | Count of pharmacies within a 30-minute driving threshold |
| `MetTmBk` | `Access_MOUDs` | time_minutes | **WARN** | 60647 | 32839 | 0 | 41.6 | 1877 | — | max minutes 1877 > 1440 | Biking Time (min) to nearest Methadone Provider | Biking time (minutes) to nearest methadone provider |
| `FqhcMinDis` | `Access_FQHCs` | distance_miles | **WARN** | 81326 | 12160 | 0 | 2.58 | 1853 | — | max miles 1853 > 500 | Distance (mi) to nearest Federally Qualified Healt | Euclidean distance* from tract/zip centroid to nearest Federally Qualified Healt… |
| `BupTmDr` | `Access_MOUDs` | time_minutes | **WARN** | 69876 | 23610 | 0 | 8.6 | 1667 | — | max minutes 1667 > 1440 | Driving Time (min) to nearest Buprenorphine Provid | Driving time (minutes) to nearest buprenorphine provider |
| `NaltTmDr` | `Access_MOUDs` | time_minutes | **WARN** | 69811 | 23675 | 0 | 9 | 1667 | — | max minutes 1667 > 1440 | Driving Time (min) to nearest Naltrexone Provider | Driving time (minutes) to nearest naltrexone provider |
| `MetTmDr` | `Access_MOUDs` | time_minutes | **PASS** | 67111 | 26375 | 0 | 14.6 | 1216 | — | — | Driving Time (min) to nearest Methadone Provider | Driving time (minutes) to nearest methadone provider |
| `OtpTmDr` | `Access_MOUDs` | time_minutes | **PASS** | 68448 | 25038 | 0 | 12.85 | 1216 | — | — | Driving Time (min) to nearest Opioid Treatment Pro | Driving time from tract/zip origin centroid to the nearest tract/zip OTP destina… |
| `FqhcCntDr` | `Access_FQHCs` | count | **PASS** | 82206 | 11280 | 0 | 17 | 547 | — | — | Count of Federally Qualified Health Centers (FQHCs | Count of Federally Qualified Health Centers (FQHCs) within a 30-minute driving t… |
| `MhCntDr` | `Access_Mental_Health` | count | **PASS** | 82205 | 11281 | 0 | 20 | 474 | — | — | Count of Mental Health Providers (30-min drive) | Count of MH providers within a 30-minute driving threshold |
| `BupCntDr60` | `Access_MOUDs` | time_minutes | **PASS** | 71089 | 22397 | 0 | 31 | 385 | — | — | Count of buprenorphine providers (drive) | Count of buprenorphine providers in 60 minute drive time threshold |
| `NaltCntDr60` | `Access_MOUDs` | time_minutes | **PASS** | 71090 | 22396 | 0 | 28 | 378 | — | — | Count of naltrexone providers (drive) | Count of naltrexone providers in 60 minute drive time threshold |
| `TlBupCntDr60` | `Access_MOUDs` | time_minutes | **PASS** | 81326 | 12160 | 0 | 20 | 360 | — | — | Count of telehealth buprenorphine providers within | Total number of providers offering buprenorphine treatment via telemedicine/tele… |
| `BupCntDr30` | `Access_MOUDs` | time_minutes | **PASS** | 71090 | 22396 | 0 | 10 | 245 | — | — | Count of Buprenorphine Providers (30-min drive) | Count of Buprenorphine providers in 30 minute drive time threshold |
| `HivCntDr` | `Access_HIVTesting` | count | **PASS** | 82205 | 11281 | 0 | 11 | 237 | — | — | Count of HIV Providers | Number of HIV testing providers within a 30-minute drive |
| `TlBupCntDr30` | `Access_MOUDs` | time_minutes | **PASS** | 81326 | 12160 | 0 | 6 | 231 | — | — | Count of telehealth buprenorphine providers within | Total number of providers offering buprenorphine treatment via telemedicine/tele… |
| `HcvCntDr` | `Access_HCVTesting` | count | **PASS** | 82205 | 11281 | 0 | 10 | 229 | — | — | Count of HCV Providers | Number of HCV testing providers within a 30-minute drive |
| `NaltCntDr30` | `Access_MOUDs` | time_minutes | **PASS** | 71090 | 22396 | 0 | 8 | 227 | — | — | Count of Naltrexone Providers (30-min drive) | Count of naltrexone providers in 30 minute drive time threshold |
| `FqhcTmDr2` | `Access_FQHCs` | time_minutes | **PASS** | 79853 | 13633 | 0 | 12.36 | 180 | — | — | Driving time (min) to nearest Federally Qualified  | Driving time from tract/zip origin centroid to the nearest tract/zip FQHC destin… |
| `SspTmDr2` | `Access_SSP` | time_minutes | **PASS** | 64030 | 29456 | 0 | 36.3 | 180 | — | — | Round trip driving time to nearest SSP | Driving time in minutes from origin census tract centroid to census tract centro… |
| `HcvTmDr2` | `Access_HCVTesting` | time_minutes | **PASS** | 79316 | 14170 | 0 | 15.5 | 180 | — | — | Driving time (min) to nearest HCV Testing Facility | Driving time from tract/zip origin centroid to the nearest tract/zip HCV Testing… |
| `HivTmDr2` | `Access_HIVTesting` | time_minutes | **PASS** | 79265 | 14221 | 0 | 15.26 | 180 | — | — | Driving time (min) to nearest HIV Testing Facility | Driving time from tract/zip origin centroid to the nearest tract/zip HIV Testing… |
| `HospTmDr2` | `Access_Hospitals` | time_minutes | **PASS** | 33354 | 60132 | 0 | 13.18 | 179.8 | — | — | Driving time (min) to nearest Hospital with Impeda | Driving time from tract/zip origin centroid to the nearest tract/zip hospital de… |
| `MhTmDr2` | `Access_Mental_Health` | time_minutes | **PASS** | 79967 | 13519 | 0 | 10.66 | 178.6 | — | — | Driving time (min) to nearest Mental Health Provid | Driving time from tract/zip origin centroid to the nearest tract/zip Mental Heal… |
| `RxTmDr2` | `Access_Pharmacies` | time_minutes | **PASS** | 80075 | 13411 | 0 | 4.72 | 178.6 | — | — | Driving Time (min) to nearest Pharmacy with Impeda | Driving time from tract/zip origin centroid to the nearest tract/zip pharmacy de… |
| `BupCntBk60` | `Access_MOUDs` | time_minutes | **PASS** | 71090 | 22396 | 0 | 3 | 138 | — | — | Count of Buprenorphine Providers (60-min bike) | Count of buprenorphine providers in 60 minute biking time threshold |
| `NaltCntBk60` | `Access_MOUDs` | time_minutes | **PASS** | 71089 | 22397 | 0 | 3 | 130 | — | — | Count of Naltrexone Providers (60-min bike) | Count of naltrexone providers in 60 minute biking time threshold |
| `HospCntDr` | `Access_Hospitals` | count | **PASS** | 34354 | 59132 | 0 | 9 | 103 | — | — | Count of Hospitals (30-min drive) | Count of hospitals within a 30-minute driving threshold |
| `OtpCntDr` | `Access_MOUDs` | count | **PASS** | 71089 | 22397 | 0 | 3 | 93 | — | — | Count of Opioid Treatment Programs (OTP) (30-min d | Count of OTPs within a 30-minute driving threshold |
| `FqhcTmDr` | `Access_FQHCs` | time_minutes | **PASS** | 79853 | 13633 | 0 | 6.18 | 90 | — | — | Driving time (min) to nearest Federally Qualified  | Driving time from tract/zip origin centroid to the nearest tract/zip FQHC destin… |
| `SspTmDr` | `Access_SSP` | time_minutes | **PASS** | 64030 | 29456 | 0 | 18.15 | 90 | — | — | Driving time to nearest SSP | Driving time in minutes from origin census tract centroid to census tract centro… |
| `SutTmDr` | `Access_SubstanceUseTreatment` | time_minutes | **PASS** | 47430 | 46056 | 0 | 29.91 | 90 | — | — | Driving time (min) to Substance Use Treatment (SUT | Driving time from tract/zip origin centroid to the nearest tract/zip SUT destina… |
| `TlBupTmDr` | `Access_MOUDs` | time_minutes | **PASS** | 66826 | 26660 | 0 | 7.71 | 90 | — | — | Driving time to nearest telehealth buprenorphine p | Estimated driving time (in minutes) to the nearest provider offering buprenorphi… |
| `HcvTmDr` | `Access_HCVTesting` | time_minutes | **PASS** | 79316 | 14170 | 0 | 7.75 | 89.99 | — | — | Driving time to nearest HCV Provider | Driving time from origin to nearest HCV testing provider (minutes) |
| `HivTmDr` | `Access_HIVTesting` | time_minutes | **PASS** | 79265 | 14221 | 0 | 7.63 | 89.99 | — | — | Driving time to nearest HIV Provider | Driving time from origin to nearest HIV testing provider (minutes) |
| `TlBupTmBk` | `Access_MOUDs` | time_minutes | **PASS** | 49083 | 44403 | 0 | 26.05 | 89.99 | — | — | Biking time to nearest telehealth buprenorphine pr | Estimated biking time (in minutes) to the nearest provider offering buprenorphin… |
| `TlBupTmWk` | `Access_MOUDs` | time_minutes | **PASS** | 25431 | 68055 | 0 | 44.34 | 89.99 | — | — | Walking time to nearest telehealth buprenorphine p | Estimated walking time (in minutes) to the nearest provider offering buprenorphi… |
| `HospTmDr` | `Access_Hospitals` | time_minutes | **PASS** | 33354 | 60132 | 0 | 6.59 | 89.89 | — | — | Driving time (min) to nearest Hospital | Driving time from tract/zip origin centroid to the nearest tract/zip hospital de… |
| `MhTmDr` | `Access_Mental_Health` | time_minutes | **PASS** | 79967 | 13519 | 0 | 5.33 | 89.32 | — | — | Driving Time (min) to nearest Mental Health Provid | Driving time from tract/zip origin centroid to the nearest tract/zip mental heal… |
| `RxTmDr` | `Access_Pharmacies` | time_minutes | **PASS** | 80075 | 13411 | 0 | 2.36 | 89.29 | — | — | Driving Time (min) to nearest Pharmacy | Driving time from tract/zip origin centroid to the nearest tract/zip pharmacy de… |
| `MetCntDr60` | `Access_MOUDs` | time_minutes | **PASS** | 71090 | 22396 | 0 | 6 | 82 | — | — | Count of methadone providers (drive) | Count of methadone providers in 60 minute drive time threshold |
| `NaltCntWk60` | `Access_MOUDs` | time_minutes | **PASS** | 71090 | 22396 | 0 | 0 | 64.67 | — | — | Count of Naltrexone Providers (60-min walk) | Count of naltrexone providers in 60 minute walking time threshold |
| `MetCntDr30` | `Access_MOUDs` | time_minutes | **PASS** | 71090 | 22396 | 0 | 2 | 64 | — | — | Count of Methadone Providers (30-min drive) | Count of methadone providers in 30 minute drive time threshold |
| `BupCntBk30` | `Access_MOUDs` | time_minutes | **PASS** | 71090 | 22396 | 0 | 1 | 63 | — | — | Count of Buprenorphine Providers (30-min bike) | Count of buprenorphine providers in 30 minute biking time threshold |
| `NaltCntBk30` | `Access_MOUDs` | time_minutes | **PASS** | 71090 | 22396 | 0 | 1 | 57 | — | — | Count of Naltrexone Providers (30-min bike) | Count of naltrexone providers in 30 minute biking time threshold |
| `MetCntWk60` | `Access_MOUDs` | time_minutes | **PASS** | 71090 | 22396 | 0 | 0 | 51.43 | — | — | Count of Methadone Providers (30-min walk) | Count of methadone providers in 30 minute walking time threshold |
| `MetCntBk30` | `Access_MOUDs` | time_minutes | **PASS** | 71090 | 22396 | 0 | 0 | 47.37 | — | — | Count of methadone providers (30-min bike) | Count of methadone providers in 30 minute biking time threshold |
| `TlBupCntBk30` | `Access_MOUDs` | time_minutes | **PASS** | 81326 | 12160 | 0 | 0 | 45 | — | — | Count of telehealth buprenorphine providers within | Total number of providers offering buprenorphine treatment via telemedicine/tele… |
| `MetCntBk60` | `Access_MOUDs` | time_minutes | **PASS** | 71089 | 22397 | 0 | 1 | 43 | — | — | Count of Methadone Providers (60-min bike) | Count of methadone providers in 60 minute biking time threshold |
| `TlBupCntWk30` | `Access_MOUDs` | time_minutes | **PASS** | 81326 | 12160 | 0 | 0 | 17 | — | — | Count of telehealth buprenorphine providers within | Total number of providers offering buprenorphine treatment via telemedicine/tele… |
| `NaltRm30` | `Access_MOUDs` | other | **PASS** | 78682 | 14804 | 0.01 | 1.66 | 10.51 | — | — | Naltrexone access 30 minutes (RAAM) | Naltrexone access 30 minutes (RAAM) |
| `SutCntDr` | `Access_SubstanceUseTreatment` | count | **PASS** | 81326 | 12160 | 0 | 0 | 9 | — | — | Count of Substance Use Treatment (SUT) facility (3 | Count of SUT services within a 30-minute driving threshold |
| `BupRm30` | `Access_MOUDs` | other | **PASS** | 78824 | 14662 | 0.01 | 1.65 | 8.37 | — | — | Buprenorphine access 30 minutes (RAAM) | Buprenorphine access 30 minutes (RAAM) |
| `MetRm30` | `Access_MOUDs` | other | **PASS** | 75267 | 18219 | 0 | 1.74 | 8.14 | — | — | Methadone access 30 minutes (RAAM) | Methadone access 30 minutes (RAAM) |
| `OtpRm30` | `Access_MOUDs` | other | **PASS** | 76701 | 16785 | 0.01 | 1.75 | 7.94 | — | — | Opioid Treatment Provider access 30 minutes (RAAM) | Opioid Treatment Provider access 30 minutes (RAAM) |
| `NaltRm60` | `Access_MOUDs` | other | **PASS** | 78682 | 14804 | 0.01 | 1.41 | 7.89 | — | — | Naltrexone access 60 minutes (RAAM) | Naltrexone access 60 minutes (RAAM) |
| `BupRm60` | `Access_MOUDs` | other | **PASS** | 78824 | 14662 | 0.02 | 1.41 | 7.45 | — | — | Buprenorphine access 60 minutes (RAAM) | Buprenorphine access 60 minutes (RAAM) |
| `MetRm60` | `Access_MOUDs` | other | **PASS** | 75267 | 18219 | 0 | 1.45 | 6.49 | — | — | Methadone access 60 minutes (RAAM) | Methadone access 60 minutes (RAAM) |
| `OtpRm60` | `Access_MOUDs` | other | **PASS** | 76701 | 16785 | 0.01 | 1.5 | 6.26 | — | — | Opioid Treatment Provider access 60 minutes (RAAM) | Opioid Treatment Provider access 60 minutes (RAAM) |
| `OtpFca30` | `Access_MOUDs` | other | **PASS** | 82205 | 11281 | 0 | 5e-06 | 0.02222 | — | — | Two-step floating catchment area (2SFCA) measure o | Two-step floating catchment area (2SFCA) measure of access to opioid treatment p… |
| `BupFca30` | `Access_MOUDs` | other | **PASS** | 82205 | 11281 | 0 | 1.489e-05 | 0.002427 | — | — | Two-step floating catchment area (2SFCA) measure o | Two-step floating catchment area (2SFCA) measure of access to Buprenorphine with… |
| `BupFca60` | `Access_MOUDs` | other | **PASS** | 82205 | 11281 | 0 | 1.699e-05 | 0.002427 | — | — | Two-step floating catchment area (2SFCA) measure o | Two-step floating catchment area (2SFCA) measure of access to Buprenorphine with… |
| `NaltFca30` | `Access_MOUDs` | other | **PASS** | 82205 | 11281 | 0 | 1.381e-05 | 0.002427 | — | — | Two-step floating catchment area (2SFCA) measure o | Two-step floating catchment area (2SFCA) measure of access to Naltrexone within … |
| `NaltFca60` | `Access_MOUDs` | other | **PASS** | 82205 | 11281 | 0 | 1.576e-05 | 0.002427 | — | — | Two-step floating catchment area (2SFCA) measure o | Two-step floating catchment area (2SFCA) measure of access to Naltrexone within … |
| `MetFca30` | `Access_MOUDs` | other | **PASS** | 82205 | 11281 | 0 | 3.35e-06 | 0.001086 | — | — | Two-step floating catchment area (2SFCA) measure o | Two-step floating catchment area (2SFCA) measure of access to Methadone within a… |
| `MetFca60` | `Access_MOUDs` | other | **PASS** | 82205 | 11281 | 0 | 3.56e-06 | 0.001086 | — | — | Two-step floating catchment area (2SFCA) measure o | Two-step floating catchment area (2SFCA) measure of access to Methadone within a… |
| `OtpFca60` | `Access_MOUDs` | other | **PASS** | 82205 | 11281 | 0 | 5.24e-06 | 0.001086 | — | — | Two-step floating catchment area (2SFCA) measure o | Two-step floating catchment area (2SFCA) measure of access to opioid treatment p… |
| `BupCntWk30` | `Access_MOUDs` | time_minutes | **PASS** | 71090 | 22396 | 0 | 0 | 0 | — | — | Count of Buprenorphine Providers (30-min walk) | Count of buprenorphine providers in 30 minute walking time threshold |
| `BupCntWk60` | `Access_MOUDs` | time_minutes | **PASS** | 71090 | 22396 | 0 | 0 | 0 | — | — | Count of Buprenorphine Providers (60-min walk) | Count of buprenorphine providers in 60 minute walking time threshold |
| `BupTmWk` | `Access_MOUDs` | time_minutes | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Walking Time (min) to nearest Buprenorphine Provid | Walking time (minutes) to nearest buprenorphine provider |
| `MetCntWk30` | `Access_MOUDs` | time_minutes | **PASS** | 71090 | 22396 | 0 | 0 | 0 | — | — | Count of Methadone Providers (60-min walk) | Count of methadone providers in 60 minute walking time threshold |
| `MetTmWk` | `Access_MOUDs` | time_minutes | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Walking Time (min) to nearest Methadone Provider | Walking time (minutes) to nearest methadone provider |
| `NaltCntWk30` | `Access_MOUDs` | time_minutes | **PASS** | 71089 | 22397 | 0 | 0 | 0 | — | — | Count of Naltrexone Providers (30-min walk) | Count of naltrexone providers in 30 minute walking time threshold |
| `NaltTmWk` | `Access_MOUDs` | time_minutes | **PASS** | 1 | 93485 | 0 | 0 | 0 | — | — | Walking Time (min) to nearest Naltrexone Provider | Walking time (minutes) to nearest naltrexone provider |

---

### `tract-providers-2010`

Audited columns: **4** | FAIL: **0**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `PcpPer100k` | `Healthcare_Provider_Access` | other | **PASS** | 72388 | 1486 | 0 | 13.9 | inf | — | — | Primary Care Physicians (PCP) per 100k | PCPs per total Population X 100,000 |
| `SpPer100k` | `Healthcare_Provider_Access` | other | **PASS** | 72396 | 1478 | 0 | 0 | inf | — | — | Specialty Physicians per 100k | Specialty Physicians per total Population X 100,000 |
| `TotSp` | `Healthcare_Provider_Access` | count | **PASS** | 72611 | 1263 | 0 | 0 | 1980 | — | — | Count of Specialty Physicians | Number of specialty physicians in area |
| `TotPcp` | `Healthcare_Provider_Access` | count | **PASS** | 72611 | 1263 | 0 | 1 | 384 | — | — | Count of Primary Care Physicians (PCPs) | Number of primary care providers in area |

---

### `tract-ruca-2010`

Audited columns: **3** | FAIL: **0**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `Ruca1` | `Urbanicity` | other | **PASS** | 72611 | 1263 | 1 | 1 | 99 | — | — | Primary RUCA Code | Primary RUCA Code |
| `Ruca2` | `Urbanicity` | other | **PASS** | 72611 | 1263 | 1 | 1 | 99 | — | — | Secondary RUCA Code | Secondary RUCA Code |
| `Rurality` | `Urbanicity` | other | **EMPTY** | 0 | 0 | — | — | — | — | all null or non-numeric | Urban-Suburban-Rural | Urban/Suburban/Rural |

---

### `tract-sdoh-2014`

Audited columns: **5** | FAIL: **4**

| Column | Registry metadata | Kind | Status | n | null | min | median | max | >100 | Flags | Title | Description (excerpt) |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| `UrbCoreInd` | `SDOH_Indices` | other | **FAIL** | 71826 | 2048 | -5.64 | -0.23 | 9.4 | — | negative values: 42158 | Urban Core Opportunity Index | Raw Urban Core Opportunity Index (https://sdohatlas.github.io/) |
| `MicaInd` | `SDOH_Indices` | other | **FAIL** | 71826 | 2048 | -7.91 | 0.03 | 7.99 | — | negative values: 34733 | Mixed Immigrant Cohesion and Accesibility (MICA) I | Raw Mixed Immigrant Cohesion and Accessibility (MICA) Index (https://sdohatlas.g… |
| `SocEcAdvIn` | `SDOH_Indices` | other | **FAIL** | 71826 | 2048 | -13.53 | 0.6 | 7.1 | — | negative values: 28603 | Socioeconomic Advantage Index | Raw Socioeconomic Advantage Index (https://sdohatlas.github.io/) |
| `LimMobInd` | `SDOH_Indices` | other | **FAIL** | 71826 | 2048 | -13.06 | 0.06 | 6.32 | — | negative values: 34492 | Limited Moblility Index | Raw Limited Mobility Index (https://sdohatlas.github.io/) |
| `NeighbTyp` | `SDOH_Indices` | other | **PASS** | 71828 | 2046 | 1 | 2 | 7 | — | — | Neighborhood Type | Categorical, one of seven neighborhood (tract-level) typologies: 1 = Rural Affor… |

---
