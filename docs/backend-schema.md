# Backend Schema

> [!NOTE]
> Reach Extract has no database and no server. The "backend" is the on-disk
> evidence bundle each extraction writes, plus the in-code platform registry.
> The canonical field-level contract is the
> [normalized schema reference](../skills/social-media-extract/references/schema.md)
> and [Output and evidence](output-and-evidence.md); this document maps them and
> points to the code that produces each file.

## Where each entity lives

| Entity | Storage | Defined in code |
| --- | --- | --- |
| Platform registry (`PLATFORMS`) | In memory; source file | `skills/social-media-extract/scripts/lib/platforms.mjs` |
| `manifest.json` | `<out>/<timestamp>-<platform>/` | `skills/social-media-extract/scripts/reach-extract.mjs` (`manifest` object) |
| `record.json` | same bundle | `skills/social-media-extract/scripts/lib/normalize.mjs` (`normalize`) |
| `evidence.jsonl` | same bundle; one `record.evidence` item per line | `reach-extract.mjs` (writes it from `record.evidence`) |
| `instructions.json` | same bundle; only with `--instructions` | `skills/social-media-extract/scripts/lib/instructions.mjs` (`extractInstructions`) |
| `raw/<NN>-<label>.stdout`, `.stderr` | same bundle | `skills/social-media-extract/scripts/lib/runner.mjs` (`executePlan`) |
| `media/`, `transcript/` | same bundle; optional | `skills/social-media-extract/scripts/lib/audio.mjs` |

Identifiers: `run_id` is a timestamp-derived string and also prefixes the bundle
directory name; there are no other generated IDs
([Output and evidence](output-and-evidence.md#bundle-naming)). Retention,
rotation, and deletion are not implemented
([Configuration](configuration.md#output-location-and-retention)).

## Bundle model

```mermaid
erDiagram
  MANIFEST ||--|{ STEP : lists
  STEP ||--o| RAW_OUTPUT : writes
  RECORD ||--o{ EVIDENCE : indexes
  EVIDENCE }o--|| STEP : "source_step"
  RECORD ||--o{ GAP : reports
  RECORD }o--|| MANIFEST : "provenance"
  INSTRUCTIONS ||--o{ CANDIDATE : contains
  CANDIDATE }o--|| STEP : "evidence.source_step"
```

Both `schema_version` fields and the `run_id` appear in `manifest.json` and
`record.json`; `instructions.json` carries `schema_version`, `source`, and no
`run_id`. All three are `0.1.0` in the code read.

## Fields

Owned by the documents below; this table is only a map.

| File | Top-level fields | Owner |
| --- | --- | --- |
| `manifest.json` | `schema_version`, `run_id`, `request` (`url`, `platform`, `options`), `steps[]` (`label`, `evidence`, `required`, `command`, `ok`, `non_empty`, `exit_code`, `timed_out`, `started_at`, `duration_ms`, `error`) | [Output and evidence](output-and-evidence.md#manifestjson) |
| `record.json` | `schema_version`, `run_id`, `source`, `content`, `evidence`, `gaps`, `provenance` | [Output and evidence](output-and-evidence.md#recordjson), [schema](../skills/social-media-extract/references/schema.md) |
| `evidence.jsonl` | `kind`, `value`, `source_step`, `source_path` per line | [Output and evidence](output-and-evidence.md#evidencejsonl) |
| `instructions.json` | `schema_version`, `source`, `basis`, `language`, `gaps`, `steps`, `prerequisites`, `warnings`, `commands`, `stats` | [Output and evidence](output-and-evidence.md#instructionsjson) |

Evidence kinds: `title`, `text`, `comment`, `transcript`, `author`, `media`.
Metrics live in `content.metrics`, not in `evidence`.

## Gaps

Requested evidence kinds not found, plus `instructions: unsupported-language`.
A gap means "not captured by this run"
([Output and evidence](output-and-evidence.md#gaps)).

## Platform registry

Each `PLATFORMS` entry declares `name`, `hosts`, `capabilities`, and a
`buildSteps(url, options)` function that returns steps with `label`,
`evidence`, `command`, `args`, and `required`. The registry currently holds 11
entries: xiaohongshu, twitter, bilibili, v2ex, reddit, facebook, instagram,
youtube, xiaoyuzhou, linkedin, xueqiu. Run `npm run platforms` for the live
list. Routes and boundaries per platform are owned by
[Platform routing](../skills/social-media-extract/references/platforms.md); how
to add one is in [Development](development.md#add-or-change-a-platform).

## Versioning and migrations

- Consumers check `schema_version`, ignore unknown additive fields, and do not
  assume platform-specific raw shapes
  ([Output and evidence](output-and-evidence.md#schema-stability)).
- A breaking shape change requires a version bump and updated fixtures
  ([Development](development.md#extend-normalization)).
- No migration tooling exists: bundles are append-only and never rewritten.

## Open items

| Item | Status |
| --- | --- |
| Machine-readable JSON Schema files for the bundle | `MISSING`; only prose and examples exist |
| Bundle retention policy | `OPEN`; not implemented ([Architecture](architecture.md#current-limitations)) |
| Per-value provenance for metrics | `MISSING`; the latest walked value wins ([Architecture](architecture.md#current-limitations)) |
