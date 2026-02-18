
Data packages can be generated from data in OEPS based on the [Frictionless Data spec](https://specs.frictionlessdata.io). Each package bundles CSVs, geometry files, schemas, and metadata for a subset of variables and geographies.

Package configurations live in `backend/oeps/data/package_rules/`. The current packages are **DSuite2018** and **DSuite2023**.

!!! tip ""
    [View in CLI reference &rarr;](../reference/cli/command-line-reference.md#create-data-package)

## Create a data package

### Basic usage

```shell
cd backend
flask create-data-package -c <config-name> --zip --overwrite
```

Example for DSuite2023:

```shell
flask create-data-package -c DSuite2023 --skip-foreign-keys --zip --overwrite
```

### Common options

| Option | Description |
|--------|-------------|
| `-c`, `--config` | Package config name (e.g. `DSuite2018`, `DSuite2023`) |
| `--zip` | Zip the output package |
| `--upload` | Upload the zip to S3 after creation |
| `--overwrite` | Allow overwriting existing output |
| `--skip-validation` | Skip Frictionless validation (recommended; validation breaks on shapefile foreign keys) |
| `--skip-foreign-keys` | Omit foreign keys in the package (required for DSuite2023) |
| `--stable-name` | Use a fixed output name without date (e.g. `oeps-DSuite2018.zip`) |

### Package-specific commands

**DSuite2018:**

```shell
flask create-data-package -c DSuite2018 --zip --upload --skip-validation --stable-name --overwrite
```

**DSuite2023** (uses `--skip-foreign-keys`):

```shell
flask create-data-package -c DSuite2023 --zip --upload --skip-validation --stable-name --skip-foreign-keys --overwrite
```

### Output location

By default, output is written to `backend/.temp/data-packages/`. With `--stable-name`, files are named:

- `oeps-DSuite2018.zip`
- `oeps-DSuite2023_no_foreign_keys.zip`

## Upload to S3

### Local upload with `--upload`

To create and upload in one step, use `--upload`:

```shell
flask create-data-package -c DSuite2018 --zip --upload --skip-validation --stable-name --overwrite
```

The upload uses credentials from `backend/.env`. Ensure these variables are set:

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `AWS_BUCKET_NAME` (e.g. `herop-geodata`)
- `AWS_REGION` (e.g. `us-east-2`)

!!! important "Credentials source"
    The Flask command reads AWS credentials from `.env`. The `aws s3 cp` CLI uses a different credential source (e.g. `~/.aws/credentials`). If `aws s3 cp` fails with `AccessDenied`, use `flask create-data-package --upload` instead.

### S3 paths

Uploaded packages go to:

- `s3://herop-geodata/oeps/oeps-DSuite2018.zip`
- `s3://herop-geodata/oeps/oeps-DSuite2023_no_foreign_keys.zip`

These match the links on the [OEPS download page](https://oeps.healthyregions.org/download#data-packages).

## GitHub Action

A workflow automatically creates and uploads data packages when package rules change.

**Triggers:**

- Push to `main` when files under `backend/oeps/data/package_rules/**` change
- Manual run via **Actions → Create Data Packages → Run workflow**

**Behavior:** For each config (DSuite2018, DSuite2023), it runs the create command with `--zip`, `--upload`, `--skip-validation`, and `--stable-name`, using the repo’s AWS secrets.

!!! note "First run after merging the workflow"
    If you merge the workflow but do not change `package_rules/`, the workflow will not run automatically. Use **Run workflow** manually once to upload the initial stable-named packages.

## Download page

The OEPS Explorer download page links to these S3 URLs:

- DSuite2018: `https://herop-geodata.s3.us-east-2.amazonaws.com/oeps/oeps-DSuite2018.zip`
- DSuite2023: `https://herop-geodata.s3.us-east-2.amazonaws.com/oeps/oeps-DSuite2023_no_foreign_keys.zip`

Using `--stable-name` keeps these URLs constant so the download page does not need updates when packages are rebuilt.

## Validation notes

Frictionless validation fails when foreign keys reference shapefiles. Use `--skip-validation` to bypass this. DSuite2023 also requires `--skip-foreign-keys` because of these constraints. See the `data-package-frictionless-validation` issue template in the repo for more context.