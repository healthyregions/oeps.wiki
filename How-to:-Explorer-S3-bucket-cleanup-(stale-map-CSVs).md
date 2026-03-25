This guide describes how to remove **unused** explorer map CSV files from the project S3 bucket after `flask build-explorer --upload-map-data` uploads new hashed files (for example `_5A3A14.csv`). See [GitHub issue #280](https://github.com/healthyregions/oeps/issues/280).

## Why cleanup is needed

Each upload adds new CSV objects under a shared prefix. Older objects are not removed automatically, so the bucket can accumulate **many obsolete files** over time. They are usually small and low cost, but periodic cleanup keeps the bucket tidy and easier to reason about.

## What is kept vs deleted

The cleanup logic uses the **checked-in** `explorer/config/sources.json` in this repository:

- **Kept:** Every filename referenced under `sources` → `tables` → each table’s `file` value (basename only), plus **`states.csv`** and **`counties.csv`** (always preserved).
- **Deleted:** Any other object under the configured S3 prefix whose **basename** is not in that keep list.

Implementation: `flask clean-explorer-bucket` → `clear_s3_bucket(prefix='explorer/csv', ...)`.

!!! note "S3 prefix vs keys in your bucket"

    The code lists objects with prefix `explorer/csv`. On AWS, keys that **start with that string** are included (for example `explorer/csvs/...` if your keys use that path). Confirm the live key layout in the console if results look unexpected.

## Command-line usage

Run from the **`backend/`** directory with `FLASK_APP=oeps` (after `pip install -e .`).

| Option | Purpose |
|--------|---------|
| *(default)* | Uses `../explorer` as the explorer root (override with `--explorer-path`). |
| `--dry-run` | List keys that **would** be deleted; print a **summary** of how many objects would be kept vs deleted. **No deletes** are performed. |
| `--non-interactive` | If `explorer/config/sources.json` is **missing**, **exit with an error** instead of prompting. **Required for CI** (no stdin). |
| `--explorer-path PATH` | Root of the Next.js explorer app (must contain `config/sources.json`). |

### Examples (local)

```bash
cd backend
export FLASK_APP=oeps   # Windows PowerShell: $env:FLASK_APP = "oeps"

# Set AWS credentials and bucket (same variables as other OEPS tooling)
export AWS_ACCESS_KEY_ID=...
export AWS_SECRET_ACCESS_KEY=...
export AWS_BUCKET_NAME=...
export AWS_REGION=...

# Preview only: individual "Would delete …" lines, then a summary line at the end
flask clean-explorer-bucket --non-interactive --dry-run

# Actually delete stale objects (after reviewing dry-run output)
flask clean-explorer-bucket --non-interactive
```

**Dry-run summary line** (printed after all `Would delete` lines):

```text
Dry run summary: N object(s) would be kept, M would be deleted.
```

### Interactive mode (local only)

Without `--non-interactive`, if `sources.json` is missing, the command warns and asks for **y/N** before deleting anything. **Do not rely on this in automation.**

## GitHub Actions

Workflow file: **`.github/workflows/clean_explorer_s3.yml`**

- **Trigger:** **`workflow_dispatch` only** — it does **not** run automatically on push or merge to `main`. A maintainer runs it from the **Actions** tab when needed.
- **Inputs:** **Dry run** (boolean) — if enabled, runs with `--dry-run`.
- **Secrets:** Same as other deploy workflows: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_BUCKET_NAME`, `AWS_REGION`.

Recommended flow: run once with **Dry run** checked, review logs, then run again without it.

## Safety practices

1. **Always dry-run first** when unsure.
2. **Use the branch/ref whose `sources.json` matches production** (usually `main`) before a real cleanup.
3. **S3 Versioning** (if enabled on the bucket) can help recover deleted object versions; the cleanup command does not create its own backup.
4. If something goes wrong, you can **re-run `flask build-explorer --upload-map-data`** (with credentials) to upload fresh map CSVs; that does not restore arbitrary old hashed filenames unless you still have those files.

## Related code

- CLI: `backend/oeps/commands/clean_explorer_bucket.py`
- S3 helper: `backend/oeps/clients/s3.py` (`clear_s3_bucket`)
- Generated CLI reference: [command-line-reference.md](../reference/cli/command-line-reference.md) (after `flask build-docs --cli-only`)
