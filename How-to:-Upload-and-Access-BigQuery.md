## Project overview

- **Project ID:** `oeps-391119`
- **Dataset:** `tabular`
- **Tables:** One table per OEPS registry table source (e.g. `county-1990`, `county-2023`, `state-2018`, `tract-2025`). Table names match the table source names.
- **Primary key:** Every table has `HEROP_ID` as the first column (unique geographic unit identifier).

---

## 1. Credentials

Uploads use credentials from `backend/.env`. The BigQuery **console** in the browser uses your **Google account**; the **upload command** uses the **service account** in `.env`.

### Method 1: Service account JSON file (recommended locally)

1. Copy `backend/.env.example` to `backend/.env`.
2. Get a service account key JSON file for project `oeps-391119` (from a project admin) and store it outside the repo (e.g. `credentials/`).
3. In `backend/.env` set:
   ```bash
   BQ_PROJECT_ID="oeps-391119"
   BQ_CREDENTIALS_FILE_PATH="/path/to/oeps-391119-xxxx.json"
   ```
   On Windows use forward slashes, e.g. `C:/Users/you/credentials/oeps-391119-xxxx.json`.  
   If the path is relative (e.g. `../credentials/oeps-391119-xxxx.json`), it is resolved from the directory you run the command in (run from `backend/`).
4. Leave the other `BQ_CREDENTIALS_*` variables empty when using a file.

### Method 2: Environment variables (e.g. CI/GitHub Actions)

Set `BQ_CREDENTIALS_FILE_PATH=""` and set all of: `BQ_PROJECT_ID`, `BQ_CREDENTIALS_PRIVATE_KEY_ID`, `BQ_CREDENTIALS_PRIVATE_KEY`, `BQ_CREDENTIALS_CLIENT_EMAIL`, `BQ_CREDENTIALS_CLIENT_ID`, `BQ_CREDENTIALS_AUTH_URI`, `BQ_CREDENTIALS_TOKEN_URI`, `BQ_CREDENTIALS_AUTH_PROVIDER_X509_CERT_URL`, `BQ_CREDENTIALS_CLIENT_X509_CERT_URL`, `BQ_CREDENTIALS_UNIVERSE_DOMAIN`. See `backend/.env.example` for the list.

### Test credentials

From `backend/` (with your env activated):

```bash
flask bigquery-upload --check-credentials
```

If credentials are valid, the command prints `ok`.

---

## 2. Uploading data

Run from the **backend** directory with the OEPS virtualenv activated.

### Step 1: Dry run (optional)

Validates data and shows what would be loaded; does not create tables or load data:

```bash
cd backend
flask bigquery-upload --dry-run
```

### Step 2: Full upload

Creates or overwrites tables in BigQuery and loads all registry table sources:

```bash
flask bigquery-upload --overwrite
```

To load only one table:

```bash
flask bigquery-upload -n county-2023 --overwrite
```

**Options:**

| Option | Description |
|--------|-------------|
| `-n` / `--name` | Load only this table source (e.g. `county-1990`) |
| `--overwrite` | Drop and recreate the table if it exists |
| `--dry-run` | Validate only; no tables created or data loaded |
| `--table-only` | Create table schema only; do not load data |
| `--check-credentials` | Only check credentials and exit |

---

## 3. Viewing data

### Option A: BigQuery console (browser)

1. Open [BigQuery](https://console.cloud.google.com/bigquery?project=oeps-391119).
2. In the Google Cloud header, click **Select a project** and choose **oeps-391119**.
3. In the left panel, expand **oeps-391119** → **tabular** to see tables.
4. Run queries in the editor; use **Run** to execute.

If **oeps-391119** does not appear in the project list, your **Google account** does not have access. Ask a project admin to add your email to the project (e.g. **BigQuery Data Viewer** or **Viewer**). The upload uses the **service account** in `.env`; the console uses your **personal Google account**, so both need access if you want to use the console.

### Option B: Command line or code

You can query BigQuery using the same service account (e.g. `bq` CLI with `GOOGLE_APPLICATION_CREDENTIALS`, or R/Python clients). The repo’s `flask bigquery-export` command can run SQL from a file and export results.

---

## 4. Example queries

Run these in the BigQuery query editor (with project **oeps-391119** selected). Use backticks around the full table path.

**List tables in the dataset:**

```sql
SELECT table_name
FROM `oeps-391119.tabular.INFORMATION_SCHEMA.TABLES`
ORDER BY table_name;
```

**Preview a table:**

```sql
SELECT *
FROM `oeps-391119.tabular.county-2023`
LIMIT 10;
```

**Specific columns:**

```sql
SELECT HEROP_ID, FIPS, TotPop, MedInc, PovP, UnempP
FROM `oeps-391119.tabular.state-2023`
LIMIT 20;
```

**One geographic unit (e.g. county FIPS 06037):**

```sql
SELECT *
FROM `oeps-391119.tabular.county-2023`
WHERE HEROP_ID = '050US06037';
```

**Row count:**

```sql
SELECT COUNT(*) AS row_count
FROM `oeps-391119.tabular.county-1990`;
```

---

## 5. Known issue: NUMERIC decimal places

Registry variables with type **number** are loaded as BigQuery **NUMERIC**. BigQuery NUMERIC allows at most **9 decimal places**. If source data has more (e.g. `22776.5332919661`), the load can fail with:

`Invalid NUMERIC value: ... Field: <field_name>`

The fix is to round numeric values to 9 decimal places before load (see the `bigquery-numeric-decimal-places` issue template in the repo). After that fix is merged, run `flask bigquery-upload --overwrite` again.

---

## References

- Full guide: [Interacting with OEPS Data in BigQuery](https://github.com/healthyregions/oeps/blob/main/docs/src/guides/interacting-with-bigquery.md) (in the repo)
- Upload command: `backend/oeps/commands/bigquery_upload.py`
- BigQuery client: `backend/oeps/clients/bigquery.py`
