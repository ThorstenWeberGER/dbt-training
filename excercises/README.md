# dbt training: exercise project

You can run this dbt project in two modes: on Snowflake during training sessions, or locally on DuckDB with no credentials.

## Prerequisites

You need:

- Python 3.9-3.12 (dbt-core doesn't support Python 3.13+ yet)
- pip
- Snowflake account with training credentials (for training sessions)

## Two modes

### Training mode (Snowflake)

Before training starts, the trainer pre-loads all source tables into `DBT_TRAINING.HUBSPOT_RAW`.
You only seed the lookup tables:

```bash
# Create and activate virtual environment (Python 3.12 required — 3.13+ breaks dbt)
py -3.12 -m venv .venv
.venv\Scripts\activate              # Windows
# source .venv/bin/activate         # macOS/Linux

# Install all dependencies (both adapters)
pip install -r requirements.txt

# Install dbt packages (dbt_utils)
dbt deps

# Load lookup seeds only
dbt seed --select country_codes product_categories

# Build all models and run tests
dbt build
```

### Local testing mode (DuckDB, no credentials needed)

> **Why two steps?** DuckDB checks that referenced tables exist when it creates a view.
> `dbt build` tries to create models in parallel with seeds. That fails because
> the source tables don't exist yet. Always run `dbt seed` first.

```bash
# Create and activate virtual environment
py -3.12 -m venv .venv
.venv\Scripts\activate              # Windows
# source .venv/bin/activate         # macOS/Linux

# Install all dependencies
pip install -r requirements.txt

# Install dbt packages (dbt_utils)
dbt deps

# Step 1: Load ALL seeds (simulates Snowflake pre-loaded Bronze + lookup tables)
# Must run BEFORE models — DuckDB validates table existence when creating views
dbt seed --target test

# Step 2: Build all models
dbt run --target test

# Step 3: Run tests (on main: no failures, 1 warning)
dbt test --target test
```

## Viewing results (DuckDB)

To check your results, open the local database in the DuckDB CLI and query the marts:

```bash
# Open DuckDB CLI and query the local database
duckdb dbt_training.duckdb
SELECT * FROM dev.mrt_deals_funnel ORDER BY sort_order;
SELECT * FROM dev.mrt_country_summary ORDER BY contact_count DESC;
SELECT * FROM dev.mrt_patient_prescription ORDER BY prescription_count DESC;
.quit
```

## Project structure

Here's what each folder holds:

```
models/
  1_staging/    Views over HubSpot source tables — rename columns, cast types
  2_silver/     Dimensions (dim_*) and facts (fct_*) — business logic
  3_gold/       Aggregated marts (mrt_*) — reporting layer
macros/
  safe_cast.sql               Safe type casting with optional fallback
  cast_timestamp_tz.sql       Cast to a timestamp with time zone (Snowflake or DuckDB syntax)
  generate_schema_name.sql    Schema routing override (for DuckDB compatibility)
snapshots/
  snap_patients.sql           SCD2 snapshot of patient changes (Module 10)
seeds/
  country_codes.csv           Lookup: country code → name + region
  product_categories.csv      Lookup: category code → label + prescription flag
  raw_*.csv                   Bronze simulation data (DuckDB testing only)
```

## Known deliberate bugs (teaching exercises)

The project has three bugs on purpose. They live on the exercise branches, and you fix each one in the module listed:

| File | Bug | Fixed in |
|------|-----|----------|
| `1_staging/stg_hubspot__pipeline_stages.sql` | `materialized='table'` instead of `'view'` | Module 04 |
| `2_silver/fct_prescription.sql` | `patient_key` and `doctor_key` aliases reversed | Module 06 |
| `3_gold/mrt_country_summary.sql` | Wrong join column (`p.patient_key` instead of `p.country_code`) | Module 08 |

Here's which branch has which bug:

- `stg_hubspot__pipeline_stages.sql`: `dbt-project-module-01---04`, and still on `main`
- `fct_prescription.sql`: `dbt-project-module-01---04`, `dbt-project-module-05` and `dbt-project-module-06-07`
- `mrt_country_summary.sql`: `dbt-project-module-08`

`main` already has the fixes for the last two bugs.
