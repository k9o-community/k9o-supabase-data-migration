# Supabase Data Migration

A library of functions for migrating from Supabase: it builds the requests that read the schema and related resources, maps Postgres types, translates row-level security policies and Edge Functions into review drafts, and tracks the phases of a migration run. It writes nothing into your project.

## Contents

1. [Quick start](#1-quick-start)
2. [What it does and does not do](#2-what-it-does-and-does-not-do)
3. [Requirements](#3-requirements)
4. [Install and configure](#4-install-and-configure)
5. [Troubleshooting](#5-troubleshooting)
6. [What it stores and where it sends data](#6-what-it-stores-and-where-it-sends-data)
7. [Limits](#7-limits)
8. [Placeholders](#8-placeholders)

## 1. Quick start

There is no code example for calling an installed extension: the package is a library of migration functions and registers no function or route handler.

1. Read the exported functions in `src/main.ts`.
2. From the package directory, run `bun run test` and `bun run typecheck`.

Every function that reads Supabase takes a sender (`AuthenticatedSender`). The default sender refuses each call and makes no request.

## 2. What it does and does not do

| Source | What the package does |
|---|---|
| Postgres schema (`public`) | Reads tables, columns and constraints, maps column types and drafts collection definitions in foreign-key order. |
| Table rows | Reads pages and counts them. The export phase returns counts and checkpoints, not the rows. |
| Row-level security policies | Rewrites `auth.*` expressions into Maker-Checker drafts. |
| Edge Functions | Reads their source and drafts Pathmaker workflow descriptions, guessing the trigger type from the source text. |
| Storage (opt-in) | The export phase lists buckets. Separate functions list and read objects. |
| Realtime channels | Lists them in the export phase and keeps no result. |

A run moves through `created`, `exporting`, `importing`, `validating` and `completed`, or `failed`. Phases change only by an explicit call. `runExportPhase`, `runImportPhase` and `runValidationTick` do the work of the middle three.

It does not:

- Create collections, insert rows, activate policies or workflows, or copy files. `runImportPhase` returns drafts in memory.
- Migrate database webhooks or Realtime subscriptions.
- Compare checksums. Validation compares row counts only.
- Serve the routes in the OpenAPI file.
- Install with a key or token. `install()` always throws, and the `/hooks/*` paths in the OpenAPI file have no handler.
- Receive webhooks.

The OpenAPI file describes operator routes (operator token) under `/api/supabase-data-migration`: create a run, read its status, run the export, import and validation phases, and read `/runs/{run_id}/schema-map` and `/runs/{run_id}/rls-translations`.

## 3. Requirements

- A credential role `supabase-management` (shape `bearer`), bound to a Supabase Management API personal access token. It serves the schema, policy, Edge Function, Storage listing and Realtime reads.
- Row reads, row counts and object downloads use the role `supabase-service-role` (the project service-role key, sent in both an `Authorization` and an `apikey` header). The manifest does not declare this role.
- A sender that implements `AuthenticatedSender`. The default one refuses. The extension never holds a credential.
- The project reference (not secret), passed on each call: 20 lowercase letters.
- Versions: `@k9o/extension-runtime` and `@k9o/extension-manifest` `^1.7.0`; the extension version is `1.0.1`.

## 4. Install and configure

The manifest declares no settings. It asks for these permissions:

| Domain | Action | Qualifier |
|---|---|---|
| `documents` | `read` | `_self` |
| `documents` | `write` | `_self` |
| `collections` | `read` | `*` |
| `collections` | `write` | `*` |
| `files` | `write` | `*` |

It declares these feature flags (project scope): `enable_rls_translation`, `enable_edge_function_translation`, `enable_dual_write_validation` (on by default), `enable_storage_migration` (off by default) and `batch_size`. The code does not read the manifest flags: `runExportPhase` takes a batch size (default 1000) and its own options (`enableRls`, `enableFunctions`, `enableStorage`).

## 5. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `SUPABASE_DATA_MIGRATION_CREDENTIAL_BROKER_UNAVAILABLE` | `install()` was called, or a read used the default sender | `install()` always refuses; pass a sender to the read functions |
| `SUPABASE_DATA_MIGRATION_VALIDATION_ERROR` | Invalid project reference or Edge Function slug | Read the message |
| `SUPABASE_DATA_MIGRATION_API_ERROR` | A Management API call failed or returned non-JSON | Read the status |
| `SUPABASE_DATA_MIGRATION_DB_FAILED` | A row read failed, or a table name is unsafe | Read the message |
| `SUPABASE_DATA_MIGRATION_STORAGE_DOWNLOAD_FAILED` | An object listing or download failed, or the object path is unsafe | Read the message |
| `runExportPhase requires phase=exporting` (or the import or validating equivalent) | The run is in another phase | Advance the run with `advancePhase` |
| No rows read after a resume | A run that starts at the `data` step has no table list | Start the export from the `schema` step |
| An Edge Function draft has trigger `unknown` | The source did not match a pattern, or could not be downloaded | Configure the trigger by hand |
| A count check shows 0 for Supabase | The count could not be read | Confirm the count in Supabase |

## 6. What it stores and where it sends data

The manifest declares no tables, and the functions keep no state: the caller holds the run object and the results.

Requests go to the sender as relative paths; the platform binds the destination. The schema and policy reads send SQL `SELECT` queries to the Management API. The default sender sends nothing.

## 7. Limits

| Limit | Value |
|---|---|
| Export batch size | 1000 rows per call by default |
| Paging | by limit and offset, with no ordering named; keep the source tables unchanged while reading |
| Table names | letters, digits and underscores, not starting with a digit, at most 63 characters |
| Policy expression | printable ASCII, at most 16384 characters |
| Storage object listing | 100 per page |
| Storage download | signed path valid for 60 seconds; the body is carried as a string, unsuited to binary objects |
| Resume | `runExportPhase` returns the run only when the call completes; checkpoints from a call that throws are not returned |

A column type with no mapping is drafted as `string` with a note. Policy translation is a text rewrite; review every draft.

## 8. Placeholders

| Placeholder | Stands for | Where to find it |
|---|---|---|
| `{run_id}` | A migration run id, in the OpenAPI paths | The `id` of a run object |
