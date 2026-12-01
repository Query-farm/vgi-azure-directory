<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Sync Microsoft Entra ID Users, Groups & Devices in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-azure-directory/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-azure-directory/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-azure-directory/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-azure-directory?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/azure-directory/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-azure-directory</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A [VGI](https://query.farm) worker (**Microsoft Entra Directory**) for DuckDB. Microsoft Entra ID (Azure AD) directory objects as incremental (delta) DuckDB table functions over Microsoft Graph: `directory_users_delta`, `directory_groups_delta` and `directory_devices_delta`. Each scan returns the objects created or updated (`change_type = 'upsert'`) or deleted (`'removed'`) since the last cursor, plus a single marker row (`_row_kind = 'marker'`) whose `_delta_next` holds the `@odata.deltaLink` to persist. Call with no arguments for a full sync; pass `delta_token := '<link>'` for an incremental one.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/azure-directory/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'azure' AS azure (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-azure-directory'
);

-- Bind directory_users_delta and expose its result columns (credential-
-- free; drop LIMIT 0 and attach an azure_graph secret to sync real users)
SELECT id, user_principal_name, display_name, account_enabled
FROM azure.main.directory_users_delta()
LIMIT 0;

-- Bind directory_groups_delta and expose its result columns (credential-
-- free; attach an azure_graph secret to sync real groups)
SELECT id, display_name, mail, security_enabled
FROM azure.main.directory_groups_delta()
LIMIT 0;

-- Bind directory_devices_delta and expose its result columns (credential-
-- free; attach an azure_graph secret to sync real devices)
SELECT id, display_name, operating_system, account_enabled
FROM azure.main.directory_devices_delta()
LIMIT 0;
```

## Documentation

- **[Orchard: Sync Microsoft Entra ID Users, Groups & Devices](https://query.farm/products/orchard/connectors/azure-directory/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/azure-directory/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
