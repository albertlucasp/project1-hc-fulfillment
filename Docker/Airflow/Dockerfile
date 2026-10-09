# See official docs : https://hub.docker.com/r/apache/airflow/tags/
FROM apache/airflow:3.3.1-python3.11

USER root

# See official docs : https://learn.microsoft.com/en-us/sql/connect/odbc/linux-mac/installing-the-microsoft-odbc-driver-for-sql-server
RUN curl -fsSL https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor -o /usr/share/keyrings/microsoft-prod.gpg && \
    curl -fsSL https://packages.microsoft.com/config/debian/12/prod.list | tee /etc/apt/sources.list.d/mssql-release.list

RUN apt-get update && \
    ACCEPT_EULA=Y apt-get install -y --no-install-recommends \
        msodbcsql18 \
        mssql-tools18 \
        unixodbc-dev && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

ENV PATH="${PATH}:/opt/mssql-tools18/bin"

# See the official docs : https://docs.astral.sh/uv/guides/integration/docker/
COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /usr/local/bin/

# Where uv builds this project's venv (UV_PROJECT_ENVIRONMENT in
# docker-compose.yaml), backed by a named volume. The directory has to exist in
# the image: Docker only copies ownership/permissions into a named volume that
# is brand new and empty, and if the path is missing from the image it invents
# the directory as root:root 0755 instead - which the container, running as
# ${AIRFLOW_UID}:0, cannot write into ("Permission denied" when uv tries to
# create /opt/uv-venv/CACHEDIR.TAG). Group 0 + group-write rather than a fixed
# UID, because AIRFLOW_UID differs per machine while the group does not.
RUN mkdir -p /opt/uv-venv && \
    chown airflow:0 /opt/uv-venv && \
    chmod 775 /opt/uv-venv

USER airflow
