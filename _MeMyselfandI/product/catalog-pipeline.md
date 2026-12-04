# Catalog pipeline

> Status as of 2026-12-04 (code checked) · Sources: pick-your-ai-catalog-pipeline, pick-your-ai-research · Visibility: public

## What it is

The machinery that will turn research and outside sources into a trustworthy, versioned catalog. It covers the whole path:
- register a source and check whether we may use it
- collect the data
- quarantine and validate it
- normalize it
- review the evidence
- check publication rights
- release an immutable version that apps can read

It also handles freshness, corrections and withdrawals. Its scope is broader than the builder: models, hardware, datasets, papers, agents, costs and more.

## What exists today

- **A detailed plan:** a charter, architecture, a delivery plan (718 lines) and **81 planned issues** under program #1, tracked in GitHub Project #8. As of the 2026-10-23 audit, all 81 were open and unassigned.
- **A draft contract** of its own, `catalog-pipeline-draft-0.1.0`. It is separate from the frozen builder v1 ([schemas/README](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/main/schemas/README.md)).
- **Offline, synthetic-only building blocks** merged in November: [evidence grades](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/main/docs/evidence-grades.md), [freshness rules](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/main/docs/freshness.md), quarantine, audit chain, change classification and [contract conformance tests](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/main/docs/testing/contract-conformance.md). Each says plainly that it is an unaccepted draft working on fictional data. In code these are 7 small Python modules in `src/` (audit, changes, delivery, evidence, freshness, quarantine, reconciliation) with 272 tests.
- **A CES 2027 source check** ([pilot](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/main/docs/pilots/ces-2027-source-qualification.md), 2026-11-24). It reviewed three exhibitor data sources (Bosch, Belkin via Channel3, BLUETTI) and proposed **"no fit"** for all three, mainly because none offers a verified product feed with clear rights: Bosch's Home Connect is an appliance-control API, not a product feed; BLUETTI's feed coverage, identifiers and permitted use are unverified; only Belkin/Channel3 has a documented feed, and its rights remain unresolved ([pilot, source table](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/main/docs/pilots/ces-2027-source-qualification.md)).

The README itself says: **"No production ingestion, catalog release or hosted service was deployed."** All examples are synthetic. The code confirms it: there are no connectors, fetchers, scheduler or publisher, and no Postgres or Render code or config. The pipeline also does not read the research contract (`contracts/v1`) or the research proposals; no file references them.

## Planned design (not built)

- Workers in TypeScript/Node, matching the planned API service ([ARCHITECTURE](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/main/docs/ARCHITECTURE.md)). Today all code is Python, including the merged building blocks in `src/`, not just the planning scripts. There is no TypeScript or `package.json` in the repo.
- Pipeline state (attempts, checkpoints, review decisions) in **its own PostgreSQL**, with separate least-privilege identities, possibly on the same provider (Render) as the API ([ARCHITECTURE](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/main/docs/ARCHITECTURE.md)). Nothing of this exists in code yet.
- Releases are delivered to the future `services/planner-api` in the website repo. The pipeline does **not** build its own user-facing backend.
- No universal expiry (TTL) on facts. A new snapshot never invalidates a saved build.

## Who leads

The repo names no lead, and its plan says work stays unassigned until a maintainer accepts it. Most merged work so far comes from CompleteTech and other contributors.

## Open problems

- The README opens with bootstrap audit details (issue counts, run IDs, commit hashes) instead of what the project is, and its status snapshot dates from 2026-10-23. Its "100-test" figure is stale: `tests/` now has 272 tests ([README](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/main/README.md)).
- Its boundary table doesn't mention the new schema, data-quality, hardware or voice-builder repos, and they don't link back.
- **Postgres overlap:** is the pipeline's staging database part of Mark's schema work or separate? The only Postgres DDL in this area is the research contract's optional reference layout: schema `ai_builder`, 12 tables ([`pick-your-ai-research/contracts/v1/sql/postgres_reference.sql:L1-L5`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/contracts/v1/sql/postgres_reference.sql#L1-L5)). The pipeline has none.
- **Evidence-review overlap** with [data quality](data-quality.md).
- (Resolved) The validation commands in the README all exist, and CI runs exactly that set on every pull request ([`pick-your-ai-catalog-pipeline/.github/workflows/validate.yml:L22-L31`](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/a568ef2ebe4035175c51f2fee521a630981cc39a/.github/workflows/validate.yml#L22-L31)).

## Start here

1. Read [charter.md](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/main/docs/charter.md), then [ARCHITECTURE.md](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/main/docs/ARCHITECTURE.md).
2. Pick an open issue from program #1 and follow [CONTRIBUTING.md](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/main/CONTRIBUTING.md). Branches are `contrib/<login>/<topic>`, and every pull request needs an independent approval.
3. The 81 issue bodies in [planning/issues/](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/main/planning/README.md) are generated from JSON. Edit the planning sources, not the generated Markdown.

## Originals

[README](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/main/README.md) · [ARCHITECTURE](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/main/docs/ARCHITECTURE.md) · [DELIVERY_PLAN](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/main/docs/DELIVERY_PLAN.md) · [RESEARCH_HANDOFFS](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/main/docs/RESEARCH_HANDOFFS.md) · [OPERATIONS](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/main/docs/OPERATIONS.md) · [BOOTSTRAP_STATUS](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/main/docs/BOOTSTRAP_STATUS.md) · [runbooks](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/main/docs/runbooks/quarantine.md)
