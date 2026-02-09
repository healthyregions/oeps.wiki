## Summary

The Metadata Docs page ([oeps.healthyregions.org/docs](https://oeps.healthyregions.org/docs)) was not displaying variables for the Access MOUDs (Medications for Opioid Use Disorder) metadata. This document describes what happened, how the docs page works, and how to resolve similar issues.

---

## What Happened

The documentation page gets its variable data from the **registry** via a build process. When the Access MOUDs section failed to show variables, it indicated a disconnect between:

1. The registry metadata and variables
2. The generated `explorer/meta/variables.json` file that the docs page consumes

---

## How the Documentation Page Works

### Data Flow

```
Registry (backend) → flask build-explorer --docs-only → explorer/meta/variables.json → Docs Page (Next.js)
```

### Key Components

| Component | Location | Purpose |
|-----------|----------|---------|
| Registry | `backend/oeps/registry/` | Source of truth for variables, metadata, and theme structure |
| Metadata | `backend/oeps/registry/metadata/*.json` | Defines themes, constructs, and links to markdown docs |
| Variables | `backend/oeps/registry/variables/*.json` | Variable definitions with `metadata` and `table_sources` |
| Build command | `flask build-explorer --docs-only` | Generates `explorer/meta/variables.json` from registry |
| Docs page | `explorer/pages/docs/index.js` | Renders variables from `explorer/meta/variables.json` |

### Build Logic

The `build_docs_config()` function in `backend/oeps/clients/explorer.py`:

1. Iterates through `registry.theme_tree` (themes → constructs → metadata)
2. For each metadata entry, collects all variables where `v.metadata == metadata_name`
3. Outputs entries to `variables.json` with Variable Construct, Variable Proxy, Variables list, Source, Spatial Scale, and Years
4. An entry is only added if `len(titles) > 0` (at least one variable found)

---

## Root Causes (Common Scenarios)

### 1. Stale or Missing Generated Files

**Symptom:** Variables don't appear after registry changes.

**Cause:** The `explorer/meta/variables.json` file was not regenerated after updates to the registry.

**Resolution:**

```bash
cd backend
flask build-explorer --docs-only
```

Commit and deploy the updated `explorer/meta/variables.json` (and related meta files).

---

### 2. Metadata Not in Theme Tree

**Symptom:** An entire metadata section (e.g., Access MOUDs) is missing from the docs page.

**Cause:** The metadata JSON file may have an invalid `theme` value. Valid themes are defined in `backend/oeps/config.py` (`THEME_ORDER`): Geography, Social, Environment, Economic, Policy, Outcome, Composite.

**Check:** Inspect `backend/oeps/registry/metadata/Access_MOUDs.json`:

```json
{
  "name": "Access_MOUDs",
  "theme": "Environment",
  "construct": "Spatial Access to MOUDs",
  "proxy": "...",
  "url": "...",
  "source": "...",
  "source_long": "..."
}
```

**Resolution:** Ensure `theme` matches one of the allowed values. Fix in Pages CMS or by editing the JSON file directly.

---

### 3. Variables Missing `metadata` or `table_sources`

**Symptom:** Some variables under a metadata section are missing.

**Cause:** Variables must have `metadata` set to the metadata document name (e.g., `Access_MOUDs`) and ideally have at least one `table_sources` entry for years and spatial scale to display correctly.

**Check:** Run registry validation:

```bash
cd backend
flask validate-registry
```

**Resolution:** Update variable JSON files to ensure correct `metadata` and `table_sources`. Use `flask update-variable-table-sources` if variables were added to CSVs but not yet linked.

---

### 4. Pages CMS Sync Issues

**Symptom:** Changes in Pages CMS don't appear in the registry.

**Cause:** Metadata and variables are managed via Pages CMS (`.pages.yml`). If the CMS and registry are out of sync, the build will use stale data.

**Resolution:** Ensure Pages CMS changes are committed to the registry path (`backend/oeps/registry/metadata` and `backend/oeps/registry/variables`). Then rebuild:

```bash
flask build-explorer --docs-only
```

---

## Resolution Steps (Checklist)

When the documentation page is not displaying variables for a metadata section:

1. **Verify registry metadata exists**
   - Check `backend/oeps/registry/metadata/<MetadataName>.json`
   - Confirm `theme` and `construct` are set correctly

2. **Verify variables reference the metadata**
   - Ensure variables have `"metadata": "<MetadataName>"` in their JSON
   - Run `flask validate-registry` to catch invalid references

3. **Regenerate docs config**
   ```bash
   cd backend
   flask build-explorer --docs-only
   ```

4. **Verify generated output**
   - Check `explorer/meta/variables.json` for the expected theme/construct/entry
   - Ensure the Variables array is populated

5. **Deploy**
   - Commit the updated `explorer/meta/` files
   - Deploy the frontend so the new `variables.json` is served

---

## Related Documentation

- **Map vs. Data Package:** The map page gets data from the registry directly; the downloadable data package uses package rules. See `QUESTION_FOR_MARYNIA_Map_Bk_Wk.md` for decisions about Bk/Wk variables.
- **2023 Data Package:** See `UPDATE_2023_DATA_PACKAGE.md` for regenerating the DSuite2023 data package.
- **Explorer provisioning:** See `docs/src/guides/provisioning-oeps-explorer.md` for full build-explorer usage.

---

## Commands Reference

| Command | Purpose |
|---------|---------|
| `flask build-explorer --docs-only` | Regenerate docs page config (variables.json, csvDownloads.json, etc.) |
| `flask build-explorer` | Full build (docs + map config) |
| `flask validate-registry` | Validate registry variable/metadata references |
| `flask update-variable-table-sources` | Sync variable `table_sources` from CSV column presence |

---

*Last updated: February 2025*
