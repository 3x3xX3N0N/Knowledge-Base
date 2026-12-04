# Data contract and API

> Status as of 2026-12-04 (code checked) · Sources: pick-your-ai-research, pick-your-ai-website, pick-your-ai-catalog-pipeline, pick-your-ai-android, Dec 1 all-hands · Visibility: private-derived

## What it is

The **shared data contract** is the agreed format for everything in the builder: the catalog item, the user's build, compatibility rules, prices and cost estimates. Every app (website, Android, Apple) and every data producer must use it, so all parts read the data the same way.

It is called **contract v1.0.0** (`ai-builder-contract-v1`). It lives in the research repo under `contracts/v1/`. The website keeps an identical copy (checked 2026-12-04: all 46 files match byte for byte, including the schemas, OpenAPI, SQL and Python). The Android and iPhone apps bundle the same v1.0.0 files.

## What exists today

- **29 component kinds** across seven tiers, T0 Requirements to T6 Operations (for example `model`, `accelerator`, `vector_database`).
- JSON Schemas for catalog items, catalog snapshots, builds, selections, rulesets, dependency graphs, evaluation reports, quality evaluation runs, pricebooks, cost and resource estimates, deployment manifests, events and shared common types.
- A **starter set of 45 compatibility rules and 59 dependency edges**. These are proposals and have not been validated against real data.
- **An OpenAPI spec** (`api/openapi.yaml`, base path `/v1`). It is the reference HTTP API, so McNeely's Swagger suggestion is already partly met. A spec exists, but no server implements it.
- An optional reference Postgres layout (`sql/postgres_reference.sql`), a small Python reference rule evaluator and synthetic example data.
- English display labels for the 29 kinds, released separately as v1.0.0 and used by the website.

## Key rules

- **Unknown is never "compatible."** Compatibility results are `pass`, `fail`, `unknown` or `skipped`.
- Everything is versioned and immutable: a change means a new revision, never an edit in place.
- No secrets are stored; credentials appear only as `secret://` references.
- **v1 is frozen.** Changes go through research issue #40 as a new, separately versioned contract.

## What is planned or missing

The website's [DATA_INTEGRATION](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/main/docs/DATA_INTEGRATION.md) section 7 lists gaps in v1:
- no endpoint for the "current" catalog snapshot
- no way to read resource (VRAM) estimates
- no list or delete for builds
- no evidence endpoint
- missing billing meters for egress and training

Nobody in the new repos owns these gaps.

The catalog pipeline drafts its own broader contract (`catalog-pipeline-draft-0.1.0`). It covers more domains than the builder, and its output would be converted ("projected") into v1 for the builder. See [catalog-pipeline.md](catalog-pipeline.md).

## Who leads

There is no named contract owner. Changes go through research #40 with owner review. The schema, hardware and data-quality READMEs all point here and say they "build on" the contract.

## Open problems

- **No API server exists.** The planned host (Node and Postgres on Render, in the website repo's `services/planner-api` folder, which does not exist yet) comes from the [Android service baseline](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/docs/SERVICE_BASELINE.md) of 2026-10-18. Nobody has accepted the operating-owner role. See the conflicts in [README](README.md).
- New work (hardware PC-part kinds, schema entities) needs fields and kinds that frozen v1 lacks. No v2 is planned.
- The API requires login (`bearerAuth`) on every route, reads included ([`pick-your-ai-website/contracts/v1/api/openapi.yaml:L11-L12`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/contracts/v1/api/openapi.yaml#L11-L12)), so a plain public static copy cannot claim to implement it ([pipeline ARCHITECTURE](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/main/docs/ARCHITECTURE.md)). But the spec's own description says only write routes are authenticated ([`pick-your-ai-website/contracts/v1/api/openapi.yaml:L7-L8`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/contracts/v1/api/openapi.yaml#L7-L8)), and the website's HTTP client sends no token. A server built to the spec would reject every request the site makes. Someone has to decide whether reads are public.
- The research docs date from mid-October 2026. [docs/roadmap.md](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/docs/roadmap.md) still points Apple delivery at the old `pickyour.ai` repo (program #163).

## Originals

- [contracts/v1/README.md](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/contracts/v1/README.md): the package map and rules. **Start here.**
- [contracts/v1/ADOPTION.md](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/contracts/v1/ADOPTION.md): how v1 was imported and frozen
- [contracts/v1/docs/](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/contracts/v1/docs/COMPONENTS.md): components, dependencies, pricing and gates
- [docs/vision.md](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/docs/vision.md), [docs/roadmap.md](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/docs/roadmap.md): goals and phases (the roadmap has no dates)
- [research README](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/README.md)
