OEPS uses Amazon S3 to store data that powers the interactive map and downloadable data packages. This guide covers what is stored in S3, when and how it gets updated, and how to access the buckets.

---

## Overview

| Bucket | Purpose | Region |
|--------|---------|--------|
| **herop-geodata** | Map CSVs, census shapefiles, data packages (DSuite2023), geodata | us-east-2 |
| **herop-oeps** | Data packages (DSuite2018) | us-east-2 |

The backend uses `AWS_BUCKET_NAME` to determine which bucket to upload to. Typically this is set to `herop-geodata` for map data and data packages.

---

## What Gets Stored in S3

### 1. Explorer Map CSVs (`herop-geodata`)

**Path:** `explorer/csvs/`

Subset CSV files that power the interactive map. Each file contains HEROP_ID and the variable columns needed for a specific variable combination.

- **Uploaded by:** `flask build-explorer --map-only --upload-map-data`
- **URL pattern:** `https://herop-geodata.s3.us-east-2.amazonaws.com/explorer/csvs/_XXXXXX.csv`
- **Referenced in:** `explorer/config/sources.json` (the `file` field in each table entry)

### 2. Data Packages (`herop-geodata` or `herop-oeps`)

**Path:** `oeps/`

Zipped data packages (e.g., `oeps-DSuite2023_2026-01-26_no_foreign_keys.zip`).

- **Uploaded by:** `flask create-data-package --config <ConfigName> --skip-foreign-keys --zip --upload`
- **URL pattern:** `https://<bucket>.s3.us-east-2.amazonaws.com/oeps/oeps-<ConfigName>_<date>.zip`
- **Referenced in:** [oeps.healthyregions.org/download](https://oeps.healthyregions.org/download)

### 3. Census Shapefiles / Geodata (`herop-geodata`)

**Path:** `census/`

Zipped shapefiles for geographic boundaries (state, county, tract, zcta by year).

- **Uploaded by:** Maintained separately (see [geodata.healthyregions.org](https://geodata.healthyregions.org) / [github.com/healthyregions/geodata](https://github.com/healthyregions/geodata))
- **URL pattern:** `https://herop-geodata.s3.us-east-2.amazonaws.com/census/<geography>-<year>-500k-shp.zip`
- **Referenced in:** Registry geodata sources (`backend/oeps/registry/geodata_sources/*.json`)

---

## When Data Is Updated to S3

### Automatic (GitHub Actions)

The **Generate Derived Data** workflow runs on pushes to `main` when `backend/oeps/registry/**` or `backend/oeps/data/**` change. It:

1. Runs `flask build-explorer --upload-map-data`
2. Uploads map CSVs to S3
3. Updates `sources.json` with S3 URLs
4. Commits the updated config files back to the repo

**Required GitHub secrets:**
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `AWS_BUCKET_NAME`
- `AWS_REGION`

### Manual

| Command | What uploads to S3 |
|---------|--------------------|
| `flask build-explorer --map-only --upload-map-data` | Map subset CSVs → `explorer/csvs/` |
| `flask create-data-package --config DSuite2023 --skip-foreign-keys --zip --upload` | Data package ZIP → `oeps/` |

Without the `--upload-map-data` or `--upload` flags, no data is sent to S3.

---

## How to Access the S3 Buckets

### Prerequisites

You need AWS credentials with read (or read/write) access to the buckets. These are typically provided by the OEPS project maintainers.

### Option 1: AWS Console

1. Log in to the [AWS Console](https://console.aws.amazon.com/)
2. Go to **S3** and select the bucket (`herop-geodata` or `herop-oeps`)
3. Browse folders and download objects as needed

### Option 2: AWS CLI

1. **Install the AWS CLI:** [Install or update the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)

2. **Configure credentials** (one of these methods):

   **Method A – Environment variables**
   ```bash
   export AWS_ACCESS_KEY_ID="your-access-key"
   export AWS_SECRET_ACCESS_KEY="your-secret-key"
   export AWS_DEFAULT_REGION="us-east-2"
   ```

   **Method B – Named profile**
   ```bash
   aws configure --profile oeps
   ```
   Then enter Access Key ID, Secret Access Key, and default region (`us-east-2`).

3. **List objects:**
   ```bash
   aws s3 ls s3://herop-geodata/ --profile oeps
   aws s3 ls s3://herop-geodata/explorer/csvs/ --profile oeps
   aws s3 ls s3://herop-geodata/oeps/ --profile oeps
   ```

4. **Download a file:**
   ```bash
   aws s3 cp s3://herop-geodata/explorer/csvs/_CCD8E4.csv . --profile oeps
   ```

5. **Download a folder:**
   ```bash
   aws s3 sync s3://herop-geodata/explorer/csvs/ ./local-csvs/ --profile oeps
   ```

### Option 3: Backend `.env` (for uploads)

For running upload commands locally, configure `backend/.env`:

```env
AWS_BUCKET_NAME="herop-geodata"
AWS_REGION="us-east-2"
AWS_ACCESS_KEY_ID="your-access-key"
AWS_SECRET_ACCESS_KEY="your-secret-key"
```

Copy from `backend/.env.example` and fill in real values. **Do not commit credentials to git.**

The AWS CLI will also use these variables if they are exported, or you can use an AWS profile and ensure the profile is used when running Flask.

---

## Public URLs

Many objects are publicly readable. Examples:

| Content | Example URL |
|---------|-------------|
| Map CSV | `https://herop-geodata.s3.us-east-2.amazonaws.com/explorer/csvs/_CCD8E4.csv` |
| Data package | `https://herop-geodata.s3.us-east-2.amazonaws.com/oeps/oeps-DSuite2023_2026-01-26_no_foreign_keys.zip` |
| Census shapefile | `https://herop-geodata.s3.us-east-2.amazonaws.com/census/state-2020-500k-shp.zip` |

You can open these URLs directly in a browser or use them in code (e.g., `sources.json`).

---

## Cleanup: Removing Orphaned Map CSVs

When you change the registry, new subset CSVs are generated and uploaded. Old CSVs may become unused.

**`flask clean-explorer-bucket`** removes S3 objects under `explorer/csvs/` that are **not** referenced in `explorer/config/sources.json`. Run this after a build if you want to clean up orphaned files.

```bash
cd backend
flask clean-explorer-bucket
```

!!! warning
    If `sources.json` is missing, the command will ask for confirmation before deleting all files under `explorer/csvs/`. Use with care.

---

## Troubleshooting

### "Access Denied" or 403 when uploading

- Confirm `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` are set and correct
- Verify the IAM user/role has `s3:PutObject` (and optionally `s3:DeleteObject`) on the bucket
- Confirm `AWS_BUCKET_NAME` and `AWS_REGION` match the bucket

### Map not loading new data

1. Ensure `flask build-explorer --map-only --upload-map-data` was run
2. Confirm `sources.json` has S3 URLs (not local paths) for the `file` fields
3. Commit and deploy the updated `explorer/config/` files

### Data package download returns 404

- Check that the package was uploaded: `aws s3 ls s3://herop-geodata/oeps/` (or `herop-oeps`)
- Confirm the URL in the download page matches the object key in S3
- Ensure the object’s permissions allow public read if the link is public

---

*Last updated: February 2025*
