This page documents useful commands you may need when working on the Lamorinda Spirit Van project during local development, testing, and debugging.

---

# Rake Tasks Reference

This project includes several custom rake tasks for data import, database management, and maintenance. All CSV data files live in `lib/tasks/` (for development) or can be placed in `/tmp/` (for production).

---

## 1. `setup:all` — Full Database Reset & Import

**File:** `lib/tasks/setup_and_import.rake`

**What it does:** A nuclear option that completely rebuilds the database from scratch. It drops the database, recreates it, runs all migrations, seeds it, and then runs the full data import pipeline (`import:all`).

**Invoke:**

```bash
rake setup:all
```

**Warning:** This destroys all existing data. Use with care, especially in production.

**Execution order:**

1. `db:drop`
2. `db:create`
3. `db:migrate`
4. `db:seed`
5. `import:all`

---

## 2. `import:all` — Run the Full Import Pipeline

**File:** `lib/tasks/import.rake`

**What it does:** Orchestrates the complete data import in the correct dependency order. Imports drivers first, then passengers, then rides month-by-month (Jan, Feb, March, April), and finally Blazer dashboard queries.

**Invoke:**

```bash
rake import:all
```

**Execution order:**

1. `import:drivers`
2. `import:real_passengers`
3. `import:rides_month[jan]`
4. `import:rides_month[feb]`
5. `import:rides_month[march]`
6. `import:rides_month[april]`
7. `blazer:import`

**Note:** If you add new months of ride data, you need to add additional `invoke`/`reenable` lines to this file.

---

## 3. `import:drivers` — Import Driver Records

**File:** `lib/tasks/import_drivers.rake`

**What it does:** Imports driver records from `lib/tasks/drivers.csv`. Uses `find_or_initialize_by` on the driver name, so it is safe to re-run (it updates existing drivers rather than creating duplicates).

**Invoke:**

```bash
rake import:drivers
```

**CSV location:** `lib/tasks/drivers.csv`

**CSV columns:** `name`, `email`, `phone`, `active`

---

## 4. `import:real_passengers` — Import Passenger & Address Records

**File:** `lib/tasks/import_passengers.rake`

**What it does:** Imports passengers and their home addresses from `lib/tasks/REAL_passengers_data.csv`. Creates `Address` records first (finding existing matches by street/city/zip), then creates `Passenger` records linked to those addresses. Runs inside a database transaction for consistency.

**Invoke:**

```bash
rake import:real_passengers
```

**CSV location:** `lib/tasks/REAL_passengers_data.csv`

**CSV columns:** `Name`, `Address`, `City`, `Zip`, `Phone`, `Alt Phone`, `Bday`, `Race`, `Hispanic`, `Wheelchair`, `Low Income`, `Disabled`, `Caregiver`, `Notes`, `Email`, `Date Registered`, `Audit: Date, Status`, `LMV Member`, `Returned Mail Updates`, `Rqsted Newsletter by EMAIL`

**Important:** This task does **not** deduplicate passengers on re-run. Running it twice will create duplicate passenger records. Always run `setup:all` or clear passengers manually before re-importing.

---

## 5. `import:rides_month[month]` — Import Rides & Shifts for a Given Month

**File:** `lib/tasks/import_rides.rake`

**What it does:** The largest and most complex import task. Imports ride and shift data from a month-specific CSV file. It is **idempotent per month** — it deletes all existing rides/shifts for that month's `source` tag before importing, so it can be safely re-run.

The task runs in three passes:

1. **Pass 1 — Addresses:** Parses destination addresses from the CSV and creates/matches `Address` records using smart matching (exact match, then street+city match, then name-based fuzzy match).
2. **Pass 2 — Shifts:** Creates `Shift` records linking drivers to dates, shift types, and van numbers.
3. **Pass 3 — Rides:** Creates `Ride` records, interpreting multi-stop journeys. Handles single rides, round trips, and multi-destination chains. Links sequential rides via `next_ride_id`.

**Invoke:**

```bash
rake import:rides_month[jan]
rake import:rides_month[february]
rake import:rides_month[march]
rake import:rides_month[april]
```

**CSV file resolution order (first match wins):**

1. `/tmp/rides_{month}.csv` (e.g., `/tmp/rides_january.csv`)
2. `/tmp/rides_{abbrev}.csv` (e.g., `/tmp/rides_jan.csv`)
3. `lib/tasks/rides_{month}.csv`
4. `lib/tasks/rides_{abbrev}.csv`

**Key behaviors:**

- The `source` tag is set to `{month}_2024` (e.g., `jan_2024`). Existing data with that source is deleted before import.
- Driver names from the CSV are normalized via a `DRIVER_NAME_MAPPING` hash (e.g., `"John S"` maps to `"John S."`, `"Anne"` maps to `"Anna Wah"`). If you add new drivers with informal names in the CSV, add them to this mapping.
- Passenger names are converted from `"Last, First"` CSV format to `"First Last"` for database lookup.
- The `ride_count` column determines how many individual ride legs to create per row (1 = one-way, 2 with 1 destination = round trip, etc.).

**Prerequisites:** Drivers and passengers must be imported first (`import:drivers`, `import:real_passengers`).

---

## 6. `import:status` — Show Import Status & Usage Help

**File:** `lib/tasks/import_rides.rake` (bottom of file)

**What it does:** Displays a summary of what months have already been imported (ride and shift counts per source), plus usage examples.

**Invoke:**

```bash
rake import:status
```

---

## 7. `import:data[file_path,model_name]` — Generic CSV-to-Model Importer

**File:** `lib/tasks/import_data.rake`

**What it does:** A generic, model-agnostic CSV importer. Give it any CSV file and an ActiveRecord model name, and it dynamically maps CSV column headers to model attributes (converting header names to `snake_case`). Handles type coercion for integers, floats, booleans, dates, and datetimes based on the model's column types.

**Invoke:**

```bash
rake import:data['db/passengers.csv','Passenger']
rake import:data['path/to/file.csv','ModelName']
```

**Note:** This is a utility/convenience task. The more specialized importers above are preferred for production data since they handle edge cases, deduplication, and relationships.

---

## 8. `blazer:export` / `blazer:import` — Backup & Restore Blazer Dashboard Queries

**File:** `lib/tasks/blazer_backup.rake`

**What it does:** Exports all Blazer SQL queries (name, description, statement, data source) to a `blazer_queries.yml` YAML file, or imports them back. Uses `find_or_create_by!` on the query name during import, so it will not create duplicates.

**Invoke:**

```bash
# Export all Blazer queries to blazer_queries.yml
rake blazer:export

# Import Blazer queries from blazer_queries.yml
rake blazer:import
```

**File location:** `blazer_queries.yml` in the project root.

---

## Typical Workflow for a Fresh Setup

```bash
# 1. Full reset: drop DB, migrate, seed, and import everything
rake setup:all

# 2. Or, if the DB already exists and is migrated, just import:
rake import:all

# 3. Check what has been imported:
rake import:status
```

## Adding a New Month of Ride Data

1. Place the CSV file as `lib/tasks/rides_{month}.csv` (e.g., `rides_may.csv`).
2. Run `rake import:rides_month[may]`.
3. If you want it included in the `import:all` pipeline, add `invoke`/`reenable` lines to `lib/tasks/import.rake`.

---

## Running Tests

Use the following commands to verify that everything is working:

```bash
bundle exec rspec      # Run RSpec unit and integration tests
bundle exec cucumber   # Run Cucumber feature tests
```

---

## Viewing Code Coverage

After running tests, you can open the SimpleCov HTML report locally:

### macOS
```bash
open coverage/index.html
```

### WSL / Linux
First, ensure `xdg-utils` is installed:

```bash
sudo apt install -y xdg-utils  # -y auto-confirms installation
```

Then open the report with:

```bash
xdg-open coverage/index.html
```

This report shows line-by-line test coverage for the codebase, including both RSpec and Cucumber tests.

---

## Running Just the Docs

We use [Just the Docs](https://just-the-docs.github.io/just-the-docs/) to manage the user instruction site.  
If the application changes in a way that affects user behavior, the corresponding help documentation should be updated. 

To run the documentation site locally, use the following commands:

```
cd docs
bundle exec jekyll server
```

The documentation is published online via [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site#publishing-with-a-custom-github-actions-workflow).
We adopt the "Publishing with a custom GitHub Actions workflow" approach for deployment.

---

## Deploying to Heroku (Manual Workflow)

If you need to manually push local changes to Heroku and reinitialize the remote database, follow the steps below.

### 1. Log in to Heroku CLI

If this is your first time using Heroku CLI on this machine, log in via:

```
heroku login -i
```

This will open a browser window to authenticate your Heroku account.

---

### 2. Check your local branch and available Heroku apps

```
git branch --show-current   # Shows your current Git branch
heroku apps                 # Lists your Heroku apps
```

---

### 3. Add the Heroku remote (if not already set)

Check whether the `heroku` remote is configured:

```
git remote -v
```

If not, add it by replacing `<your-app-name>` with your actual Heroku app name:

```
heroku git:remote -a <your-app-name>
```

You should now see `heroku` listed as a Git remote.

---

### 4. Push local code to Heroku's `main` branch

Replace `your-branch-name` with the result of `git branch --show-current`:

```
git push heroku your-branch-name:main
```

Example:

```
git push heroku 85-feat-password-reset-emails:main
```

---

### 5. Reset and reinitialize the remote database

⚠️ This will **delete all data** in the remote Heroku PostgreSQL database:

If you are using the default remote (heroku):
```
heroku pg:reset --confirm <your-heroku-app-name>
heroku run rake db:migrate
heroku run rake db:seed
heroku run rake import:all
heroku restart
```

If you are using a custom remote (e.g., my):
```
heroku pg:reset --remote my --confirm <your-heroku-app-name>
heroku rake db:migrate --remote my
heroku rake db:seed --remote my
heroku rake import:all --remote my
heroku restart --remote my
```

---

### ✅ Optional: Rename the Heroku remote

To simplify future command usage, you can rename the `heroku` remote:

```
git remote rename heroku my
```

After this, use `--remote my` instead of `--remote heroku` in all future commands.

---

If you are running into environment or setup issues, please refer to the [Getting Started](https://github.com/cs169/lamorinda-spirit-van/wiki/Getting-Started) page for full setup instructions.  
Before deploying to Heroku, make sure all required environment variables have been properly configured. See [Environment Configuration](https://github.com/cs169/lamorinda-spirit-van/wiki/Environment-Configuration) for details.