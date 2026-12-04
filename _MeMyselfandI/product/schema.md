# Database schema

> Status as of 2026-12-04 (code checked) · Sources: pick-your-ai-schema, pick-your-ai-research, pick-your-ai-android, Dec 1 all-hands · Visibility: private-derived

## What it is

The database design for the catalog: tables, migrations, ID rules, seed and test data, and the decisions behind them. The repo says the target is **Postgres**. At the Dec 1 all-hands, Postgres was described as "likely", so treat it as the working choice rather than a final decision.

## What exists today

**Only a README and a LICENSE** (the LICENSE was added on 2026-12-03). The repo was created on 2026-12-02. There are no tables, migrations or decisions yet.

Related material that does exist elsewhere:
- an optional reference Postgres layout in the research contract: "AI Builder v1.0 reference persistence; PostgreSQL 15+", schema `ai_builder`, 12 tables from `catalog_snapshots` to `event_outbox`. It says the JSON Schemas stay the source of truth and these tables do not replace them ([`pick-your-ai-research/contracts/v1/sql/postgres_reference.sql:L1-L5`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/contracts/v1/sql/postgres_reference.sql#L1-L5))
- the Android shared-service decision, which already sizes a managed PostgreSQL 18 database on Render ([SERVICE_BASELINE](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/docs/SERVICE_BASELINE.md))

## Planned work

From the README. The issues live in `internal-discussion` (members only), under parent #19 "Data schema and database", with gaps #40–#54:
- #40 one ID scheme for every repo
- #41 normalized tables vs. JSON snapshots
- #42 add organization, license, region and currency entities
- #43 split models into family, release and artifact

## Who leads

**Mark**, confirmed at the Dec 1 all-hands, working with **CompleteTech** and **oxferd**. The README also lists zwright and casualsmoker on the team.

## Boundaries

- **Here:** the database design.
- **Not here:** the shared data contract (JSON Schemas, OpenAPI, component kinds). That stays in the research repo, and changes go through research #40. See [api-and-contract.md](api-and-contract.md).

## Open problems

- **Ownership conflict.** Three documents describe the database differently: the Android/pipeline plan (Node API and Postgres on Render, code in the website repo's `services/planner-api`), this repo, and the website (static hosting, no server). See [README](README.md#open-conflicts).
- **Does the schema serve contract v1's OpenAPI, replace it or extend it?** Not stated.
- Issues #42/#43 add entities that frozen v1 doesn't have. That implies a contract v2 nobody has planned yet.
- The pipeline plans its own Postgres staging state ([catalog-pipeline.md](catalog-pipeline.md)). How it relates to this schema is undecided. The pipeline has no Postgres code yet; the contract's reference SQL above is the only Postgres DDL so far.
- The README doesn't link the website, pipeline or data-quality repos, and only data quality and hardware link here.

## Start here

There is no setup or first task yet. A newcomer should read the [contract README](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/contracts/v1/README.md) (the "Layered model" section shows the objects to store), then ask Mark which of #40–#43 to take.

## Originals

- [pick-your-ai-schema/README.md](https://github.com/Pick-Your-AI/pick-your-ai-schema/blob/main/README.md) (2026-12-02)
