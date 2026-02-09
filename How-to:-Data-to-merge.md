This folder is the **handoff point** between the data-generating team and the engineer who maintains the OEPS backend. New CSV data that is ready to be incorporated into OEPS should be placed here.

---

## For the Data Team

### What to do

1. **Create your CSV** following the [preparing CSV data](../docs/src/guides/preparing-csv-data.md) requirements:
   - CamelCase column names
   - Join column (HEROP_ID, GEOID, FIPS, or ZCTA5)
   - One year and one geography level per file
   - Empty cells for "no data" (not NA)

2. **Add the CSV to this folder** (`data_to_merge/`).

3. **Optionally add a note** so the engineer knows what to do next. You can:
   - Add a comment in the PR or Slack
   - Create a small text file alongside the CSV (e.g. `MOUD_tract_2025_notes.txt`) with:
     - Geography level (state, county, tract, zcta)
     - Data year
     - List of variable/column names
     - Target table if you know it (e.g. tract-2025)

### What you do NOT need to do

- Create or edit table sources in the registry
- Add files to `backend/oeps/data/tables/`
- Run `flask merge-csv` or any backend commands

An engineer will handle the merge and registry updates.

---

## For the Engineer

When new CSVs appear in `data_to_merge/`, complete the integration:

### 1. Inspect the CSV

```bash
cd backend
flask inspect-csv -s ../data_to_merge/YourFile.csv
```

This checks whether all columns have matching variables in the registry. If any are missing, add variable definitions (via Pages CMS or registry JSON) first.

### 2. Ensure table source exists

If the target table (e.g. `tract-2025`) does not exist:

```bash
flask create-table-source -n tract-2025 -g geo-2020-tract
```

(Replace with the correct geography and geodata source as needed.)

### 3. Dry-run the merge

```bash
flask merge-csv -s ../data_to_merge/YourFile.csv -t tract-2025 --dry-run
```

Review the output before proceeding.

### 4. Run the merge

```bash
flask merge-csv -s ../data_to_merge/YourFile.csv -t tract-2025
```

This merges the columns into the table CSV and updates variable `table_sources` in the registry.

### 5. Next steps

- Run `flask build-explorer` (and `--upload-map-data` if publishing to production)
- Optionally run `flask build-docs`, regenerate data packages, sync to BigQuery
- Commit the changes and remove or archive the merged CSV from `data_to_merge/`

### Full documentation

See [Merging data into OEPS](../docs/src/guides/merging-data-into-oeps.md) for detailed requirements, geodata/table source creation, and troubleshooting.
