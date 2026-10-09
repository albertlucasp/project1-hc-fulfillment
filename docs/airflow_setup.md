# Airflow orchestration - build log

This documents how the Airflow orchestration layer for this project was
built, step by step, including the reasoning behind each decision - not
just the final config. Written hand-in-hand with the build itself (not
generated after the fact), so it reflects the actual order things were
figured out, including a few real mistakes and how they were diagnosed.

**Status**: complete. The compose merge, the bind mount + `uv` venv
redirect, and the DAG all landed after Steps 1-8 below were written, and the
full pipeline (`generate -> ingest -> dbt deps -> dbt build`) ran green end to
end on 2026-10-09. Steps 1-8 are the original build log, written as each
decision was made; the "After Step 8" section at the bottom records what
followed.

## Why Airflow, and why hand-built

The manual pipeline (`generate -> ingest -> dbt build`, see main
[README.md](../README.md)) works, but running it by hand isn't how a real
production data pipeline operates. Airflow orchestrates that same
sequence on a schedule, with retry semantics and a UI to observe run
history - the standard tool for this in the data engineering field.

This was deliberately built by hand rather than generated, specifically to
build genuine Airflow fluency rather than inherit a working black box -
see the git history/commit messages on this project for that framing.

## Step 1: start from Airflow's own official reference, not a from-scratch file

```bash
curl -LfO 'https://airflow.apache.org/docs/apache-airflow/stable/docker-compose.yaml'
```

Reasoning: nobody hand-invents an Airflow + Postgres + Docker wiring from
a blank file in practice - starting from the maintained official reference
and customizing it is the standard approach, and a very different thing
from copying a bespoke solution wholesale. The official file also comes
with genuinely non-obvious details already handled correctly (health
checks, `AIRFLOW_UID` permission handling, `depends_on` ordering) that
would be easy to get wrong writing from zero.

Reference: <https://airflow.apache.org/docs/apache-airflow/stable/howto/docker-compose/index.html>

## Step 2: understand what's actually in the reference file before changing it

The official file defaults to `CeleryExecutor` - a fundamentally different
shape than what this project needs. Key concepts, plainly:

- **Executor** = decides *how/where* a task actually runs (separate from
  the *scheduler*, which decides *when* a task is ready to run).
  - `LocalExecutor` - runs tasks as subprocesses on the same machine as
    the scheduler. Standard choice for a single-node deployment.
  - `CeleryExecutor` - distributes tasks across a pool of separate worker
    processes/machines via a message queue. Built for horizontal scaling.
  - `SequentialExecutor` (older Airflow versions) - one task at a time,
    SQLite-backed. Airflow's own docs described it as test-only, and it
    was removed outright in Airflow 3.
- **Redis / RabbitMQ** - message brokers; the queue between the scheduler
  and Celery workers. Only exist to support `CeleryExecutor`.
- **`airflow-worker`** - the Celery worker process(es) pulling jobs off
  that queue. Only exists under `CeleryExecutor`.
- **Flower** - a web dashboard for monitoring Celery workers/queues
  specifically. Nothing to monitor without Celery running.

**Decision: `LocalExecutor` + Postgres**, not `CeleryExecutor`. This DAG
is 4 tasks, strictly linear, on one host - no parallel-worker requirement
that would justify Celery's added infrastructure (broker, worker pool,
Flower). `LocalExecutor` is not a "lesser" fallback; it's the standard
right-sized choice for a single-node deployment, especially now that
`SequentialExecutor` no longer exists as an even-simpler alternative.

**Change made**: removed `redis`, `airflow-worker`, and `flower` from
`services:`, set `AIRFLOW__CORE__EXECUTOR: LocalExecutor`, and removed the
now-dead `AIRFLOW__CELERY__*` env vars (their broker URL pointed at the
just-deleted `redis` service).

**Airflow 3's service topology** (different from the older 2.x
"webserver + scheduler" shape):
- `airflow-apiserver` (renamed from `webserver`) - UI + REST API.
- `airflow-scheduler` - watches DAGs/tasks, triggers ready task instances.
- `airflow-dag-processor` - parses DAG Python files into task graphs;
  split out from the scheduler as its own process in Airflow 3.
- `airflow-triggerer` - async event loop for deferrable tasks. Standard
  part of the service set even though this project's tasks don't use any.
- `airflow-init` - one-shot: DB migration + first-user creation, then
  exits (other services wait on it via `condition:
  service_completed_successfully`, not `service_healthy`).

## Step 3: auth manager - a deliberate, explicit choice

Airflow 3 changed its *default* login system to `SimpleAuthManager` - no
real user database; it auto-generates a random password per declared user
and prints it to the `airflow-apiserver` logs. Airflow's own docs describe
this as intended for development/testing, not production.

The official reference file explicitly opts back into the older
`FabAuthManager` (`AIRFLOW__CORE__AUTH_MANAGER: ...FabAuthManager`) - a
real, DB-backed user with a fixed username/password set via
`_AIRFLOW_WWW_USER_USERNAME` / `_AIRFLOW_WWW_USER_PASSWORD` in
`airflow-init`.

**Decision: kept `FabAuthManager`** rather than switching to the new
default - same reasoning as the executor choice: when one option is
explicitly documented as dev/test-only and a mature, production-grade
alternative already exists in the same file, that's a real signal worth
following, not a coin flip.

## Step 4: confirm the baseline runs, standalone, before customizing further

```bash
docker compose -f docker-compose.yaml up -d
```

Then logged into `http://localhost:8080` with the `FabAuthManager`
credentials set above. Confirmed via the UI's Health panel: MetaDatabase,
Scheduler, Triggerer, and Dag Processor all green.

Reasoning: isolating variables. Proving the trimmed reference file works
*on its own*, with no project-specific customization yet, means any issue
that shows up later during integration can be attributed to the
integration itself - not to a fundamentally broken base config.

**Real gotcha hit at this step**: this project also has a separate
`docker-compose.yml` (lowercase, from the SQL Server setup in
[README.md](../README.md)). Docker Compose auto-discovers a config file
by name when no `-f` flag is given, and the commonly-documented precedence
is `compose.yaml > compose.yml > docker-compose.yaml > docker-compose.yml`.
**On the Compose version actually installed here (v5.1.3), the observed
behavior was the opposite for this pair** - a plain `docker compose up`
picked `docker-compose.yml` (the SQL-Server-only file), silently ignoring
the new Airflow file. Confirmed via Compose's own printed warning ("Found
multiple config files with supported names... Using docker-compose.yml"),
not by re-trusting the documented precedence order. This is exactly why
the two files need to be merged into one (planned next step, not done
yet) - it removes the ambiguity entirely, and is required anyway so
Airflow's containers can reach `sqlserver` by service name on a shared
default network.

## Step 5: a custom Docker image for project-specific tooling

The official Airflow image has neither `uv` nor `ODBC Driver 18 for SQL
Server` (required by `dbt-sqlserver`, since `dbt build` runs via ODBC).
File: [`Docker/Airflow/Dockerfile`](../Docker/Airflow/Dockerfile).

**What's deliberately *not* baked into the image**: this project's own
Python dependencies (`dbt-core`, `pandas`, `pymssql`, ...). Only `uv`
itself is installed - the project's dependencies resolve at task runtime
via `uv run` against the project's `pyproject.toml`/`uv.lock`, which will
be bind-mounted into the container (not `COPY`'d at build time) once the
compose file is wired up to run actual pipeline tasks. Reasoning:
- **Bind-mount over `COPY`**: code changes are visible immediately,
  without rebuilding the image - important for a project still being
  actively iterated on.
- **`uv run` at task runtime over baking dependencies into the image**:
  Airflow itself already has a large, version-pinned Python dependency set
  in its own image. Installing this project's dependencies into that same
  environment risks a real version conflict on some shared library -
  keeping them separate (resolved on-demand by `uv`, into their own venv)
  avoids that entirely.

**Base OS verification, empirically, not assumed**: rather than trust
generic docs (which often default to showing Ubuntu instructions),
confirmed the actual base OS directly:
```bash
docker run --rm --entrypoint cat apache/airflow:3.3.1-python3.11 /etc/os-release
```
Output confirmed **Debian 12 (bookworm)** - so the ODBC driver install
below follows Microsoft's Debian-specific instructions, not Ubuntu's
(they document genuinely different install mechanisms per distro for the
same end result).

Also worth noting for anyone poking around inside this image manually:
its `ENTRYPOINT` is the `airflow` CLI itself (inherited from the base
image) - a bare `docker run <image> cat ...` gets treated as an invalid
argument *to* `airflow`, not run as a shell command. Use `--entrypoint` to
override it, as in the command above.

**Dockerfile structure** (see the file itself for the full commented
version):
1. `FROM apache/airflow:3.3.1-python3.11` - pinned to the exact
   image/tag/Python-version already proven working in the baseline, to
   avoid silently running two different Airflow versions.
2. `USER root` - installing system (apt-level) packages requires it.
3. Install ODBC Driver 18 for SQL Server + `mssql-tools18` (`sqlcmd`/`bcp`,
   kept for manual debugging convenience even though the automated
   pipeline doesn't call them directly) + `unixodbc-dev`, per Microsoft's
   documented Debian 12 steps:
   <https://learn.microsoft.com/en-us/sql/connect/odbc/linux-mac/installing-the-microsoft-odbc-driver-for-sql-server>
4. `ENV PATH="${PATH}:/opt/mssql-tools18/bin"` - so `sqlcmd`/`bcp` are
   reachable by name. (`ENV` persists into the running container and
   later build steps; editing `~/.bashrc` inside a `RUN` does not - each
   `RUN` is its own separate shell process, and `.bashrc` is only read by
   interactive shells anyway.)
5. Install `uv` via Astral's own recommended Docker pattern - copying the
   static binary from their published image, no build step needed:
   <https://docs.astral.sh/uv/guides/integration/docker/>
   ```dockerfile
   COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /usr/local/bin/
   ```
6. `USER airflow` - switch back off root before the image is done. Real
   security practice (smaller blast radius if anything running in the
   container is ever exploited), not just style - even though the compose
   file's `user:` override also forces this at runtime regardless.

### Real bugs hit and fixed while writing this file (kept here as a record)

A first draft had several genuine errors, each worth remembering the
*shape* of, not just the fix:

- **`sudo` used while already `USER root`** - redundant; if you're already
  root there's nothing to elevate to, and `sudo` may not even be
  installed in a minimal image.
- **A `#` comment placed inside a `\`-continued multi-line `RUN` command
  silently swallows every subsequent chained command.** Docker flattens
  `\`-continued lines into one single line before the shell ever sees it -
  a `#` then comments out everything after it on that now-single line,
  not just "the rest of the visible line." Comments belong on their own
  line, above the instruction, never inside a continued command.
- **Assumed Ubuntu's `VERSION_ID` format and repo path against a
  confirmed-Debian base** - `packages.microsoft.com/config/ubuntu/...`
  was simply the wrong repo path for this image.
- **A bare bash `exit` (no argument) returns the *previous* command's
  exit code**, not a fixed failure - an `echo "unsupported"; exit`
  sequence where `echo` succeeds actually exits 0, silently *not* failing
  the build despite the apparent intent.
- **A runtime OS-detection check was unnecessary complexity** once the
  base image is already pinned to one exact tag - the OS is already known
  at build time, so there's nothing to detect dynamically.

## Step 6: build and verify the image

```bash
docker build -t hc-fulfillment-airflow -f Docker/Airflow/Dockerfile .
```

`docker build` reads the given `-f` Dockerfile and produces an image
tagged (`-t`) `hc-fulfillment-airflow`. The trailing `.` is the *build
context* - the set of local files the build is allowed to `COPY` from.
This Dockerfile's only `COPY` pulls from a different, already-published
image (`--from=ghcr.io/...`), not from local project files, so the build
context isn't actually exercised by this particular build - it's a
required argument to the command regardless.

Verified the result actually works, not just that the build exited
cleanly:
```bash
docker images hc-fulfillment-airflow
docker run --rm --entrypoint bash hc-fulfillment-airflow -c "uv --version && odbcinst -j"
```
Confirmed: `uv` on `PATH` (`uv 0.11.21`), and `odbcinst -j` printing real
driver-manager config paths (`/etc/odbcinst.ini`, etc.) rather than an
empty/broken install.

## Step 7: merge into one compose file

Deleted `docker-compose.yml` (the SQL-Server-only file) entirely rather
than keeping both and relying on Compose's file-precedence order - after
Step 4's surprise, removing the ambiguity outright was preferable to
trusting a precedence rule that already turned out to be version-dependent.
The `sqlserver` service and its `hc_fulfillment_mssql_data` volume were
moved into `docker-compose.yaml`'s `services:`/`volumes:` blocks, alongside
`postgres` and the Airflow services.

Two changes made in the same pass, both already covered above but now
actually wired in:
- `x-airflow-common`'s `build:` now points at the custom image
  (`./Docker/Airflow` - a directory, not the Dockerfile path itself;
  Compose builds it automatically on `docker compose up` from here on,
  rather than needing a separate manual `docker build`).
- `HC_SQLSERVER_HOST: sqlserver` added to `x-airflow-common`'s
  `environment:` block, as a literal value - **not**
  `${HC_SQLSERVER_HOST:-localhost}`. Since this project's `.env` already
  sets `HC_SQLSERVER_HOST=localhost` (correct for the *manual*, on-host
  pipeline), a `${...}` substitution here would have resolved back to
  `localhost` before the container even started, undoing the whole point.
  `environment:` values take precedence over `env_file:` for the same key
  inside a container, which is what makes the literal override actually
  stick despite `.env` also being loaded via `env_file:`.

**`depends_on` decision**: added `sqlserver: condition: service_healthy`
to the shared `&airflow-common-depends-on` anchor, alongside `postgres` -
on top of, not instead of, the DAG-level retry semantics already planned.
Reasoning: container-level `depends_on`+healthcheck only ever protects
*cold start* (don't let Airflow boot before SQL Server reports healthy) -
it's never re-checked once everything's running. DAG-level retries protect
the *ongoing* case (a transient failure at any point during actual
operation, e.g. `sqlserver` restarting mid-deployment). Different failure
windows, not competing solutions - a solid setup uses both, and since
`sqlserver` already had a working `healthcheck:` sitting right there,
adding it to `depends_on` cost nothing.

## Step 8: fix two silently-defaulting env vars, then verify real connectivity

Bringing the merged stack up first surfaced two warnings:
```
WARN[0000] The "FERNET_KEY" variable is not set. Defaulting to a blank string.
WARN[0000] The "AIRFLOW_UID" variable is not set. Defaulting to a blank string.
```
Neither is a hard failure - Airflow tolerates a blank `FERNET_KEY` by
treating it as "don't encrypt" rather than erroring, and `AIRFLOW_UID`
falls back to `50000` via `${AIRFLOW_UID:-50000}` everywhere it's actually
used for the `user:` directive. But both are real gaps, not cosmetic:

- **`FERNET_KEY`** - the key Airflow uses to encrypt sensitive data at
  rest in its metadata DB (connection passwords, secret Variables). A
  blank key means that encryption is silently a no-op. Generated a real
  one and added it to `.env`:
  ```bash
  python3 -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
  ```
- **`AIRFLOW_UID`** - without it, files these containers write into the
  bind-mounted `dags/`, `logs/`, `config/`, `plugins/` folders get owned
  by UID `50000` instead of the host user - fine while everything's
  container-only, but a real permissions wall the moment you try to edit
  or delete one of those files from your own terminal. Set to the actual
  host UID:
  ```bash
  id -u
  ```

Both added to `.env` (gitignored, not committed - see `.env.example` for
the documented full list of vars). Re-ran `docker compose down && docker
compose up -d`; both warnings gone on the next boot.

**Verified real connectivity, not just "no errors on boot"** - proved a
running Airflow container can actually reach `sqlserver` by service name,
the mechanism the whole `HC_SQLSERVER_HOST` decision depends on:
```bash
docker compose exec airflow-scheduler bash -c "echo > /dev/tcp/sqlserver/1433 && echo 'reached sqlserver'"
```
This is a raw TCP connection attempt using bash's own `/dev/tcp` pseudo-
device - no extra tools needed, works in any bash shell. Printed "reached
sqlserver" - confirming Docker's service-name DNS resolution and the
shared network both work exactly as intended, from inside a real
container, not just in theory.

## After Step 8

Both items that were open at the end of Step 8 are done. Recorded here as
facts; the reasoning behind each is worth writing up properly in the same
style as the steps above.

- **Bind mount + `uv` venv redirect** (in `docker-compose.yaml`). The whole
  project is mounted at `/opt/hc_fulfillment`, and `UV_PROJECT_ENVIRONMENT:
  /opt/uv-venv` sends uv's venv to a container-only path backed by the
  `hc_fulfillment_uv_venv` named volume. Two separate decisions bundled into
  one place: the env var is the *correctness* fix (without it, `uv run` inside
  the container writes into the bind-mounted host `.venv` and overwrites it),
  the named volume is the *performance* fix (the dependency set persists
  across restarts instead of being re-downloaded).
- **The DAG** (`dags/hc_fulfillment_pipeline.py`, 2026-09-14). Four
  `@task.bash` tasks chained linearly, `@monthly`, `catchup=False`, one retry.
  Each task shells out via `uv run` with `cwd=/opt/hc_fulfillment`, so the
  orchestrated commands are byte-identical to the ones run by hand.

### Real bug hit on the first end-to-end run (2026-10-09)

The `generate` task failed immediately:

```
Creating virtual environment at: /opt/uv-venv
error: failed to open file `/opt/uv-venv/CACHEDIR.TAG`: Permission denied (os error 13)
```

`/opt/uv-venv` did not exist in the image, so when Docker initialised the
brand-new empty named volume it created the directory itself - as `root:root
0755`. Containers run as `${AIRFLOW_UID}:0`, which has no write bit there.

Fix: create the directory *in the Dockerfile*, owned by group `0` and
group-writable, while still `USER root`. Docker copies ownership and
permissions into a named volume only when that volume is brand new and empty,
so the existing volume had to be removed first - by name
(`docker volume rm project1-hc-fulfillment_hc_fulfillment_uv_venv`), never
with `docker compose down -v`, which would also have destroyed the SQL Server
data and the Airflow metadata DB.

Group `0` rather than a fixed UID because `AIRFLOW_UID` differs per machine
while the group does not - the same pattern the official Airflow image uses
for its own writable paths.

### Still open

- `sqlserver` has no `restart:` policy while every other service has
  `restart: always`. After a reboot Airflow comes back and SQL Server does
  not, so the scheduler fires the DAG into a database that is not running.
