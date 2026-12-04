# Product: how Pick Your AI is built

> Status as of 2026-12-04 (code checked) · Sources: pick-your-ai-research, pick-your-ai-catalog-pipeline, pick-your-ai-schema, pick-your-ai-data-quality, pick-your-ai-hardware, pick-your-ai-website, pick-your-ai-voice-builder, pick-your-ai-cloud-agents, Dec 1 all-hands · Visibility: private-derived

Pick Your AI is a PCPartPicker-style builder for AI stacks. You pick parts (a workload, a model, a GPU, a vector database and so on), and the site checks whether they fit together and what they might cost. This section explains the technical pieces behind that and how they connect.

**The short version:** the website exists and works as a preview, but **all data on it is synthetic (made up for demo)**. No real catalog, database, API server or running data pipeline exists yet. The new repos (schema, data quality, hardware, voice builder) were created on 2026-12-02 and contain only a README.

## How the pieces connect (intended design)

```text
research findings (pick-your-ai-research)
   │  shared data contract v1: 29 component kinds, JSON Schemas, OpenAPI spec
   ▼
catalog pipeline  ── collects sources, checks rights and evidence, builds versioned releases
   ▼
database schema   ── Postgres tables that store catalog, prices, builds
   │  data quality ── second-person checks, rules as data, coverage, benchmark links
   ▼
API (contract v1 /v1 endpoints; not built)
   ▼
website (static React app on pickyour.ai) · voice builder · Apple/Android apps
```

The hardware repo feeds records into the catalog. Cloud agents is a separate research area. No original document draws this whole chain. It is assembled here from the separate READMEs, so treat it as a summary, not an agreed architecture.

## Components

| Component | Page | Status today | Lead |
| --- | --- | --- | --- |
| Data contract and API | [api-and-contract.md](api-and-contract.md) | **Exists** as a frozen spec (v1.0.0, incl. OpenAPI). No API server runs. | Contract changes via research #40; no named lead |
| Catalog pipeline | [catalog-pipeline.md](catalog-pipeline.md) | **Planning, draft schemas and offline synthetic tools exist.** Nothing ingests real data. | No named lead; issues unassigned (recent work by CompleteTech and others) |
| Database schema | [schema.md](schema.md) | **Scaffold only** (README) | Mark, with CompleteTech and oxferd |
| Data quality | [data-quality.md](data-quality.md) | **Scaffold only** (README) | zwright |
| Hardware catalog | [hardware.md](hardware.md) | **Scaffold only** (README); some research exists elsewhere | Luigi, with LARS |
| Website | [website.md](website.md) | **Exists**: live preview at pickyour.ai, synthetic data | LARS (dagon.so), with —ARI— and hasselnuts (Dec 1) |
| Voice builder | [voice-builder.md](voice-builder.md) | **Prototype** in a website pull request; repo is a scaffold | LARS (dagon.so) |
| Cloud agents | [cloud-agents.md](cloud-agents.md) | **Scaffold only**; "implementation has not started" | oxferd (initial maintainer) |

## Open conflicts

1. **Who owns the database and where the API runs: three descriptions.**
   - An Android decision dated 2026-10-18 ([SERVICE_BASELINE](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/docs/SERVICE_BASELINE.md)) picks one TypeScript/Node API plus managed PostgreSQL on Render, with the server code in a `services/planner-api` folder inside the website repo. That folder does not exist yet. The catalog pipeline repeats this ([README](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/main/README.md), [ARCHITECTURE](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/main/docs/ARCHITECTURE.md)). Nobody has accepted the operating-owner role.
   - The new [schema repo](https://github.com/Pick-Your-AI/pick-your-ai-schema/blob/main/README.md) (Mark, 2026-12-02) says it holds "the Postgres database design behind the catalog".
   - The [website docs](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/main/README.md) describe a static site on GoDaddy with no Node runtime and never mention `planner-api`.
   - Also unclear: whether the pipeline's own Postgres staging state (ARCHITECTURE) is separate from Mark's schema.
2. **Contract v1 is frozen, but new work wants new kinds and fields.** Hardware #45 (PC build parts) and schema #42/#43 (new entities, model split) don't fit the 29 frozen kinds. The pipeline has its own separate draft contract (`catalog-pipeline-draft-0.1.0`). No v2 plan exists.
3. **Does Mark's schema serve the OpenAPI spec, replace it or extend it?** No document says. McNeely's suggestion of an OpenAPI/Swagger spec is partly met already: `contracts/v1/api/openapi.yaml` exists. It requires a login token on every route, which the website's HTTP client does not send (see [api-and-contract.md](api-and-contract.md)).
4. **Overlap between data quality and the pipeline.** Both describe evidence review and verification ([evidence grades](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/main/docs/evidence-grades.md) vs. the data-quality README).
5. **Website leadership.** The website's CONTRIBUTING lists an Oct 19 roster (CompleteTech, BunsDev as lead maintainers). The Dec 1 all-hands named LARS as front-end lead. The docs have not been updated.
6. **No CES plan in these repos.** Nothing says what will be shown at CES (Jan 6-9 2027) or who delivers it. The only CES document is the pipeline's [source qualification](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/main/docs/pilots/ces-2027-source-qualification.md), which found none of the three exhibitor sources it reviewed usable.

## Where new volunteers can start

- **Front end:** the website runs locally with `npm ci && npm run dev` (see [website.md](website.md)). Coordinate with LARS's team before rebuilding any page.
- **Data:** read the [contract README](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/contracts/v1/README.md) first. Everything else builds on it.
- The new repos list their open work as issue numbers in `internal-discussion`, which only members can see.
