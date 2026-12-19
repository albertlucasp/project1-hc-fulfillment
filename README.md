# HR Formation Fulfillment Pipeline

[![ci](https://github.com/albertlucasp/project1-hc-fulfillment/actions/workflows/ci.yml/badge.svg)](https://github.com/albertlucasp/project1-hc-fulfillment/actions/workflows/ci.yml)

An end-to-end data pipeline that answers one question for an HR organisation:
**for every org unit and every role, how does actual headcount compare to the
target formation?**

The source problem is real; the data is not. Everything here is generated from
a seed, so the repo is confidentiality-safe while preserving the analytical
shape of the original: monthly employee snapshots arriving as messy CSV
extracts, formation targets arriving as wide spreadsheets, and a comparison
that has to reconcile the two.

```text
monthly employee snapshots + wide formation targets
        -> actual headcount vs target formation
        -> fulfillment gap and fulfillment rate
```

Built with Python 3.11 (uv), SQL Server 2022, dbt 1.12, Airflow 3.3 and
Power BI.

---

## Pipeline

```mermaid
flowchart LR
    subgraph GEN["generator/"]
        direction TB
        G1["12 monthly snapshots<br/>~32k employee rows"]
        G2["3 wide target files<br/>17 / 51 / 255 org units"]
    end

    subgraph ING["ingestion/"]
        direction TB
        I1["source contracts<br/>validate -> raise -> load"]
        I2["audit.ingestion_runs<br/>audit.source_contract_checks"]
    end

    subgraph DBT["dbt/"]
        direction TB
        D1["staging — views<br/>cast / trim / nullify"]
        D2["intermediate — tables<br/>clean + reshape"]
        D3["marts — star schema<br/>2 dims, 2 facts"]
    end

    GEN -->|"data/raw/*.csv"| ING
    ING -->|"raw.* in SQL Server"| DBT
    DBT -->|"marts.*"| BI["Power BI<br/>GAP + fulfillment rate in DAX"]

    AF["Airflow DAG (monthly)<br/>generate · ingest · dbt deps · dbt build"]
    AF -.->|orchestrates| GEN
    AF -.-> ING
    AF -.-> DBT

    CI["GitHub Actions CI (every PR)<br/>same four commands against a<br/>throwaway SQL Server container"]
    CI -.->|verifies| GEN
    CI -.-> ING
    CI -.-> DBT
```

Each stage is runnable on its own, and both the Airflow DAG and the CI job
shell out to the exact same commands rather than reimplementing any of them.

---

## Dashboard

![Workforce Monitoring Dashboard](bi/dashboard.png)

| Total formation | Latest headcount | GAP | Fulfillment rate |
|---|---|---|---|
| 2,968 | 2,785 | −183 | 93.83% |

Actual-vs-target is computed **live in DAX**, not materialised in dbt. The
warehouse publishes two conformed facts at their own natural grains and lets
the semantic layer own the comparison — see the third collapsed section below
for why.

---

## Three problems worth reading about

The pipeline working is unremarkable. These are the parts that required a
decision.

<details>
<summary><b>1. The source columns don't mean what they're named</b></summary>

`raw.master_data` has no `main_branch` / `sub_branch` / `branch` columns. It
has `area_name`, `subarea_name` and `org_unit_name` — whose **meaning depends
on the employee's own position in the hierarchy**:

| Employee's level | `area_name` | `subarea_name` | `org_unit_name` |
|---|---|---|---|
| 1 — main branch role | main branch | main branch *(repeated)* | main branch *(repeated)* |
| 2 — sub branch role | main branch | sub branch | sub branch *(repeated)* |
| 3 — branch role | main branch | sub branch | branch |

And the hierarchy level isn't a column either. It's derived from `job_title`,
which works only because job titles never overlap across levels.

That ordering is load-bearing: `job_title` has to be cleaned *before* the level
can be derived from it, or a messy `'MGR'` falls through the `CASE` and
produces a null level. The CTE chain in
[`int_master_data.sql`](dbt/models/intermediate/int_master_data.sql) is
`clean titles -> derive level -> repivot`, in that order, and a singular test
enforces the result.

</details>

<details>
<summary><b>2. Two kinds of dirt need two different cleaning strategies</b></summary>

The generator corrupts ~7.5% of exported values — abbreviations (`Mgr`,
`Sr Staff`), casing (`SUPERVISOR`), substitutions (`Branch` -> `Br`), four
different date formats, and blanks. Internal state stays clean; messiness is
applied only at export, so the generator itself remains easy to reason about.

**Org names are healed statistically.** Codes are never corrupted, only names
are — so for each code, the name observed most often *is* the canonical one:

```sql
row_number() over (partition by area_code order by count(*) desc)
```

No hard-coded list, and it survives new corruption variants. One subtlety: this
runs under an explicit `COLLATE Latin1_General_CS_AS`, because SQL Server's
default collation is case-insensitive and would merge `'SUB-BR A'` with
`'Sub-Br A'` before the vote was counted.

**Job titles can't be healed that way.** There's no stable code to anchor on —
`job_code` is random per employee, not per title — so they're cleaned with an
explicit messy-variant → canonical mapping instead.

</details>

<details>
<summary><b>3. Why there is no pre-joined fulfillment table</b></summary>

Actuals arrive long (one row per employee per month). Targets arrive wide (one
column per job title). `int_formation_unpivoted` reshapes the three wide files
into the same long shape, so both sides can key into the same dimensions.

The marts layer is then two conformed dimensions and two facts at **different
natural grains**:

| Model | Grain | Rows |
|---|---|---|
| `dim_org` | one org node | 323 |
| `dim_job_title` | one canonical title | 14 |
| `fct_headcount` | employee × snapshot_date | 31,608 |
| `fct_formation` | org node × job title, **dateless** | 1,564 |

There is deliberately no `fct_fulfillment_rate`. Materialising the join would
force a single grain on a comparison that stakeholders slice at every grain —
by region, by role, by level, by month. Two conformed facts keep the warehouse
honest and let the BI semantic layer own the comparison.

The cost is a real one and worth stating: because `fct_formation` has no date,
a month filter affects one fact and not the other. That is correct behaviour
that looks like a bug, and the dashboard has to say so.

</details>

---

## Data quality: three independent layers

| Layer | Catches | Where |
|---|---|---|
| **Source contracts** (Python, load time) | File-shape drift: missing or unexpected columns, empty files, unparseable filename dates | Written to `audit.source_contract_checks`, raises **before** any insert |
| **Generic dbt tests** | Column-level truths: keys unique, FKs resolve, values within the 14 canonical titles, targets ≥ 1 | `schema.yml` per layer |
| **Singular dbt tests** | Cross-column and cross-model invariants no generic test can express | [`dbt/tests/`](dbt/tests/) |

A `dbt build` runs **10 models and 99 data tests**. Six of those tests are
singular, and two are worth calling out:

- `assert_int_master_data_branch_fields_match_org_level` — guards the
  derivation in problem 1: level 1 means both branch fields null, level 2 means
  one, level 3 means neither.
- `assert_formation_target_plausible_vs_headcount` — a scar turned into a
  guardrail. Targets are generated independently of headcount, and an early
  version summed to ~4,460 against a ~2,700-person workforce. The test now
  fails if total target exceeds 1.5× the latest actual headcount.

Ingestion is **idempotent per source file** — it deletes and reinserts rows
matching `source_file_name`. Running it three times leaves `raw.master_data` at
32,006 rows while `audit.ingestion_runs` grows by 15 each time: data is state,
the audit trail is an event log.

---

## Repo layout

| Path | What it does |
|---|---|
| [`generator/`](generator/) | Seeded synthetic source data. One clean internal roster evolved month over month (termination 1.4%, transfer 3.0%, promotion 1.2%, status change 0.6% monthly); messiness applied only at export. |
| [`ingestion/`](ingestion/) | Contract-driven loader. One `SourceContract` per file pattern declares target table, expected columns, primary key, and whether the snapshot date comes from the filename. |
| [`dbt/`](dbt/models/) | 4 staging views, 2 intermediate tables, 4 marts tables. Schemas land as `staging` / `intermediate` / `marts` via a `generate_schema_name` override. |
| [`dags/`](dags/hc_fulfillment_pipeline.py) | Four `@task.bash` tasks chained linearly. `@monthly`, `catchup=False` (the dataset is fixed, so backfill is meaningless), one retry. |
| [`.github/workflows/`](.github/workflows/ci.yml) | CI: spins up SQL Server 2022 as a service container, then runs generate -> ingest -> `dbt deps` -> `dbt build` on every pull request and push to `main`. |
| [`Docker/Airflow/`](Docker/Airflow/Dockerfile) | Custom Airflow image: the official one has neither `uv` nor the ODBC driver `dbt-sqlserver` needs. |
| [`docs/`](docs/) | Exploratory analysis the schema tests are based on, plus a step-by-step Airflow build log. |
| [`bi/`](bi/) | Power BI report. |

---

## Running it

### Host prerequisites

Two things must exist on the host. Neither is a Python package, so `uv sync`
does not provide them.

**1. Docker Desktop, with WSL integration enabled for this distro.**

```text
Docker Desktop -> Settings -> Resources -> WSL Integration -> enable this distro
```

After enabling it the first time, run `wsl --shutdown` from PowerShell and
reopen your terminal, so the shell picks up membership of the `docker` group.
Verify with `docker ps` — an empty table means the daemon is reachable.

**2. The ODBC stack — required by dbt only.** `dbt-sqlserver` connects through
`pyodbc`; ingestion uses `pymssql` and needs none of this, which is why
ingestion can succeed on a machine where `dbt build` cannot even import.

```bash
sudo apt-get update && sudo apt-get install -y unixodbc

curl -sSL -O "https://packages.microsoft.com/config/ubuntu/$(grep VERSION_ID /etc/os-release | cut -d '"' -f 2)/packages-microsoft-prod.deb"
sudo dpkg -i packages-microsoft-prod.deb
rm packages-microsoft-prod.deb

sudo apt-get update
sudo ACCEPT_EULA=Y apt-get install -y msodbcsql18

odbcinst -q -d       # expect [ODBC Driver 18 for SQL Server]
```

Use the config package, not a hand-written `prod.list` plus keyring — that
older recipe is everywhere online and fails silently on recent Ubuntu: the file
is created, `apt-get update` never fetches the index, and the package reports
as unavailable. The Airflow containers install the same driver from Microsoft's
**Debian 12** repo, because the Airflow base image is Debian rather than Ubuntu.

### Run the pipeline by hand

```bash
cp .env.example .env               # first time only; set MSSQL_SA_PASSWORD
uv sync

docker compose up -d sqlserver     # this service only, not the Airflow stack
uv run python -m generator.main
uv run python -m ingestion.main
uv run dbt deps --project-dir dbt --profiles-dir dbt    # installs dbt_utils into dbt/dbt_packages/
uv run dbt build --project-dir dbt --profiles-dir dbt
```

`dbt_project.yml` and `profiles.yml` both live under `dbt/`, so every dbt
command needs `--project-dir dbt --profiles-dir dbt` (or `cd dbt` first).
`profiles.yml` is committed deliberately: it holds no secrets — the password
and host are `env_var()` lookups — which means the identical file works on the
host and inside a container, with no `~/.dbt/` to provision.

Note that dbt reads **real environment variables only**, unlike
`ingestion/database.py` which parses `.env` itself. If dbt reports
`Env var required but not provided`, run `set -a; source .env; set +a` first.

### Run it orchestrated

```bash
docker compose up -d               # SQL Server + Postgres + 4 Airflow services
```

Airflow UI at `http://localhost:8080` (`airflow` / `airflow` by default). Unpause
`hc_fulfillment_pipeline` and trigger it. A full run takes about two minutes;
the first one is slower because `uv` populates the container's venv volume.

```bash
docker compose down       # stop, keep all data
docker compose down -v    # also deletes SQL Server data AND Airflow metadata
```

### Verify it worked

Every figure below is derivable from `generator/config.py`, so a mismatch means
something is genuinely wrong:

| Object | Expected rows | Why |
|---|---|---|
| `raw.master_data` | 32,006 | sum of the 12 monthly snapshot sizes |
| `marts.dim_org` | 323 | 17 main × 3 sub × 5 branch, plus parents |
| `marts.dim_job_title` | 14 | 5 + 4 + 5 titles per level |
| `marts.fct_formation` | 1,564 | (17×5) + (51×4) + (255×5) |
| `marts.fct_headcount` | 31,608 | 32,006 minus 398 terminated rows |

Load and contract history is queryable directly:

<details>
<summary>Validation queries (DBeaver CE, <code>localhost:1433</code>)</summary>

```sql
select source_name, target_table, source_file_name, row_count, status, finished_at
from audit.ingestion_runs
order by finished_at desc;

select source_name, source_file_name, check_name, status, expected_value, actual_value
from audit.source_contract_checks
order by checked_at desc;

select snapshot_date, count(*) as rows
from raw.master_data
group by snapshot_date
order by snapshot_date;
```

</details>

---

## Limitations

Known and deliberate, rather than discovered later by a reviewer:

- **Everything is full-refresh.** No incremental models and no SCD history —
  each run rebuilds every table. This is the most significant gap between this
  and a production warehouse.
- **One environment.** The `prod` and `dev` targets in `profiles.yml` are
  identical, and the `sa` account with `trust_cert: true` is fine locally and
  nowhere else.
- **CI checks correctness, not data volume.** The
  [GitHub Actions job](.github/workflows/ci.yml) runs the full pipeline and all
  99 tests against a fresh SQL Server container on every pull request, but it
  only ever sees the fixed synthetic dataset.
- **No alerting.** The DAG retries once; nothing notifies anyone when it stops
  failing quietly.
- **Row-by-row inserts** rather than bulk copy. Fine at 32k rows; would not
  scale.
- **Per-title targets are not realistic.** Formation targets are generated
  independently of the roster, so individual roles show fulfillment rates from
  37% to 177% even though the totals reconcile. The aggregate is sound; the
  role-level story is a generator artifact, not an insight.

---

## Further reading

- [`docs/airflow_setup.md`](docs/airflow_setup.md) — step-by-step build log for
  the orchestration layer, including the decisions (LocalExecutor over Celery,
  FabAuthManager, bind mount over `COPY`) and the bugs hit along the way.
- [`docs/data_exploratory_2/advance_expore.md`](docs/data_exploratory_2/advance_expore.md)
  — the raw-data profiling that every staging test is based on: grain, candidate
  keys, parent/child cardinality.
