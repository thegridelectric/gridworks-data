# Gridworks Data

This project contains code related to working with databases in the GridWorks ecosystem.

Our platform is PostgreSQL, with the TimescaleDB (+toolkit) extensions for efficiently handling time-series data.

## Not part of the production control path

This database, and everything that writes to it (the journal keeper, the web app's read paths), is an observability layer: a downstream recorder of what the production system emits. The production control system — the SCADA in each house, its LTN, the MarketMaker — never reads this database to make a control decision, and keeps running unaffected when it is down, slow, or in the middle of a migration. Each production node owns its own state locally; heavy analysis over a node's data is sent out from the node to a stateless service, never pulled from here.

## Prerequisites

* **Docker Engine** — to run PostgreSQL+TimescaleDB locally.
  (If you have previously set up the RabbitMQ server from `gridworks-base`, you should already have Docker.)
* **`psql`** PostgreSQL command-line client (any modern version; tested with 14.x and 18.x).
  Install via your package manager (e.g. `brew install libpq && brew link --force libpq` on macOS, `sudo apt install postgresql-client` on Linux). Check with `psql --version`.
  *(Optional: `pgAdmin` as a GUI for inspecting the database.)*
* **Python ≥ 3.12** and `uv` (per the rest of the GridWorks toolchain).

## Database Setup

The following steps will get you set up to run with the database, either locally or on a managed Tiger Cloud instance.

### Local Pre-requisite: PostgreSQL+TimescaleDB container

If running locally, you'll need to start by pulling the official TimescaleDB image and starting a container. **You need the `-ha` variant** for PostgreSQL v18 and TimescaleDB v2.25 — without `-ha` you'll get the "lite" version of TimescaleDB which is missing required functionality.

If you don't already have a PostgreSQL listener on port 5432, map `5432:5432`. If you do (native install, or another Docker postgres), pick a free port and map `<HOST_PORT>:5432` instead (e.g. `5433:5432`).

Pick a `POSTGRES_PASSWORD` — this becomes the password for the built-in `postgres` superuser; record it locally (e.g. in `.env`), don't commit it.

Concrete `docker run` example (uses 5433 and a placeholder password):

    docker run -d \
      --name gw-data-pg \
      -e POSTGRES_PASSWORD=changeme \
      -p 5433:5432 \
      timescale/timescaledb-ha:pg18-ts2.25

Verify the container is healthy: `docker ps` should show it up, and `PGPASSWORD=changeme psql -h 127.0.0.1 -p 5433 -U postgres -c "SELECT version();"` should return PostgreSQL 18.x.

Detailed instructions and alternative configurations: https://www.tigerdata.com/docs/self-hosted/latest/install/installation-docker

### Database Setup

This repo includes a numbered sequence of scripts in the `src/gw_data/db/scripts` folder that will get you up and running.

#### 0. (Local-Only) Create the Database

This step is not required (or even possible) on a Tiger Cloud managed server.

Run `0_db_create.sql` as the `postgres` user to create the `tsdb` database and add the `timescaledb` extension.

    psql -d "postgresql://127.0.0.1:<PORT>/" -U postgres -f src/gw_data/db/scripts/0_server_init.psql

* Replace `<PORT>` with the host port you mapped to 5432 (e.g. `5433`).
* You'll be prompted for the `postgres` user password (i.e., the one you previously set as `POSTGRES_PASSWORD` in your `docker run` command).

#### 1. Create the Users

Run `1_db_user_setup.psql` as follows to create the users we need. This script can be run as the `postgres` user locally, or the `tsdbadmin` user in Tiger Cloud.

    psql -d "postgresql://<SERVER>:<PORT>/" -U <postgres|tsdbadmin> -f src/gw_data/db/scripts/1_db_user_setup.psql

* Replace `<SERVER>` with the database server address (e.g., `127.0.0.1` when running locally).
* Again, replace `<PORT>` with your mapped host port.
* Again, you'll be prompted for the `postgres` user password.

This script creates six user roles, named by consumer: `gw_admin` (full ownership), `gw_journalkeeper` (insert/update/delete), and four select-only roles — `gw_visualizer` (the web API), `gw_alerts` (gwalert), `gw_analyst` (people and ad-hoc analysis), `gw_sysmon` (the systems monitor) — with role-level statement timeouts (10 s for the services, 2 min for the human readers; long jobs use `SET LOCAL statement_timeout` per transaction).

**Note: the script uses `psql`'s interactive `\password` meta-command five times** (once for each user). It must be run **interactively** — it will prompt for each password as it runs and cannot be piped or run via CI:

You'll be prompted for new passwords for each of the users. Pick whatever you like and record them somewhere.

**Local dev convention: password = role name.** For the local container, run `1_db_user_setup_dev.psql` instead — it creates the same five roles non-interactively, each with password = role name (`gw_admin`/`gw_admin`, …):

    psql -d "postgresql://127.0.0.1:<PORT>/" -U postgres -f src/gw_data/db/scripts/1_db_user_setup_dev.psql

Consumers of this database (journalkeeper, gwalert, …) ship default `db_url`s that assume this convention, so a fresh checkout runs against the local container with no `.env`. Never use it on a shared or production server; the interactive script above is the production path.

**Reset shortcut:** if your local DB ever gets into a weird state, you can wipe it and start over with:

    psql -d "postgresql://127.0.0.1:<PORT>/" -U postgres -f src/gw_data/db/scripts/_XX_drop_all.sql

#### 2. Create the `gridworks` Schema

Run `2_db_schema_setup.sql` as follows to create our private `gridworks` schema and apply appropriate permissions. This should be run as the `gw_admin` user.

    psql -d "postgresql://<SERVER>:<PORT>/" -U gw_admin -f src/gw_data/db/scripts/2_db_schema_setup.psql

* Again, replace `<SERVER>` with the database server address.
* Again, replace `<PORT>` with your mapped host port.
* This time you'll be prompted for the `gw_admin` user password.

#### 3. Run the Alembic Migrations

Next we need to run the database migrations we've defined with Alembic to create the tables, etc. that we need.

But first we need to update our .env file. Copy `template.env` (at the repo root) to `.env`:

    cp template.env .env

Then, edit `.env` as follows:
* Replace `<SERVER>` with the database server address (e.g., `127.0.0.1` when running locally).
* Replace `<%PASSWORD%>` in `GW_DATA_DB_URL` with the `gw_admin` password you just set.
* Replace `<%PORT%>` with the host port you mapped to 5432 (e.g. `5433`).

Now we can run `3_db_alembic_upgrade.sh` as follows:

    `sh src/gw_data/db/scripts/3_db_alembic_upgrade.sh`

This should create 11 tables in the `gridworks` schema: `alembic_version`, `connectivity_edges`, `g_nodes`, `house_operating_status`, `layouts`, `messages`, `reading_channels`, `readings`, `unit_scale`, `user_installation_roles`, `users`. Nothing about a person is in this database: customer contact data and addresses live in the private customer store, keyed by the house's TerminalAsset GNodeId.

Verify with `psql -d "postgresql://<SERVER>:<PORT>/tsdb" -U gw_admin -c "\dt gridworks.*"`.

#### 4. Seed the Database

With the database created, `gw_admin` ready, and `.env` filled in, you can seed some initial data:

    uv run python ./src/gw_data/db/scripts/1_db_seed.py

**Note: the seed script is also interactive** — it uses Python's `getpass` to prompt for passwords for two seeded users (`admin` and `beech-user`). It must be run from a real terminal (no piping). The seed populates a small set of dev users and, per house, the LeafTransactiveNode and TerminalAsset g_nodes.

In the future we will have a more comprehensive seeding process that will ingest some actual message data.

## The cached hourly table

`gridworks.cached_hourly_data` is one row per house per hour: the energies,
average temperatures, hour-start tank temperatures, relay and heat-call
fractions, weather and prices that the web API's hourly download and
hourly-electricity routes read. Every row is computed by
`gridworks.calc_hourly_data` from `readings` through `readings_1hr` and
`unit_scale`; the table is a cache of that function, nothing in it is
written by hand. The weather columns read the weather GNode's observed
channels, which sit under its own alias (`hw1.isone.weather`) and are
joined to every house by hour: `oat_f` and `ws_mph` are the KMLT
station's observation, the model gridpoint's where the station has none,
and the house's own forecast where neither exists; `oat_source` and
`ws_source` name the channel each hour's value was read from; `ghi_w_m2`
is the gridpoint's irradiance.

Two things fill it:

* **The scheduled job.** `gridworks.refresh_cached_hourly_data` is a
  TimescaleDB job (migration `a7f151e8163f`) that runs every 30 minutes and
  recomputes the last two days: delete the window, insert the function's
  rows for it. Readings that arrive late and layout changes within two days
  correct themselves this way.
* **The backfill script**, for everything older than two days:

      uv run python src/gw_data/db/scripts/misc/refresh_all_cached_hourly_data.py [START] [FINAL]

  It reads `GW_DATA_DB_URL` from `.env` (the `gw_admin` URL, as for a
  migration) and refills the window `FINAL <= hour < START` one day at a
  time, newest first, deleting each day before inserting it, so a run
  interrupted and restarted does not duplicate rows. With no arguments it
  refills from the current hour back to 2024-10-13, the first journaled
  hour. A day of six houses takes about six seconds on a laptop database,
  so the full window is on the order of two hours on production; run it
  under `nohup` with its output in a log file.

Run the backfill after any migration that changes `calc_hourly_data`,
`calc_energy_1hr`, `retrieve_readings_1s` or `unit_scale`, or that alters
the table's columns: the job only ever revisits the last two days, and the
function's return table and the cache table's columns must match for the
insert to succeed. Readings loaded into the past (an archive backfill) are
not in `readings_1hr` until the aggregate is refreshed over their window,
so that comes first:

      CALL refresh_continuous_aggregate('gridworks.readings_1hr', '<first loaded hour>', '<last loaded hour>');

## Best Practices for Databases

The following are some best practices that we should follow when at all possible:

* Primary Keys should be UUIDs, stored as the DB-native UUID type
* Dates/Times should be stored as `TIMESTAMPTZ`
* Migrations should be encouraged and done frequently to provide new functionality. Database schema is always temporary.
* Each application that uses that database should have its own dedicated user, with the minimal set of permissions. (In particular, `postgres` should never be used at all, and `gw_admin` should only be used for migrations and other tasks that require full ownership of the database.)

## TimescaleDB Performance

TimescaleDB does two main things to improve performance:
1. Separates time-series tables (which it calls "hypertables") into "chunks", each of which cover a certain timeframe.
2. Allows time-series data to be stored in column order with compression, which vastly improves performance for data that changes very little over time. This compression happens in a scheduled job, and only for data older than a configured threshold.

We have column-store compression enabled on the readings table for data older than 2 weeks, with compression segmented by the channel ID.

### Useful Queries

There are some useful queries listed in `useful-scripts.sql` in the project root.

### Following a channel across layout changes

A channel's readings are spread over several `reading_channels` rows when
the house's layout changed. A row is one (name, unit, unit type, kind) of
one house; a layout that renames a channel, or expresses it in another
unit, retires the old row (`deactivated_date` set) and makes a new one.
The key that joins the rows of one channel is `reading_channels.channel_id`,
the layout's channel Id, which a rename keeps and a change of unit does not.
`readings.channel_id` references `reading_channels.id`, the row's surrogate
key. A query that filters on `name` sees one era; a query that filters on
`reading_channels.channel_id` sees the whole channel.

```sql
-- every reading of the channel currently named buffer-top-elt-pwr at spruce,
-- under every name it has had
select r.timestamp, r.value, rc.name, rc.unit
from gridworks.readings r
join gridworks.reading_channels rc on rc.id = r.channel_id
where rc.channel_id = (
    select channel_id from gridworks.reading_channels
    where terminal_asset_alias = 'hw1.isone.me.versant.keene.spruce.ta'
      and name = 'buffer-top-elt-pwr' and deactivated_date is null)
  and r.timestamp between '2026-10-01' and '2026-11-01'
order by r.timestamp;
```

Rows of one channel can differ in `unit`, so convert each row's values
into one unit before joining them; the `unit_scale` table says what the
stored integer of each (unit_type, unit) is. A state-machine row has no
`channel_id`: its `unit_type` is the enum name and its `unit` the enum
version, the stored integer is the position in that version's value list,
and a version bump is a new row that the name joins.
