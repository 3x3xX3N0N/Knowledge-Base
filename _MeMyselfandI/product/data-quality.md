# Data quality

> Status as of 2026-12-04 (code checked) · Sources: pick-your-ai-data-quality, pick-your-ai-catalog-pipeline, pick-your-ai-research · Visibility: public

## What it is

Keeping the catalog trustworthy. It has four parts:
- a second person verifies each record
- compatibility rules are written as machine-readable data, not prose
- coverage is tracked for all 29 component types
- each benchmark measurement is tied to the exact hardware, model and engine it measured

## What exists today

**Only a README and a LICENSE** (README created 2026-12-02, LICENSE added 2026-12-03). The raw material it will work on is in the research repo, as the README describes:
- `catalog/proposals/`: **124 unverified** catalog records. Recounted from the JSON on 2026-12-04: all 407 catalog provenance entries (and the 14 price-rate entries) are `unverified`, and 10 of the 29 kinds have no records.
- `research/T1|T2|T3-*/rules/`: compatibility rules written as prose
- about 140 measurement files in `research/market/measurements/` and `research/T2-infrastructure/measurements/`

## Planned work

Issues in `internal-discussion` (members only):
- #49 link benchmark measurements to catalog items (shared with hardware)
- #50 turn prose rules into machine-readable rules
- #51 fill the 10 component kinds that have no data
- #52 verify the 124 catalog records

## Who leads

**zwright**, with casualsmoker and CompleteTech.

## Boundaries

The README says these are **not** part of data quality:
- the contract (research repo)
- the database design ([schema](schema.md))
- hardware records ([hardware](hardware.md))
- **automated pipeline validation** ([catalog pipeline](catalog-pipeline.md))

## Open problems

- **Overlap with the pipeline.** The pipeline already drafts evidence grades, freshness and review gates ([evidence-grades](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/main/docs/evidence-grades.md), [freshness](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/main/docs/freshness.md)). The line between "human review records" (here) and "automated validation" (pipeline) is not spelled out.
- The research validators do not enforce the evidence labels (source-checked vs verified, unknown vs unsupported); today that is human review only. See [evidence rules](../catalog/evidence-rules.md).
- The research contract already ships a reference Postgres layout with a `quality_evaluation_runs` table among its 12 ([`pick-your-ai-research/contracts/v1/sql/postgres_reference.sql:L1-L5`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/contracts/v1/sql/postgres_reference.sql#L1-L5)); how review records relate to it is not stated.
- Machine-readable rules must fit the contract's ruleset format. New rule types may need a contract change through research #40.
- There is no review template or record format yet.

## Start here

Not defined yet. A reasonable first read is the [contract README](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/contracts/v1/README.md) (rules, evidence, "unknown is never compatible"), then the [catalog proposals README](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/catalog/proposals/README.md). Ask zwright before starting on #52.

## Originals

- [pick-your-ai-data-quality/README.md](https://github.com/Pick-Your-AI/pick-your-ai-data-quality/blob/main/README.md) (2026-12-02)
