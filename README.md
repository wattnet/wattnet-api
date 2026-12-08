<div align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)"
            srcset="https://github.com/wattnet/.github/raw/main/images/wattnet-logo-full-dark-transparent-cropped.png" />
    <source media="(prefers-color-scheme: light)"
            srcset="https://github.com/wattnet/.github/raw/main/images/wattnet-logo-full-light-transparent-cropped.png" />
    <img src="https://github.com/wattnet/.github/raw/main/images/wattnet-logo-full-light-transparent-cropped.png"
         alt="Wattnet Logo"
         width="300" />
  </picture>
</div>

# RESTful API

| Category      | Links                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Documentation | [![API docs](https://img.shields.io/badge/API%20docs-api.wattnet.eu-2E63C2?logo=swagger&logoColor=white&labelColor=1E293B)](https://api.wattnet.eu/v1/docs) [![OpenAPI 3.1](https://img.shields.io/badge/OpenAPI-3.1-2E63C2?logo=openapiinitiative&logoColor=white&labelColor=1E293B)](https://api.wattnet.eu/v1/openapi.json) [![MCP docs](https://img.shields.io/badge/MCP%20docs-mcp.wattnet.eu-2E63C2?logo=modelcontextprotocol&logoColor=white&labelColor=1E293B)](https://github.com/wattnet/wattnet-api#mcp-model-context-protocol)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| Stack         | [![FastAPI](https://img.shields.io/badge/FastAPI-475569?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/) [![Pydantic](https://img.shields.io/badge/Pydantic-475569?logo=pydantic&logoColor=white)](https://docs.pydantic.dev/) [![MCP](https://img.shields.io/badge/MCP-475569?logo=modelcontextprotocol&logoColor=white)](https://modelcontextprotocol.io/)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Repository    | [![Contributors](https://img.shields.io/github/contributors/wattnet/wattnet-api?label=Contributors&color=1E293B&logo=github&logoColor=white&labelColor=1E293B)](https://github.com/wattnet/wattnet-api/graphs/contributors) [![Stars](https://img.shields.io/github/stars/wattnet/wattnet-api?style=flat&label=Stars&color=1E293B&logo=github&logoColor=white&labelColor=1E293B)](https://github.com/wattnet/wattnet-api/stargazers)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Testing & CI  | [![CI](https://img.shields.io/github/actions/workflow/status/wattnet/wattnet-api/ci.yml?branch=main&label=CI&logo=githubactions&logoColor=white&labelColor=1E293B)](https://github.com/wattnet/wattnet-api/actions/workflows/ci.yml) [![pre-commit](https://img.shields.io/badge/pre--commit-enabled-0F766E?logo=pre-commit&logoColor=white&labelColor=1E293B)](https://github.com/pre-commit/pre-commit)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   [![Ruff lint](https://img.shields.io/badge/Lint-Ruff-0F766E?logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA1MTAgNjIyIj48cGF0aCBmaWxsPSIjZmZmIiBmaWxsLXJ1bGU9ImV2ZW5vZGQiIGQ9Ik0yMDcgMEwxOTYgMTBWNDFMMTg2IDUySDE1N0wxNDYgNjJWMTQ1TDEzNiAxNTZIMTA3TDk3IDE2NlYyMjNMODYgMjMzSDU3TDQ3IDI0NFYzMDFMMzYgMzExSDEwTDAgMzIxVjM1MkwxMCAzNjNIMTQ1TDE1NiAzNzNWNDMwTDE0NSA0NDFIMTE2TDEwNiA0NTFWNTA4TDk2IDUxOEg2Nkw1NiA1MjlWNjEyTDY2IDYyMkgxNTBMMTYwIDYxMlY1NzBIMjAyTDIxMiA1NjBWNTI5TDIyMiA1MThIMjUxTDI2MiA1MDhWNDc3TDI3MiA0NjZIMzAxTDMxMiA0NTZWNDI1TDMyMiA0MTVIMzUxTDM2MSA0MDRWMzczTDM3MiAzNjNINDAxTDQxMSAzNTJWMzIxTDQyMiAzMTFINDUxTDQ2MSAzMDFWMjE4TDQ1MSAyMDdINDIxTDQxMCAxOTdWMTY2TDQyMSAxNTZINDUwTDQ2MCAxNDVWMTE0TDQ3MSAxMDRINTAwTDUxMCA5M1YxMEw1MDAgMEgyMDdaTTE2OCA0NDFMMTU4IDQ1MVY1MDhMMTQ3IDUxOEgxMThMMTA4IDUyOVY1NjBMMTE4IDU3MEgxNjBWNTI5TDE3MCA1MThIMTk5TDIxMCA1MDhWNDc3TDIyMCA0NjZIMjQ5TDI2MCA0NTZWNDI1TDI3MCA0MTVIMjk5TDMxMCA0MDRWMzczTDMyMCAzNjNIMzQ5TDM1OSAzNTJWMzIxTDM3MCAzMTFIMzk5TDQwOSAzMDFWMjcwTDM5OSAyNTlIMzE5TDMwOCAyNDlWMjE4TDMxOSAyMDdIMzQ4TDM1OCAxOTdWMTY2TDM2OSAxNTZIMzk4TDQwOCAxNDVWMTE0TDQxOSAxMDRINDQ4TDQ1OCA5M1Y2Mkw0NDggNTJIMjA5TDE5OCA2MlYxNDVMMTg4IDE1NkgxNTlMMTQ5IDE2NlYyMjNMMTM4IDIzM0gxMDlMOTkgMjQ0VjMwMUwxMDkgMzExSDE5N0wyMDggMzIxVjQzMEwxOTcgNDQxSDE2OFoiLz48L3N2Zz4%3D&logoColor=white&labelColor=1E293B)](https://docs.astral.sh/ruff/linter/) |
| Release       | [![Release](https://img.shields.io/github/v/release/wattnet/wattnet-api?label=Release&color=3B5B8A&logo=github&logoColor=white&labelColor=1E293B)](https://github.com/wattnet/wattnet-api/releases) [![Publish](https://img.shields.io/github/actions/workflow/status/wattnet/wattnet-api/publish.yml?label=Publish&logo=githubactions&logoColor=white&labelColor=1E293B)](https://github.com/wattnet/wattnet-api/actions/workflows/publish.yml) [![Release Please](https://img.shields.io/github/actions/workflow/status/wattnet/wattnet-api/release-please.yml?branch=main&label=Release%20Please&logo=githubactions&logoColor=white&labelColor=1E293B)](https://github.com/wattnet/wattnet-api/actions/workflows/release-please.yml)                                                                                                                                                                                                                                                                     |
| Package       | [![PyPI](https://img.shields.io/pypi/v/wattnet-api?label=PyPI&color=9C5A32&logo=pypi&logoColor=white&labelColor=1E293B)](https://pypi.org/project/wattnet-api/) [![Python](https://img.shields.io/pypi/pyversions/wattnet-api?label=Python&color=9C5A32&logo=python&logoColor=white&labelColor=1E293B)](https://pypi.org/project/wattnet-api/) [![Downloads](https://img.shields.io/pepy/dt/wattnet-api?label=Downloads&color=9C5A32&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTExIDNoMnY5LjE3bDMuNTktMy41OEwxOCAxMGwtNiA2LTYtNiAxLjQxLTEuNDFMMTEgMTIuMTdWM3oiLz48cGF0aCBkPSJNNCAxOWgxNnYySDR6Ii8%2BPC9zdmc%2B&logoColor=white&labelColor=1E293B)](https://pepy.tech/projects/wattnet-api) [![Docker Hub](https://img.shields.io/docker/v/wattnet/wattnet-api?label=Docker%20Hub&sort=semver&color=9C5A32&logo=docker&logoColor=white&labelColor=1E293B)](https://hub.docker.com/r/wattnet/wattnet-api) |
| Quality       | [![Status](https://img.shields.io/badge/Status-Production%2FStable-4A8118?labelColor=1E293B)](https://pypi.org/project/wattnet-api/) [![Coverage](https://img.shields.io/codecov/c/github/wattnet/wattnet-api?label=Coverage&logo=codecov&logoColor=white&labelColor=1E293B)](https://codecov.io/gh/wattnet/wattnet-api)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    [![Ruff format](https://img.shields.io/badge/Format-Ruff-4A8118?logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA1MTAgNjIyIj48cGF0aCBmaWxsPSIjZmZmIiBmaWxsLXJ1bGU9ImV2ZW5vZGQiIGQ9Ik0yMDcgMEwxOTYgMTBWNDFMMTg2IDUySDE1N0wxNDYgNjJWMTQ1TDEzNiAxNTZIMTA3TDk3IDE2NlYyMjNMODYgMjMzSDU3TDQ3IDI0NFYzMDFMMzYgMzExSDEwTDAgMzIxVjM1MkwxMCAzNjNIMTQ1TDE1NiAzNzNWNDMwTDE0NSA0NDFIMTE2TDEwNiA0NTFWNTA4TDk2IDUxOEg2Nkw1NiA1MjlWNjEyTDY2IDYyMkgxNTBMMTYwIDYxMlY1NzBIMjAyTDIxMiA1NjBWNTI5TDIyMiA1MThIMjUxTDI2MiA1MDhWNDc3TDI3MiA0NjZIMzAxTDMxMiA0NTZWNDI1TDMyMiA0MTVIMzUxTDM2MSA0MDRWMzczTDM3MiAzNjNINDAxTDQxMSAzNTJWMzIxTDQyMiAzMTFINDUxTDQ2MSAzMDFWMjE4TDQ1MSAyMDdINDIxTDQxMCAxOTdWMTY2TDQyMSAxNTZINDUwTDQ2MCAxNDVWMTE0TDQ3MSAxMDRINTAwTDUxMCA5M1YxMEw1MDAgMEgyMDdaTTE2OCA0NDFMMTU4IDQ1MVY1MDhMMTQ3IDUxOEgxMThMMTA4IDUyOVY1NjBMMTE4IDU3MEgxNjBWNTI5TDE3MCA1MThIMTk5TDIxMCA1MDhWNDc3TDIyMCA0NjZIMjQ5TDI2MCA0NTZWNDI1TDI3MCA0MTVIMjk5TDMxMCA0MDRWMzczTDMyMCAzNjNIMzQ5TDM1OSAzNTJWMzIxTDM3MCAzMTFIMzk5TDQwOSAzMDFWMjcwTDM5OSAyNTlIMzE5TDMwOCAyNDlWMjE4TDMxOSAyMDdIMzQ4TDM1OCAxOTdWMTY2TDM2OSAxNTZIMzk4TDQwOCAxNDVWMTE0TDQxOSAxMDRINDQ4TDQ1OCA5M1Y2Mkw0NDggNTJIMjA5TDE5OCA2MlYxNDVMMTg4IDE1NkgxNTlMMTQ5IDE2NlYyMjNMMTM4IDIzM0gxMDlMOTkgMjQ0VjMwMUwxMDkgMzExSDE5N0wyMDggMzIxVjQzMEwxOTcgNDQxSDE2OFoiLz48L3N2Zz4%3D&logoColor=white&labelColor=1E293B)](https://docs.astral.sh/ruff/formatter/) |
| Community     | [![Contributing](https://img.shields.io/badge/Contributing-guidelines-5374A7?logo=github&logoColor=white&labelColor=1E293B)](https://github.com/wattnet/wattnet-api/blob/main/CONTRIBUTING.md) [![Code of Conduct](https://img.shields.io/badge/Code%20of%20Conduct-3.0-5374A7?logo=contributorcovenant&logoColor=white&labelColor=1E293B)](https://github.com/wattnet/wattnet-api/blob/main/CODE_OF_CONDUCT.md) [![Security](https://img.shields.io/badge/Security-policy-5374A7?logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTcgMTBWN2E1IDUgMCAwIDEgMTAgMHYzaDFhMiAyIDAgMCAxIDIgMnY4YTIgMiAwIDAgMS0yIDJINmEyIDIgMCAwIDEtMi0ydi04YTIgMiAwIDAgMSAyLTJoMXptMiAwaDZWN2EzIDMgMCAxIDAtNiAwdjN6Ii8%2BPC9zdmc%2B&logoColor=white&labelColor=1E293B)](https://github.com/wattnet/wattnet-api/blob/main/SECURITY.md) [![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-1.0.0-5374A7?logo=conventionalcommits&logoColor=white&labelColor=1E293B)](https://www.conventionalcommits.org/) |
| License       | [![License](https://img.shields.io/github/license/wattnet/wattnet-api?label=License&color=64748B&logo=opensourceinitiative&logoColor=white&labelColor=1E293B)](https://github.com/wattnet/wattnet-api/blob/main/LICENSE)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |

`wattnet-api` is the public-facing HTTP interface for the Wattnet platform. It exposes real-time, historical, and forecasted data on the carbon and water footprint of electricity consumption across Europe, fully documented with OpenAPI 3.1 and deployable as a Docker container.

## Purpose

Wattnet computes environmental metrics, carbon footprint, water impact, environmental scores, generation mix, from open electricity market data. `wattnet-api` makes all of these metrics available over HTTP so that dashboards, research tools, and third-party applications can query them without coupling to Wattnet's internal data pipeline.

The API is organized into five groups of endpoints:

| Group                     | Prefix                                                                       | Description                                                 |
| ------------------------- | ---------------------------------------------------------------------------- | ----------------------------------------------------------- |
| **Zones**                 | `/v1/zones`                                                                  | Metadata and boundaries for supported electricity zones     |
| **Energy Metrics**        | `/v1/generation`, `/v1/load`, `/v1/imports`, `/v1/exports`, `/v1/mix`        | Electricity generation, consumption, and cross-border flows |
| **Environmental Metrics** | `/v1/footprints`, `/v1/impacts`, `/v1/environmental-score`                           | Carbon and water footprint, carbon impact, and environmental score  |
| **Shares Metrics**        | `/v1/flow-share`, `/v1/mix-share`, `/v1/footprint-share`, `/v1/impact-share` | Fractional attribution of flows, mix, footprint, and impact |
| **Factors**               | `/v1/factors`                                                                | Emission and consumption factors used in calculations       |

## Architecture

![API component diagram](https://github.com/wattnet/wattnet-software-architecture/blob/main/diagrams/png/structurizr-1-wattnet_api.png?raw=true)

For the full software architecture see the [wattnet-software-architecture](https://github.com/wattnet/wattnet-software-architecture) repository.

`wattnet-api` is a [FastAPI](https://fastapi.tiangolo.com/) application served by [Uvicorn](https://www.uvicorn.org/). It reads energy metrics from `wattnet-storage` and zone/GeoJSON data from `wattnet-data`. The API is versioned; all current endpoints live under `/v1`. The same application also serves [MCP](#mcp-model-context-protocol), a second interface to the same data, at `/mcp`.

## Requirements

- Python ≥ 3.11
- Docker (for containerised deployment)
- A running [wattnet-storage](https://github.com/wattnet/wattnet-storage) backend

## Installation

### From PyPI

Installs the `wattnet-api` server and its `wattnet-api` CLI entrypoint:

```bash
pip install wattnet-api
```

### From source

```bash
git clone --recurse-submodules https://github.com/wattnet/wattnet-api.git
cd wattnet-api
poetry install
```

### Docker

Pre-built images are published to [GHCR](https://github.com/wattnet/wattnet-api/pkgs/container/wattnet-api) and [DockerHub](https://hub.docker.com/r/wattnet/wattnet-api) for `linux/amd64` and `linux/arm64`. Images are tagged by full version, minor, major, and `latest`.

```bash
# Pull from GHCR
docker pull ghcr.io/wattnet/wattnet-api:latest

# Or from DockerHub
docker pull wattnet/wattnet-api:latest
```

Run the container:

```bash
docker run -p 8000:8000 --env-file .env ghcr.io/wattnet/wattnet-api:latest
```

## Configuration

The server reads its settings from environment variables, from `/etc/wattnet/api.env` or from a `.env` file at the root of the project (in that order of priority, the environment first). The settings of the API start with `WATTNET_API_`; copy the example and adjust as needed:

```bash
cp config/.env.example .env
```

| Variable                              | Default                                                 | Description                                             |
| ------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- |
| `WATTNET_API_HOST`                    | `0.0.0.0`                                               | Bind address for the server                             |
| `WATTNET_API_PORT`                    | `8000`                                                  | Listening port                                          |
| `WATTNET_API_WORKERS`                 | `1`                                                     | Worker processes of the container (Gunicorn)            |
| `WATTNET_API_DEBUG`                   | `False`                                                 | Enable debug mode and verbose logging                   |
| `WATTNET_API_GEOJSON_PATH`            | _(bundled wattnet-data)_                                | Directory with GeoJSON zone boundary files              |
| `WATTNET_API_ZONES_FILE_PATH`         | _(bundled wattnet-data)_                                | Path to the zones YAML file                             |
| `WATTNET_API_CROSSBORDERS_FILE_PATH`  | _(bundled wattnet-data)_                                | Path to the crossborders YAML file                      |
| `WATTNET_API_LOG_LEVEL`               | `INFO`                                                  | Logging level (`DEBUG`, `INFO`, `WARNING`, …)           |
| `WATTNET_API_LOG_HANDLERS`            | `["console"]`                                           | Log outputs: `"console"` and/or `"file"`                |
| `WATTNET_API_LOG_FILE`                | `./logs/wattnet-api.log`                                | Log file path (only used when `file` handler is active) |
| `WATTNET_API_ENTSOE_URL`              | `https://web-api.tp.entsoe.eu/api`                      | ENTSO-E Transparency Platform API endpoint              |
| `WATTNET_API_ELEXON_URL`              | `https://data.elexon.co.uk/bmrs/api/v1`                 | ELEXON Balancing Mechanism Reporting Service endpoint   |
| `WATTNET_API_EPIAS_URL`               | `https://seffaflik.epias.com.tr/electricity-service/v1` | EPIAS Electricity Market Transparency Platform endpoint |
| `WATTNET_API_EXTERNAL_TIMEOUT_SECONDS` | `30`                                                    | Seconds the status checks wait for ENTSO-E, ELEXON and EPIAS before reporting them down. The three are asked at the same time, so `/v1/status` takes at most this long |
| `WATTNET_API_DEVELOPER_PORTAL_URL`    | _(none)_                                                | Portal where API tokens are obtained; when set, the documentation explains how to get one |
| `WATTNET_API_ACCESS_POLICY_PATH`      | _(none)_                                                | YAML file of the access policy. When set, the gate in front of the API must send the tier in `X-Wattnet-Tier` and each tier gets its groups of endpoints, zones per query, query range, history and forecast. Read again when the file changes |
| `WATTNET_API_MAX_QUERY_ZONE_DAYS`     | `400`                                                   | The most a query may ask, in zones times days of range (a year of one zone is 365; without `zone` a query asks every zone). It applies to every tier |
| `WATTNET_API_CACHE_MAX_AGE_SECONDS`   | `60`                                                    | Seconds a client may reuse an answer with data: the 200 answers of `/v1` and `/latest` (not `status`, `docs` or the errors) carry `Cache-Control: private, max-age=<this>`. `private` because the answer depends on the access level. `0` sends no header |

The access policy is the same file that the gate and the developer portal read (the tiers, their groups of endpoints and their limits). Without it the tiers are not checked, as in development; the cap of `WATTNET_API_MAX_QUERY_ZONE_DAYS` applies in both cases. A query that asks more than its tier allows is answered `403`, and one that is too big for the server `400`. A query string that the endpoint would read in silence is also answered `400`: a parameter that is repeated (no parameter is a list), one the endpoint does not know (a misspelt `zon` would otherwise ask every zone) or one with an empty value (`zone=`).

The connection to ClickHouse is configured by the storage library, with the prefix `CLICKHOUSE_` (not `WATTNET_API_`):

| Variable                 | Default      | Description                                                                          |
| ------------------------ | ------------ | ------------------------------------------------------------------------------------ |
| `CLICKHOUSE_HOST`        | `localhost`  | ClickHouse host                                                                      |
| `CLICKHOUSE_PORT`        | `8123`       | ClickHouse HTTP port                                                                 |
| `CLICKHOUSE_USER`        | `default`    | User                                                                                 |
| `CLICKHOUSE_PASSWORD`    | _(empty)_    | Password                                                                             |
| `CLICKHOUSE_DATABASE`    | `wattnet`    | Database                                                                             |
| `CLICKHOUSE_REPLICATED`  | `false`      | Create and use replicated tables, for a ClickHouse cluster with Keeper               |
| `CLICKHOUSE_BOOTSTRAP`   | `true`       | Create the database and the tables when starting. `false` when they are made apart (the API only reads): on a replicated database each `CREATE` waits for the replicas and the start takes minutes |

By default the API creates its tables when it starts (`CREATE ... IF NOT EXISTS`), so it does not start until ClickHouse answers; with `CLICKHOUSE_BOOTSTRAP=false` it creates nothing and `/readyz` answers 503 until ClickHouse does.

## Running the API

### With Poetry

```bash
wattnet-api
```

Or directly with Uvicorn:

```bash
uvicorn wattnet.api.main:versioned_app --host 0.0.0.0 --port 8000 --reload
```

### With Docker

```bash
docker run -d \
  -p 8000:8000 \
  -e CLICKHOUSE_HOST=<host> \
  ghcr.io/wattnet/wattnet-api:latest
```

The image runs as an unprivileged user (uid 10001). For a container platform, `GET /healthz` answers 200 while the process lives and `GET /readyz` answers 200 when ClickHouse answers and 503 when it does not; neither is part of the public API.

## Time series: `points` and `values`

Every series of the data endpoints (`generation`, `load`, `imports`, `exports`, `mix`, `footprints`, `impacts`, `environmental-score`, `flow-share`, `mix-share`, `footprint-share`, `impact-share` and `factors`) carries its data twice, in the same place of the same structure:

- `points`: a list of objects `{"timestamp", "value", "updated_at"}`. `updated_at` is the moment that version of the value was stored. Objects can grow with new fields without breaking the clients that read them by name.
- `values`: the list of `[timestamp, value]` pairs that the API has always returned, with the same rounding and order. It is **deprecated** (marked as such in the OpenAPI document) and it is removed after 28 February 2027, the same day the legacy authentication ends. Read `points` instead.

## The latest data

A query without `start` and `end` answers with the latest data before now: the API finds the latest point of the series it asks (one query, within the last 7 days) and reads that 15-minute interval. It does not depend on whether the current interval is published yet, so it is never empty while there is recent data. It is the latest moment of all the series of the query, so with several zones (or types) one whose data is late can be missing from the answer.

## Errors

Every error answers with the sentence that says what is wrong, in `detail`, and a stable identifier for programs, in `code`: `{"detail": "...", "code": "zone_and_coordinates_conflict"}`. Read `code` and show `detail`: the sentence can be reworded, the code does not change. The errors that FastAPI raises by itself have a code too (`validation_error` for a 422, whose `detail` stays the list of problems, and `not_found`).

| Status | Codes |
| --- | --- |
| 400 | `zone_and_coordinates_conflict`, `coordinates_incomplete`, `invalid_footprint_type`, `invalid_factor_type`, `invalid_impact_type`, `invalid_production_type`, `invalid_scope`, `invalid_operational_scope`, `time_range_incomplete`, `time_range_inverted`, `aggregate_requires_time_range`, `unknown_parameter`, `repeated_parameter`, `empty_parameter`, `query_too_big`, `invalid_resolution`, `resolution_with_aggregate` |
| 403 | `access_level_unknown`, `endpoint_group_not_allowed`, `zone_limit_exceeded`, `range_limit_exceeded`, `history_limit_exceeded`, `forecast_not_allowed` |
| 404 | `zone_not_found_for_coordinates`, `not_found` |
| 422 | `validation_error` |
| 500 | `zones_unavailable` |

The aggregates (`aggregate=true`) of `footprints`, `impacts`, `environmental-score` and `factors` carry `updated_at`, the most recent moment any value of the period was stored.
## Resolution of the series

The series of `load`, `generation`, `imports`, `exports`, `mix`, `footprints`, `impacts` and `environmental-score` come at the resolution of the data, 15 minutes. A year of one zone is about 35,000 points per series; with `resolution=1h` or `resolution=1d` each value is the average of its hour or day, and ClickHouse does the average, so far fewer rows travel. Without `resolution`, or with `resolution=15m`, nothing changes.

- The periods follow the UTC calendar: with `1h` they are the hours in UTC and with `1d` the days in UTC, whatever `start` is. The first and the last one average only the points inside the range, so they can have fewer points than the others.
- The negative values are left out before the average, as they are left out of the series without a resolution, so a period is the average of the values that stay.
- The version of each point that counts is chosen as always; a period is `valid` only if all its points are, and its `zone_status` is the worst of them.
- It cannot be used with `aggregate=true` (answered `400`: the aggregate is already one value), and the shares and the factors do not take it (`400`: the average of percentages is not the share of the sums, and a factor is one value per year).
- The limit of `WATTNET_API_MAX_QUERY_ZONE_DAYS` counts the range asked, not the rows returned.

## MCP (Model Context Protocol)

MCP is another interface of Wattnet, not another service: the same process, the same access policy and the same reads as the REST API. Each tool runs the handler of its REST endpoint, so the validation, the tiers, the services and `wattnet-storage` are shared and a change in the reading reaches both interfaces. The production hostnames are two names for one deployment:

| Interface | Host              | Path                           |
| --------- | ----------------- | ------------------------------ |
| REST      | `api.wattnet.eu`  | `/v1/...`                      |
| MCP       | `mcp.wattnet.eu`  | `/mcp` (streamable HTTP)       |

The application does not look at the host. The gateway sends `mcp.wattnet.eu` to the same upstream as `api.wattnet.eu` and does not change the path (`https://mcp.wattnet.eu/mcp` reaches `/mcp`), with the same authentication and access policy plugins: it validates the Bearer token and sends the tier in `X-Wattnet-Tier`, and the tools apply the same limits as the endpoints (groups, zones per query, range, history, forecast, size). The server is stateless, so it works with any number of workers behind a load balancer.

| Tool                      | REST endpoint         | Group of the policy     |
| ------------------------- | --------------------- | ----------------------- |
| `list_zones`              | `/zones`              | `zones`                 |
| `get_generation`          | `/generation`         | `energy_metrics`        |
| `get_load`                | `/load`               | `energy_metrics`        |
| `get_imports`             | `/imports`            | `energy_metrics`        |
| `get_exports`             | `/exports`            | `energy_metrics`        |
| `get_mix`                 | `/mix`                | `energy_metrics`        |
| `get_footprints`          | `/footprints`         | `environmental_metrics` |
| `get_impacts`             | `/impacts`            | `environmental_metrics` |
| `get_environmental_score` | `/environmental-score`| `environmental_metrics` |
| `get_flow_share`          | `/flow-share`         | `shares_metrics`        |
| `get_mix_share`           | `/mix-share`          | `shares_metrics`        |
| `get_footprint_share`     | `/footprint-share`    | `shares_metrics`        |
| `get_impact_share`        | `/impact-share`       | `shares_metrics`        |
| `get_factors`             | `/factors`            | `factors`               |
| `get_status`              | `/status`             | none                    |

The parameters, their limits and the result of a tool are those of its endpoint, and `tools/list` gives them as JSON Schema. A failure is a tool result with `isError` and a JSON text with the `status` and the stable `code` of the REST error (`zone_not_found_for_coordinates`, `invalid_resolution`, `zone_limit_exceeded`, `access_level_unknown`, `query_too_big`, ...). An unexpected failure is `internal_error`, with no details.

The server tells its version as the documentation of the API does: the commit of a snapshot image (the hexadecimal id in `BUILD_COMMIT`) and the version of the package in a release. It does not serve `subscriptions/listen` (the server has nothing to notify): a client that listened would keep a request open, and one of the concurrent requests of the account, for as long as it stayed connected.

To try it locally, start the API as usual (`wattnet-api`) and point a client at `http://localhost:8000/mcp`, for instance the MCP inspector (`npx @modelcontextprotocol/inspector`, transport streamable HTTP). Or by hand:

```bash
curl -s http://localhost:8000/mcp \
  -H 'content-type: application/json' -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

Without `WATTNET_API_ACCESS_POLICY_PATH` the tiers are not checked, as in REST. With it, send `-H 'X-Wattnet-Tier: <tier>'`. To deploy `mcp.wattnet.eu`, add a route for that host to the gateway, with the same upstream and the same plugins as `api.wattnet.eu` and the path unchanged; it needs no new container and no new setting. Limit the route to `/mcp`, so that the REST endpoints are not served under the MCP host. The application also serves a static landing page of the MCP interface at `/` (`wattnet/api/static/mcp.html`): route `GET /` of that host to it, with no token.

## Interactive API Documentation

Once the server is running, explore endpoints, parameters, and responses interactively:

| Interface    | URL                                                                            |
| ------------ | ------------------------------------------------------------------------------ |
| Swagger UI   | [http://localhost:8000/v1/docs](http://localhost:8000/v1/docs)                 |
| ReDoc        | [http://localhost:8000/v1/redoc](http://localhost:8000/v1/redoc)               |
| OpenAPI JSON | [http://localhost:8000/v1/openapi.json](http://localhost:8000/v1/openapi.json) |

The data endpoints are documented with the Bearer token scheme, so Swagger UI offers **Authorize** to send a token with the requests. The API does not validate the token itself: a gateway in front of it does. When `DEVELOPER_PORTAL_URL` is set, the description of the API explains where to get a token.

The production instance is available at **[https://api.wattnet.eu/docs](https://api.wattnet.eu/docs)**.

> The API is versioned. The current version is `v1`; the base URL is `https://api.wattnet.eu/v1/`.

### Health check

The `/v1/status` endpoint reports whether the API and its upstream dependencies (wattnet-storage, ENTSO-E, ELEXON, EPIAS) are reachable. Useful for readiness probes in containerised deployments:

```bash
curl http://localhost:8000/v1/status
```

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for environment setup, code style, and how to run the tests.

## License

This repository is licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).

See the [LICENSE](LICENSE) file for more details.

## Funding and Acknowledgments

This work was developed within the [GreenDIGIT](https://greendigit-project.eu/) project, funded by the European Union's Horizon Europe research and innovation programme under grant agreement No. [101131207](https://cordis.europa.eu/project/id/101131207), and by the Swiss State Secretariat for Education, Research and Innovation (SERI).

<img src="https://github.com/wattnet/.github/raw/main/images/GreenDIGIT logo color horizontal2.png" alt="GreenDIGIT Logo" width="230" align="right"/>
<img src="https://github.com/wattnet/.github/raw/main/images/EN_FundedbytheEU_RGB_POS.png" alt="EU Funded Logo" width="260" align="left"/>
<img src="https://github.com/wattnet/.github/raw/main/images/Flag_of_Switzerland.svg" alt="Swiss State Secretariat for Education, Research and Innovation (SERI)" height="50" align="left"/>
<br clear="all"/>

##### © 2026 Spanish National Research Council (CSIC). All rights reserved.
