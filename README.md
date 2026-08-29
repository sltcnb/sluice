# Sluice

Intake and routing for the [Citadel](https://github.com/sltcnb/citadel) DFIR pipeline.

Sluice takes evidence in, works out what each file is, and hands it to the parser that can read it. It accepts loose files, triage ZIPs (including the ones [Talon](https://github.com/sltcnb/talon) writes), disk images, and `.citadel` case archives exported by the platform. Every artifact is identified by magic bytes first, then extension, then filename; deduplicated by SHA-256; parsed by the matching [Babel](https://github.com/sltcnb/babel) plugin; and validated against the `ForensicEvent` contract before anything leaves the process.

This repo contains the declared surface (`brick.yaml`, `capabilities.yaml`) and the Celery runtime under [`worker/`](worker/).

## Pipeline position

```
Talon ──bundle──▶ Sluice ──ForensicEvent──▶ Rosetta ──ECS──▶ Elasticsearch / Sigil / Anvil / Augur
                    │
                    └─▶ Babel parser per artifact
```

## What goes in and what comes out

| | |
|---|---|
| Accepts | Any content type or filename. A Talon bundle manifest validates against `contracts/bundle_manifest/v1.json`. |
| Emits | `ForensicEvent` stream (`contracts/forensic_event/v1.json`) on the `events.parsed` Redis stream, plus bulk-indexed docs in Elasticsearch. |
| Needs | Babel, Redis (bus and queue), MinIO (blob store) |
| Health | `GET /healthz` |

Artifact types are whatever the selected Babel parser yields; Sluice does not define its own.

## Install

The declared surface needs no install. For the runtime:

```bash
cd worker
pip install -r requirements.txt
pip install git+https://github.com/sltcnb/citadel-contracts
```

Python 3.11 or newer.

## Running the worker

```bash
celery -A celery_app worker -Q ingest,module,harvest -l info
```

Tasks are namespaced `ingest.*`, `module.*` and `harvest.*`. Each carries a file path, a `case_id`, a `company`, and an optional `force_artifact_type` that overrides detection.

## Configuration

Set through environment variables. The ones you will actually need:

| Variable | Default | Purpose |
|---|---|---|
| `REDIS_URL` | | Bus and Celery broker |
| `ELASTICSEARCH_URL` | | Where parsed events are indexed |
| `MINIO_ENDPOINT` | | Blob store holding uploaded artifacts |
| `MINIO_BUCKET` | `forensics-cases` | Bucket name |
| `BUS_EMIT_ENABLED` | `false` | Publish to `bus:events.parsed:{company}` |
| `INGEST_DEDUP_TTL` | 7 days | Lifetime of the `fo:ingest:seen_sha256:{case_id}` dedup key |
| `PARSER_WALL_TIMEOUT_SEC` | | Kills a parser that runs too long |
| `WORKER_MAX_IN_FLIGHT` | | Backpressure limit |

Sandbox and resource limits (`PARSER_MEMORY_BYTES`, `SANDBOX_CPU_SECONDS`, `WORKER_SCRATCH_BUDGET_BYTES` and friends) are documented in [`worker/README.md`](worker/README.md).

## Delivery guarantees

Emission is at-least-once. Consumers are expected to deduplicate on `sha256`. Failed tasks retry with exponential backoff up to `WORKER_TASK_MAX_RETRIES`, then land in a dead-letter stream capped at `WORKER_DEAD_LETTER_MAXLEN`.

## Contracts

Schemas live in [citadel-contracts](https://github.com/sltcnb/citadel-contracts):

```bash
pip install git+https://github.com/sltcnb/citadel-contracts
```

Validation at runtime goes through `citadel_contracts.validate_forensic_event`. Stream naming follows the `bus_topics` spec in the same repo.

## License

[PolyForm Noncommercial 1.0.0](LICENSE). You can run, modify and self-host it for any noncommercial purpose. Commercial use needs written authorization from the copyright holder; see [LICENSING.md](LICENSING.md).

Note that this is a source-available license, not an OSI-approved open source license.

## Related

[Citadel](https://github.com/sltcnb/citadel) (platform) · [Talon](https://github.com/sltcnb/talon) (upstream) · [Babel](https://github.com/sltcnb/babel) (parsers) · [Rosetta](https://github.com/sltcnb/rosetta) (downstream) · [citadel-contracts](https://github.com/sltcnb/citadel-contracts) (schemas)
