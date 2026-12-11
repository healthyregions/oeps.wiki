OEPS public files used to live in the SDOH AWS account bucket `herop-geodata`. They now live in the OEPS AWS account bucket `oeps-geodata`. Netlify and BigQuery did not move. Interactive download hosting is separate (see the [ECS Express Mode wiki](https://github.com/healthyregions/oeps/wiki/AWS:-Host-the-interactive-download-API-on-ECS-Express-Mode) and #437).

This page is the ops record for the geodata cutover: what moved, which issues covered it, how prefixes work, and what to keep doing.

Do **not** delete `herop-geodata` as part of this work. It was left intact on purpose.

## What is running now

| Item | Value |
| --- | --- |
| OEPS AWS account | `uiuc-ggis-oeps` (`195729562362`) |
| Old SDOH AWS account | `uiuc-herop-sdohplace` (`076423554876`) - owns `herop-geodata`; do not use for new OEPS uploads |
| Region | `us-east-2` |
| Login | https://aws.illinois.edu/ - Log in to AWS, not GovCloud |
| New public bucket | `oeps-geodata` |
| Old public bucket | `herop-geodata` (still present; do not empty/delete here) |
| Public host | `https://oeps-geodata.s3.us-east-2.amazonaws.com` |
| CLI profile | `oeps` (do not overwrite the default profile) |
| Actions IAM user | `github-actions-oeps-geodata` (write limited to `oeps-geodata`) |

```
aws login --profile oeps --region us-east-2
aws sts get-caller-identity --profile oeps --region us-east-2
```

Caller should be under account `195729562362`.

## Why a new bucket

An S3 bucket cannot move between AWS accounts. The name `herop-geodata` stayed in the SDOH account. OEPS created `oeps-geodata` in `uiuc-ggis-oeps`, copied objects, then switched public URLs and upload secrets.

## What was copied

From #439 close notes (source: `herop-geodata`):

Top-level prefixes on the old bucket included: `census/`, `explorer/`, `oeps/`, `oepsEx/`, `sdohplace/`, `tmp/`.

Copied into `oeps-geodata` for OEPS:

- `oeps/` - data packages / public alias boundaries (49 objects at copy time)
- `census/` - registry / Explorer canonical boundaries (69 objects at copy time)
- `explorer/` - explorer CSV assets needed for the URL cutover (#440 / #453)

Not copied into the OEPS cutover (left on SDOH / old bucket):

- `sdohplace/`
- `matrices-collab-notebook` (explicit non-goal)
- other non-OEPS prefixes

After copy, objects must be anonymously readable on the new host (`GetObject` / public-read consistent with other public keys). Spot-check at least one package zip and one `.pmtiles` or explorer CSV.

## Two prefixes: `census/` and `oeps/`

Same geometries, two key prefixes. Keep them in sync.

| Prefix | Used by |
| --- | --- |
| `census/` | Registry `geodata_sources`, Explorer downloads, data packages |
| `oeps/` | `metadata/Geographic_Boundaries.md`, SDOH Metadata Manager coverage URLs (including block group) |

Rules:

- Do **not** retarget registry or Explorer paths from `census/` to `oeps/`.
- When regenerating geography (usually [healthyregions/geodata](https://github.com/healthyregions/geodata)), publish under `census/` **and** copy matching `shp.zip` / `.geojson` / `.pmtiles` under `oeps/` (including `bg-*`).
- #458 was the block-group gap: `census/bg-2018-*` existed; `oeps/bg-2018-*` did not until the same-bucket copy.

Repo docs for this: `docs/src/registry/data-model.md`, `docs/src/guides/merging-data-into-oeps.md`, #459.

Example same-bucket alias copy:

```
aws s3 cp s3://oeps-geodata/census/bg-2018-500k-shp.zip \
          s3://oeps-geodata/oeps/bg-2018-500k-shp.zip \
          --profile oeps --region us-east-2
```

Match ACL / public-read behavior of a known-good object such as `oeps/county-2018-500k-shp.zip`. After copy, anonymous HEAD must be **200** (S3 often returns **403**, not 404, for a missing key when listing is denied).

## URL cutover

#453 replaced hardcoded `herop-geodata.s3.us-east-2.amazonaws.com` with `oeps-geodata.s3.us-east-2.amazonaws.com` in registry, explorer meta, docs, and scripts.

Registry geodata `path` values stay under `/census/...`. Explorer download meta derives from those paths (`backend/oeps/clients/explorer.py` -> `csvDownloads.json` / `geodataDownloads.json`).

After any secret or path change that regenerates explorer config, run **Generate Derived Data** so `sources.json` and uploaded explorer CSVs match the current bucket. Running that workflow with **old** secrets rewrote URLs back to `herop-geodata` once; fix by updating secrets (#454) and re-running.

## GitHub Actions secrets

Repo secrets (names unchanged):

- `AWS_BUCKET_NAME` = `oeps-geodata`
- `AWS_REGION` = `us-east-2`
- `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` = keys for IAM user `github-actions-oeps-geodata`

Do not paste secret values into this wiki, git, or chat. Local helper files under `credentials/` are gitignored.

After rotating or first setting secrets, re-run **Generate Derived Data** on `main` and confirm:

- Commit/config contains `oeps-geodata` URLs and no `herop-geodata` URLs
- A sample `https://oeps-geodata.s3.us-east-2.amazonaws.com/explorer/csvs/...` returns 200

Optional: **Create Data Packages** to confirm package zips land in the same bucket.

## CORS

Explorer map `fetch` against S3 needs bucket CORS on `oeps-geodata` (match the working policy from `herop-geodata`). Missing CORS shows as browser "Failed to fetch" even when the object HEAD is 200.

## Check

Anonymous package:

```
https://oeps-geodata.s3.us-east-2.amazonaws.com/oeps/oeps-DSuite2018-state.zip
```

Canonical boundary (registry / Explorer):

```
https://oeps-geodata.s3.us-east-2.amazonaws.com/census/county-2018-500k-shp.zip
```

Public alias boundary (docs / Metadata Manager):

```
https://oeps-geodata.s3.us-east-2.amazonaws.com/oeps/county-2018-500k-shp.zip
```

Block group alias (#458):

```
https://oeps-geodata.s3.us-east-2.amazonaws.com/oeps/bg-2018-500k-shp.zip
```

Production:

- Data Access: https://oeps.healthyregions.org/download - links should be `oeps-geodata`, packages download
- Map: https://oeps.healthyregions.org/map - choropleth loads from `oeps-geodata` explorer CSVs (CORS OK)

Old host should still resolve for leftover consumers until they switch; do not delete the old bucket from this checklist.

## Do not

- Point new OEPS uploads at `herop-geodata` or the SDOH account
- Retarget Explorer/registry geodata paths to the `oeps/` prefix
- Delete or empty `herop-geodata` as part of routine OEPS ops
- Put IAM secret values, BQ private keys, or access keys in this wiki
- Treat #437 / ECS hosting as the same workstream as this bucket migration (related epic, separate wiki)

## Related issues

Parent epic: [#438 - Move OEPS AWS onto uiuc-ggis-oeps](https://github.com/healthyregions/oeps/issues/438) (closed).

| Issue / PR | What it did |
| --- | --- |
| [#437](https://github.com/healthyregions/oeps/issues/437) | Host Flask interactive download on `uiuc-ggis-oeps` (ECS). Done before the bucket cutover; documented on the ECS wiki. |
| [#439](https://github.com/healthyregions/oeps/issues/439) | Create `oeps-geodata` and copy `oeps/` + `census/` from `herop-geodata`. Old public URLs left unchanged. |
| [#440](https://github.com/healthyregions/oeps/issues/440) / [#453](https://github.com/healthyregions/oeps/pull/453) | Point repo public URLs at `oeps-geodata.s3.us-east-2.amazonaws.com`. Also required an `explorer/` copy for map/CSV assets. |
| [#454](https://github.com/healthyregions/oeps/issues/454) | Point GitHub Actions `AWS_*` secrets at OEPS account + `oeps-geodata` (IAM user `github-actions-oeps-geodata`). |
| [#455](https://github.com/healthyregions/oeps/issues/455) | Production smoke: Data Access zips, explorer CSV/map, confirm old bucket still intact. |
| [#458](https://github.com/healthyregions/oeps/issues/458) | Same-bucket alias: copy `census/bg-2018-*` to `oeps/bg-2018-*` for Metadata Manager / Geographic Boundaries. |
| [#459](https://github.com/healthyregions/oeps/issues/459) | Document the standing `census/` vs `oeps/` dual-prefix rule in repo docs. |

SDOH consumers (outside this repo's code):

- OEPS indicators: [#441](https://github.com/healthyregions/oeps/issues/441), [#442](https://github.com/healthyregions/oeps/issues/442)
- Metadata Manager: [SDOHPlace-MetadataManager#95](https://github.com/healthyregions/SDOHPlace-MetadataManager/issues/95), [#96](https://github.com/healthyregions/SDOHPlace-MetadataManager/issues/96)
