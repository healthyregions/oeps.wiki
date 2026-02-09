## Summary

The downloadable **DSuite2023** data package incorrectly included bike (Bk) and walk (Wk) access measures. These variables should only appear in 2025 data, not in the 2023 data package. This document describes what happened, why, and how to resolve or prevent similar issues.

---

## What Happened

### The Problem

1. **Wrong variables in the package:** The 2023 data package (oeps-DSuite2023) contained column names with "Bk" (bike) or "Wk" (walk)—e.g., `BupTmBk`, `BupTmWk`, `MetCntBk30`, `NaltCntWk60`, etc.

2. **Why it was wrong:** Bike and walk access measures for MOUDs (Medications for Opioid Use Disorder) are only available in **2025** data. Per the Access_MOUDs metadata:
   - **2019/2020:** Travel time matrices for driving, biking, and walking came from Project OSRM (Tract/ZCTA).
   - **2025:** A new methodology using OSMnx and SPASTC was used—biking and walking measures exist only in tract-2025, county-2025, state-2025, zcta-2025 table sources.

3. **Impact:** Users downloading the 2023 package received columns that either:
   - Contained 2025 data mixed into a “2023” package, or
   - Were incorrectly included when they should not be in that release.

---

## Root Cause

The **DSuite2023 package rules** (in `backend/oeps/data/package_rules/DSuite2023/`) previously included Bk/Wk variables. These variables are tied to **2025 table sources** only. A 2023 data package should not include variables that exist only in 2025 tables.

| Data source          | Location                             | Bk/Wk variables?        |
|----------------------|--------------------------------------|--------------------------|
| **Registry**         | `backend/oeps/registry/variables/`   | Yes (some point to 2025) |
| **Map**              | Uses registry directly               | Yes (still shows Bk/Wk)  |
| **DSuite2023 rules** | `package_rules/DSuite2023/`          | No (removed in PR #291)  |
| **DSuite2018 rules** | `package_rules/DSuite2018/`          | Yes (points to 2020)     |

---

## What Was Done (PR #291)

1. **Removed Bk/Wk from DSuite2023 package rules**  
   All bike and walk access measures were removed from:
   - `DSuite2023/county.csv`
   - `DSuite2023/state.csv`
   - `DSuite2023/tract.csv`
   - `DSuite2023/zcta.csv`

2. **Result**  
   The DSuite2023 data package no longer includes Bk/Wk variables. The downloadable 2023 package now only contains driving (Dr) access measures and other variables appropriate for 2023 and earlier years.

---

## How to Resolve

### If the 2023 Package Still Contains Bk/Wk

Regenerate the package after confirming the rules no longer include Bk/Wk:

```bash
cd backend
flask create-data-package --config DSuite2023 --skip-foreign-keys --zip
```

Optional flags:
- `--upload` – Upload the zipped package to S3
- `--overwrite` – Overwrite an existing package
- `--destination <path>` – Custom output directory

### Verification

1. **Check package rules** – Confirm no Bk/Wk entries:
   ```bash
   grep -r "Bk\|Wk" backend/oeps/data/package_rules/DSuite2023/
   ```
   (Should return no matches.)

2. **Check generated CSVs** – After regeneration, open the CSVs and ensure no column names contain "Bk" or "Wk".

3. **Download from site** – Go to [oeps.healthyregions.org/download](https://oeps.healthyregions.org/download) and verify the DSuite2023 package content.

---

## Open Question: Map Page

The **interactive map** ([oeps.healthyregions.org/map](https://oeps.healthyregions.org/map)) reads data from the **registry**, not from package rules. So Bk/Wk variables can still appear on the map even though they were removed from the 2023 package.

**Question for stakeholders:** Should Bk/Wk access measures also be removed from the registry (and thus from the map)? Or should they remain on the map while only being excluded from the 2023 downloadable package?

If they should be removed from the map:

1. Remove the Bk/Wk variables from the registry.
2. Rebuild and upload map data:
   ```bash
   flask build-explorer --map-only --upload-map-data
   ```

See `QUESTION_FOR_MARYNIA_Map_Bk_Wk.md` for the original question to the team.

---

## Variable Naming Convention

| Suffix | Mode   | Example variables                    |
|--------|--------|-------------------------------------|
| **Dr** | Driving| BupTmDr, MetCntDr30, NaltTmDr       |
| **Bk** | Biking | BupTmBk, MetCntBk30, NaltAvTmBk     |
| **Wk** | Walking| BupTmWk, MetCntWk30, NaltAvTmWk     |

When checking for Bk/Wk in a package, search for column names containing `Bk` or `Wk`.

---

## Related Documentation

- **UPDATE_2023_DATA_PACKAGE.md** – Regenerating the 2023 data package
- **QUESTION_FOR_MARYNIA_Map_Bk_Wk.md** – Map vs. registry decision for Bk/Wk
- **metadata/Access_MOUDs.md** – Data sources and methodology for access measures

---

*Last updated: February 2025*
