# Docs-to-code audit: website and shared data contract

Audit date: 2026-12-04 · Area: public website and the frozen v1 data contract it vendors · Evidence: static reading of the repositories at the commits below

## Summary

The website's copy of the shared v1 contract is exact: all 46 vendored files are byte-identical to the research repository's `contracts/v1`, and every hash in the website's provenance file matches. The counts the docs quote for the contract (29 component kinds, 45 rules, 59 dependency edges, 29 display labels) also hold. Most of the drift is in how the docs describe the future switch from synthetic data to a real API. The OpenAPI spec requires a bearer token on every route, but the site's HTTP client sends none, and no doc mentions this. The setup instructions for `http` mode leave out a variable without which the site will not start. There is also a set of smaller stale details: the demo banner, the fixture count, undocumented routes, the compare limit, the nav description, the CI job list, branch naming and links that use the repository's old name. Nothing found here affects what the live site shows today, which runs on synthetic fixture data only.

## Scope

| Repository | Audited commit | Role in this audit |
| --- | --- | --- |
| `pick-your-ai-website` | [`9d0558b`](https://github.com/Pick-Your-AI/pick-your-ai-website/commit/9d0558bb1be3c2633d94bebb3dcaf030e5957419) (2026-12-03) | Docs, site code, CI, vendored contract copy |
| `pick-your-ai-research` | [`0160812`](https://github.com/Pick-Your-AI/pick-your-ai-research/commit/01608126652bd67bafd61763039a2e2d9ffaf8e1) (2026-11-19) | Upstream source of the frozen v1 contract |
| `pick-your-ai-catalog-pipeline` | [`a568ef2`](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/commit/a568ef2ebe4035175c51f2fee521a630981cc39a) (2026-12-03) | Cross-reference only (planned API placement and auth assumptions) |
| `pick-your-ai-android` | [`341da99`](https://github.com/Pick-Your-AI/pick-your-ai-android/commit/341da99db84a2cc86c959698c4bcf826dafa08cf) | Cross-reference only (shared-service placement decision) |

All links below are permalinks pinned to these commits. Each citation shows the cited lines in the link text and quotes the key text from that line.

## Findings

| # | Severity | Finding |
| --- | --- | --- |
| H1 | High | The OpenAPI spec requires auth on every route; the site's HTTP client sends none, and no doc says so |
| H2 | High | `http`-mode setup docs and `.env.example` omit a required variable |
| M1 | Medium | The demo banner does not disappear in `http` mode, contrary to the docs |
| M2 | Medium | The fixture catalog has 65 items, not 64 |
| M3 | Medium | `/templates` and `/ascii-study` are missing from both sitemaps |
| L1 | Low | Compare is limited to 3 options, not 4 |
| L2 | Low | The primary nav no longer matches the description |
| L3 | Low | "All routes are lazy-loaded" is not quite true |
| L4 | Low | The CI job list omits the required `visual-performance` job |
| L5 | Low | The CONTRIBUTING scripts table is out of date |
| L6 | Low | Branch-naming rules differ between README, AGENTS and CONTRIBUTING |
| L7 | Low | Docs and two site links still use the old repository name `Pick-Your-AI/pickyour.ai` |
| L8 | Low | The planned API location in this repository is documented only in other repositories |

### H1. The OpenAPI spec requires auth on every route; the site's HTTP client sends none, and no doc says so

**Severity:** High

**Docs say:**

- The vendored spec applies `bearerAuth` globally, so it covers read routes too:
  - [`pick-your-ai-website/contracts/v1/api/openapi.yaml:L11-L12`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/contracts/v1/api/openapi.yaml#L11-L12)
    > `- bearerAuth: []`
  - [`pick-your-ai-website/contracts/v1/api/openapi.yaml:L303-L307`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/contracts/v1/api/openapi.yaml#L303-L307)
    > `scheme: bearer`
- The same spec's description says only writes are authenticated, which contradicts the global rule:
  - [`pick-your-ai-website/contracts/v1/api/openapi.yaml:L7-L8`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/contracts/v1/api/openapi.yaml#L7-L8)
    > `All write routes are authenticated;`
- The website's integration guide says the UI's endpoints all exist in v1. Its sections on providers, configuration and the integration checklist never mention auth or tokens:
  - [`pick-your-ai-website/docs/DATA_INTEGRATION.md:L92`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/docs/DATA_INTEGRATION.md#L92)
    > `The endpoints the UI needs all exist in openapi v1, except these gaps.`
  - [`pick-your-ai-website/docs/DATA_INTEGRATION.md:L46-L72`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/docs/DATA_INTEGRATION.md#L46-L72)
    > `Set these at build time`
- The catalog-pipeline plan assumes reads are authenticated:
  - [`pick-your-ai-catalog-pipeline/planning/source-audit.json:L273`](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/a568ef2ebe4035175c51f2fee521a630981cc39a/planning/source-audit.json#L273)
    > `frozen authenticated GET reads`

**Code shows:**

- The site's only HTTP client sends `Accept` and `Content-Type` plus per-call headers. It sends no `Authorization` header and omits credentials:
  - [`pick-your-ai-website/src/data/http/client.ts:L38-L48`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/data/http/client.ts#L38-L48)
    > `credentials: 'omit',`
- A search of `src/data` for `Authorization` and `token` finds no auth code. The only matches are pricing meter names in fixtures.

**Why it matters:** A backend built to the spec would reject every request the site makes in `http` mode, reads included. Two repositories also read the spec differently: the pipeline plan assumes authenticated reads, while the site assumes public ones.

**Suggested fix:** Contract owners: decide whether v1 reads are public, then make the spec's `security` and description agree through the contract-change process. Website maintainers: document the decision in `docs/DATA_INTEGRATION.md`, and add a token flow if reads stay authenticated.

### H2. `http`-mode setup docs and `.env.example` omit a required variable

**Severity:** High

**Docs say:**

- CONTRIBUTING says that copying `.env.example` is how to change the data provider:
  - [`pick-your-ai-website/CONTRIBUTING.md:L15`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/CONTRIBUTING.md#L15)
    > `` Copy `.env.example` to `.env.local` to change the data provider (`VITE_DATA_MODE=fixture|http`). ``
- `.env.example` has only two variables (4 lines in the file, counted):
  - [`pick-your-ai-website/.env.example:L1-L4`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/.env.example#L1-L4)
    > `VITE_API_BASE_URL=`
- The build contract and the environment-variable reference list only `VITE_DATA_MODE` and `VITE_API_BASE_URL` as data inputs:
  - [`pick-your-ai-website/docs/DEPLOYMENT_CONTRACT.md:L7-L11`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/docs/DEPLOYMENT_CONTRACT.md#L7-L11)
    > `` `VITE_API_BASE_URL` | empty ``
  - [`pick-your-ai-website/docs/operations/environment-variables.md:L25-L29`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/docs/operations/environment-variables.md#L25-L29)
    > `` `VITE_API_BASE_URL` | empty | Only used in `http` mode. ``
- Only the integration guide lists all five variables, including `VITE_CATALOG_SNAPSHOT`, `VITE_PRICEBOOK_ID` and `VITE_BUILD_STORE`:
  - [`pick-your-ai-website/docs/DATA_INTEGRATION.md:L50-L56`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/docs/DATA_INTEGRATION.md#L50-L56)
    > `` Required in `http` mode, because v1 has no "current snapshot" endpoint ``

**Code shows:**

- Provider setup throws if `VITE_CATALOG_SNAPSHOT` is missing in `http` mode:
  - [`pick-your-ai-website/src/data/config.ts:L30-L31`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/data/config.ts#L30-L31)
    > `VITE_CATALOG_SNAPSHOT is required when VITE_DATA_MODE=http.`
- Builds stay in browser storage, even in `http` mode, unless `VITE_BUILD_STORE=http`:
  - [`pick-your-ai-website/src/data/config.ts:L36`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/data/config.ts#L36)
    > `remoteBuilds: env.VITE_BUILD_STORE === 'http',`
  - [`pick-your-ai-website/src/data/http/providers.ts:L320`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/data/http/providers.ts#L320)
    > `builds: cfg.remoteBuilds ? new HttpBuildRepository(client) : new LocalBuildRepository(),`
- These are Vite build-time variables, baked into the bundle as the integration guide says. They are not runtime switches.
  - [`pick-your-ai-website/docs/DATA_INTEGRATION.md:L48`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/docs/DATA_INTEGRATION.md#L48)
    > `baked into the static bundle`

**Why it matters:** A contributor who follows CONTRIBUTING or `.env.example`, or an operator who follows the build contract, gets a configuration error at startup. They also may not realise that saved builds still stay in the browser.

**Suggested fix:** Add `VITE_CATALOG_SNAPSHOT`, `VITE_PRICEBOOK_ID` and `VITE_BUILD_STORE` to `.env.example`, `docs/DEPLOYMENT_CONTRACT.md` and `docs/operations/environment-variables.md`, or link those docs to the table in `docs/DATA_INTEGRATION.md` §3.

### M1. The demo banner does not disappear in `http` mode, contrary to the docs

**Severity:** Medium

**Docs say:**

- [`pick-your-ai-website/docs/DATA_INTEGRATION.md:L58`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/docs/DATA_INTEGRATION.md#L58)
  > `` In `http` mode the demo banner disappears ``

**Code shows:**

- The layout renders `<DemoBanner />` with no mode condition:
  - [`pick-your-ai-website/src/components/layout.tsx:L243`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/components/layout.tsx#L243)
    > `<DemoBanner />`
- In `http` mode the banner keeps its synthetic-data wording and adds one sentence:
  - [`pick-your-ai-website/src/components/layout.tsx:L44`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/components/layout.tsx#L44)
    > `synthetic illustrative demo data`
  - [`pick-your-ai-website/src/components/layout.tsx:L46`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/components/layout.tsx#L46)
    > `{mode === 'http' ? ' This deployment reads a configured API.' : ''}`

**Why it matters:** Once real data is served, the site would still tell users it shows synthetic demo data. That undercuts the trust the evidence labels are meant to build.

**Suggested fix:** Decide what the banner should do in `http` mode (hide it, or reword it for real data), then align either the code or `docs/DATA_INTEGRATION.md` §3.

### M2. The fixture catalog has 65 items, not 64

**Severity:** Medium

**Docs say:**

- [`pick-your-ai-website/docs/DATA_INTEGRATION.md:L76`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/docs/DATA_INTEGRATION.md#L76)
  > `holds 64 fictional items covering all 29 kinds`

**Code shows:**

- `DEMO_ITEMS` contains 65 `item(...)` entries covering 29 distinct kinds (counted: top-level `item(` calls between the array's opening and closing lines, and their distinct kind arguments):
  - [`pick-your-ai-website/src/data/fixture/catalog.ts:L63`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/data/fixture/catalog.ts#L63)
    > `export const DEMO_ITEMS: CatalogItem[] = [`
  - [`pick-your-ai-website/src/data/fixture/catalog.ts:L801`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/data/fixture/catalog.ts#L801)
    > `];`

**Why it matters:** The count is small, but the doc is the reference reviewers use to check that the fixtures are complete. A stale number makes the next count harder to trust.

**Suggested fix:** Change "64" to "65" in `docs/DATA_INTEGRATION.md` §5, or drop the exact number.

### M3. `/templates` and `/ascii-study` are missing from both sitemaps

**Severity:** Medium

**Docs say:**

- The product sitemap lists 11 entries. Neither route is among them:
  - [`pick-your-ai-website/docs/PRODUCT.md:L21-L33`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/docs/PRODUCT.md#L21-L33)
    > `/about, /legal         Project context; privacy and terms`
- The architecture route list also leaves out both:
  - [`pick-your-ai-website/docs/ARCHITECTURE.md:L66`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/docs/ARCHITECTURE.md#L66)
    > `` `/` · `/builder` · `/catalog` ``

**Code shows:**

- Both routes are registered:
  - [`pick-your-ai-website/src/app/routes.tsx:L17`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/app/routes.tsx#L17)
    > `{ path: 'ascii-study', lazy: page(() => import('../pages/AsciiStudyPage')) },`
  - [`pick-your-ai-website/src/app/routes.tsx:L26`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/app/routes.tsx#L26)
    > `{ path: 'templates', lazy: page(() => import('../pages/TemplatesPage')) },`
- `/templates` is linked from the footer and from the Home page:
  - [`pick-your-ai-website/src/components/layout.tsx:L167`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/components/layout.tsx#L167)
    > `<Link to="/templates">Starter stacks</Link>`
  - [`pick-your-ai-website/src/pages/HomePage.tsx:L75`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/pages/HomePage.tsx#L75)
    > `to="/templates"`
- `/ascii-study` is documented only in the design docs:
  - [`pick-your-ai-website/docs/ASCII_ART_DIRECTION.md:L9`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/docs/ASCII_ART_DIRECTION.md#L9)
    > `` then open `/ascii-study` ``
  - [`pick-your-ai-website/docs/DESIGN_SYSTEM.md:L99`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/docs/DESIGN_SYSTEM.md#L99)
    > `` The draft proposal is available at `/ascii-study`. ``

**Why it matters:** The sitemaps are the map for testing, accessibility review and SEO. A user-facing page (Starter stacks) that is missing from them is easy to miss in review.

**Suggested fix:** Add `/templates` to both sitemaps. Add `/ascii-study` too, marked as an internal design-review page, or note why it is left out.

### L1. Compare is limited to 3 options, not 4

**Severity:** Low

**Docs say:**

- [`pick-your-ai-website/docs/PRODUCT.md:L39`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/docs/PRODUCT.md#L39)
  > `compares up to four options`

**Code shows:**

- [`pick-your-ai-website/src/features/catalog/PartList.tsx:L53`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/features/catalog/PartList.tsx#L53)
  > `const MAX_COMPARE = 3;`
- The changelog already says three:
  - [`pick-your-ai-website/CHANGELOG.md:L10`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/CHANGELOG.md#L10)
    > `up to three products as columns`

**Why it matters:** Small, but it shapes what testers and designers expect.

**Suggested fix:** Change "four" to "three" in `docs/PRODUCT.md`.

### L2. The primary nav no longer matches the description

**Severity:** Low

**Docs say:**

- [`pick-your-ai-website/docs/PRODUCT.md:L19`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/docs/PRODUCT.md#L19)
  > `The primary nav is **Builder** (with a selection count), Catalog, Compare, My Builds, Methodology and About.`

**Code shows:**

- The nav starts with "Discover" (`/`) and has 7 entries (counted):
  - [`pick-your-ai-website/src/components/layout.tsx:L11-L18`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/components/layout.tsx#L11-L18)
    > `{ to: '/', label: 'Discover', end: true },`
- The counter sits on a separate "Your stack" header link. It counts filled layers, not selections:
  - [`pick-your-ai-website/src/components/layout.tsx:L118-L120`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/components/layout.tsx#L118-L120)
    > `Your stack`
  - [`pick-your-ai-website/src/components/layout.tsx:L129`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/components/layout.tsx#L129)
    > `` aria-label={`${filledLayers} of ${LAYERS.length} layers selected`} ``

**Why it matters:** Small. Accessibility and e2e test authors use this description.

**Suggested fix:** Update the nav sentence in `docs/PRODUCT.md` to list "Discover" and the "Your stack" layer counter.

### L3. "All routes are lazy-loaded" is not quite true

**Severity:** Low

**Docs say:**

- [`pick-your-ai-website/docs/ARCHITECTURE.md:L66`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/docs/ARCHITECTURE.md#L66)
  > `All routes are lazy-loaded.`

**Code shows:**

- `/builder` is imported eagerly:
  - [`pick-your-ai-website/src/app/routes.tsx:L5`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/app/routes.tsx#L5)
    > `import BuilderRoute from '../features/builder/BuilderRoute';`
  - [`pick-your-ai-website/src/app/routes.tsx:L18`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/app/routes.tsx#L18)
    > `{ path: 'builder', Component: BuilderRoute },`
- The same doc explains the eager builder shell earlier on:
  - [`pick-your-ai-website/docs/ARCHITECTURE.md:L26`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/docs/ARCHITECTURE.md#L26)
    > `The builder route includes a small loading shell in the initial bundle`

**Why it matters:** Minor internal inconsistency in one doc.

**Suggested fix:** Change line 66 to "All routes except the builder shell are lazy-loaded."

### L4. The CI job list omits the required `visual-performance` job

**Severity:** Low

**Docs say:**

- The build contract lists 7 jobs, from `quality` to `ci-required` (counted). `visual-performance` is not among them:
  - [`pick-your-ai-website/docs/DEPLOYMENT_CONTRACT.md:L39-L47`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/docs/DEPLOYMENT_CONTRACT.md#L39-L47)
    > `Aggregate; fails unless every job above succeeded`

**Code shows:**

- [`pick-your-ai-website/.github/workflows/ci.yml:L111`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/.github/workflows/ci.yml#L111)
  > `visual-performance:`
- [`pick-your-ai-website/.github/workflows/ci.yml:L177`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/.github/workflows/ci.yml#L177)
  > `needs: [quality, unit, build, e2e, visual-performance, audit, dependency-review]`
- The testing guide does list it:
  - [`pick-your-ai-website/docs/TESTING.md:L28`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/docs/TESTING.md#L28)
    > `` `CI` requires the `visual-performance` job through `ci-required`. ``

**Why it matters:** Operations reads the build contract to learn which checks gate a deploy.

**Suggested fix:** Add a `visual-performance` row to the job table in `docs/DEPLOYMENT_CONTRACT.md`.

### L5. The CONTRIBUTING scripts table is out of date

**Severity:** Low

**Docs say:**

- [`pick-your-ai-website/CONTRIBUTING.md:L55`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/CONTRIBUTING.md#L55)
  > `Vitest unit and integration tests`

**Code shows:**

- `test` also runs a Node test file first:
  - [`pick-your-ai-website/package.json:L22`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/package.json#L22)
    > `"test": "node --test scripts/deploy/live-admission.test.mjs && vitest run",`
- The table (lines 44-57) leaves out 4 scripts (counted): `test:watch`, `test:visual`, `test:lighthouse` and `fonts:subset`.
  - [`pick-your-ai-website/package.json:L23-L28`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/package.json#L23-L28)
    > `"fonts:subset": "node scripts/subset-fonts.mjs"`

**Why it matters:** Contributors who run only Vitest locally may miss a failure that CI will catch.

**Suggested fix:** Refresh the scripts table from `package.json`.

### L6. Branch-naming rules differ between README, AGENTS and CONTRIBUTING

**Severity:** Low

**Docs say:**

- README and AGENTS allow only four prefixes:
  - [`pick-your-ai-website/README.md:L127`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/README.md#L127)
    > `` Work on a `feat/...`, `fix/...`, `docs/...`, or `ci/...` branch. ``
  - [`pick-your-ai-website/AGENTS.md:L31`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/AGENTS.md#L31)
    > `` Work on a `feat/…`, `fix/…`, `docs/…`, or `ci/…` branch. ``
- CONTRIBUTING adds `contrib/<login>/<topic>` for early contributors and forks for everyone else:
  - [`pick-your-ai-website/CONTRIBUTING.md:L20`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/CONTRIBUTING.md#L20)
    > `` early contributors use `contrib/<your-login>/<topic>`; other contributors work from a fork. ``

**Code shows:** Not checkable from the repository. Branch protection lives in GitHub settings.

**Why it matters:** New contributors and coding agents (which read AGENTS.md) get different instructions.

**Suggested fix:** Make CONTRIBUTING the single source and have README and AGENTS link to it, or copy its full rule into both.

### L7. Docs and two site links still use the old repository name `Pick-Your-AI/pickyour.ai`

**Severity:** Low

**Docs say:**

- The security policy sends vulnerability reports to the old repository's advisory page:
  - [`pick-your-ai-website/SECURITY.md:L5`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/SECURITY.md#L5)
    > `https://github.com/Pick-Your-AI/pickyour.ai/security/advisories/new`
- Issue and PR links (counted per line: 4 on DATA_INTEGRATION:7, 6 on CONTRIBUTING:71, 2 on RESEARCH_MAPPING:21):
  - [`pick-your-ai-website/docs/DATA_INTEGRATION.md:L7`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/docs/DATA_INTEGRATION.md#L7)
    > `https://github.com/Pick-Your-AI/pickyour.ai/issues/15`
  - [`pick-your-ai-website/CONTRIBUTING.md:L71`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/CONTRIBUTING.md#L71)
    > `https://github.com/Pick-Your-AI/pickyour.ai/issues/20`
  - [`pick-your-ai-website/docs/RESEARCH_MAPPING.md:L21`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/docs/RESEARCH_MAPPING.md#L21)
    > `https://github.com/Pick-Your-AI/pickyour.ai/issues/15`
- Operations records link to workflow runs under the old name:
  - [`pick-your-ai-website/docs/operations/deployment-runbook.md:L109-L115`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/docs/operations/deployment-runbook.md#L109-L115)
    > `https://github.com/Pick-Your-AI/pickyour.ai/actions/runs/`
  - [`pick-your-ai-website/docs/operations/backup-and-rollback.md:L37`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/docs/operations/backup-and-rollback.md#L37)
    > `https://github.com/Pick-Your-AI/pickyour.ai/actions/runs/38923312356`
  - [`pick-your-ai-website/docs/operations/troubleshooting.md:L42`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/docs/operations/troubleshooting.md#L42)
    > `https://github.com/Pick-Your-AI/pickyour.ai/actions/runs/38921731368`
- The research roadmap does the same:
  - [`pick-your-ai-research/docs/roadmap.md:L30`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/docs/roadmap.md#L30)
    > `https://github.com/Pick-Your-AI/pickyour.ai/issues/163`

**Code shows:**

- The site's "Source on GitHub" footer link and the Legal page use the old name:
  - [`pick-your-ai-website/src/components/layout.tsx:L21`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/components/layout.tsx#L21)
    > `const SITE_REPO = 'https://github.com/Pick-Your-AI/pickyour.ai';`
  - [`pick-your-ai-website/src/pages/LegalPage.tsx:L8`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/pages/LegalPage.tsx#L8)
    > `const SITE_REPO = 'https://github.com/Pick-Your-AI/pickyour.ai';`

**Why it matters:** GitHub usually redirects renamed repositories, but this audit could not check that statically. A redirect also breaks if the old name is ever reused. The security-advisory link matters most.

**Suggested fix:** Replace `Pick-Your-AI/pickyour.ai` with `Pick-Your-AI/pick-your-ai-website`, starting with `SECURITY.md` and the two `SITE_REPO` constants. Historical run links can stay if a note says so.

### L8. The planned API location in this repository is documented only in other repositories

**Severity:** Low

**Docs say:**

- Other repositories place the future API server in this repository, under `services/planner-api`. The Android baseline makes clear the folder does not exist yet:
  - [`pick-your-ai-android/docs/SERVICE_BASELINE.md:L47-L49`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/docs/SERVICE_BASELINE.md#L47-L49)
    > `This is a source`
  - [`pick-your-ai-catalog-pipeline/README.md:L32`](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/a568ef2ebe4035175c51f2fee521a630981cc39a/README.md#L32)
    > `` places the future builder API in the website's `services/planner-api` lane. ``
- This repository's docs describe it as static only:
  - [`pick-your-ai-website/README.md:L107`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/README.md#L107)
    > `This site is intentionally static.`
  - [`pick-your-ai-website/AGENTS.md:L12`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/AGENTS.md#L12)
    > `**Static only.** The host has no Node runtime.`

**Code shows:**

- There is no `services/` directory at the audited commit. No file in the website repository mentions `planner-api` (searched: 0 hits).

**Why it matters:** This is not a contradiction today: the folder is a plan, and the plan says so. But maintainers of this repository would not learn from their own docs that another team expects a server package here, or that it must stay separate from the static `dist/` build.

**Suggested fix:** Add a short "Planned: `services/planner-api`" note to `README.md` or `docs/ARCHITECTURE.md` that links the Android service baseline.

## Confirmed matches

These docs claims were checked against code or data and hold.

- **Vendored contract is exact.** `diff -rq` of the website's `contracts/v1` against the research repository's `contracts/v1` finds no difference across 46 files (counted). All 46 SHA-256 hashes in the provenance file match the files (recomputed). Pinned upstream commit:
  - [`pick-your-ai-website/contracts/PROVENANCE.json:L4`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/contracts/PROVENANCE.json#L4)
    > `"sourceSha": "d4bdca479f78439b3b98e7418b37acbaccbaa63c",`
- **Display labels match their source.** The sidecar's SHA-256 is the same as the research file `research/T0-configuration/display-labels/v1.0.0.json` (recomputed). Its 29 label keys equal the 29 registry kinds (compared).
  - [`pick-your-ai-website/contracts/display-labels/PROVENANCE.json:L7`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/contracts/display-labels/PROVENANCE.json#L7)
    > `"sha256": "526af0435348c025d041a21a81fc574c3e0797a307768c79ff36bc444a66f623"`
- **Contract counts.** The registry has 29 kinds (T0 2, T1 3, T2 5, T3 5, T4 5, T5 4, T6 5) and `schema_version` 1.0.0. The baseline has 45 rules and 59 edges (all counted from the JSON). The OpenAPI version and base path:
  - [`pick-your-ai-website/contracts/v1/api/openapi.yaml:L4`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/contracts/v1/api/openapi.yaml#L4)
    > `version: 1.0.0`
  - [`pick-your-ai-website/contracts/v1/api/openapi.yaml:L10`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/contracts/v1/api/openapi.yaml#L10)
    > `- url: /v1`
- **Production builds use fixtures.** CI builds with the fixture data mode:
  - [`pick-your-ai-website/.github/workflows/ci.yml:L73`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/.github/workflows/ci.yml#L73)
    > `VITE_DATA_MODE: fixture`
- **The only network call is gated behind `http` mode.** `src/data/http/client.ts` has the single `fetch(` call in `src/` (searched). It is reached only through `createHttpProviders`:
  - [`pick-your-ai-website/src/data/http/client.ts:L21`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/data/http/client.ts#L21)
    > `this.fetchImpl = opts.fetch ?? ((input, init) => fetch(input, init));`
  - [`pick-your-ai-website/src/data/config.ts:L25`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/data/config.ts#L25)
    > `if (mode === 'fixture') return createFixtureProviders({ latencyMs: 120 });`
- **CSP matches the docs.** `connect-src 'self'`, as `docs/DATA_INTEGRATION.md` says:
  - [`pick-your-ai-website/public/.htaccess:L58`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/public/.htaccess#L58)
    > `connect-src 'self'`
  - [`pick-your-ai-website/docs/DATA_INTEGRATION.md:L60`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/docs/DATA_INTEGRATION.md#L60)
    > `` The production CSP is `connect-src 'self'`. ``
- **Node 22.** `.nvmrc` contains `22`, and the engines field and CI agree:
  - [`pick-your-ai-website/package.json:L8-L9`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/package.json#L8-L9)
    > `"node": ">=22"`
  - [`pick-your-ai-website/.github/workflows/ci.yml:L13`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/.github/workflows/ci.yml#L13)
    > `NODE_VERSION: '22'`
- **Preview port 4317:**
  - [`pick-your-ai-website/vite.config.ts:L14`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/vite.config.ts#L14)
    > `preview: { port: 4317, strictPort: true },`
- **Deploy only after full CI on `main`.** The workflow calls CI, and `deploy` requires CI to succeed:
  - [`pick-your-ai-website/.github/workflows/deploy-production.yml:L10-L12`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/.github/workflows/deploy-production.yml#L10-L12)
    > `branches: [main]`
  - [`pick-your-ai-website/.github/workflows/deploy-production.yml:L27-L32`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/.github/workflows/deploy-production.yml#L27-L32)
    > `if: needs.ci.result == 'success' && github.ref == 'refs/heads/main'`
- **HTTP providers call the documented OpenAPI paths,** including the `?version=` query that the spec requires for rulesets, `If-Match` and `Idempotency-Key`:
  - [`pick-your-ai-website/src/data/http/providers.ts:L117`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/data/http/providers.ts#L117)
    > `` `/rulesets/${enc(id)}?version=${enc(version)}`, ``
  - [`pick-your-ai-website/contracts/v1/api/openapi.yaml:L66-L69`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/contracts/v1/api/openapi.yaml#L66-L69)
    > `in: query`
  - [`pick-your-ai-website/src/data/http/providers.ts:L297-L298`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/data/http/providers.ts#L297-L298)
    > `` 'If-Match': `"${expectedRevision}"`, ``
- **The documented v1 gaps are real.** Resource estimates are POST-only:
  - [`pick-your-ai-website/contracts/v1/api/openapi.yaml:L181-L182`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/contracts/v1/api/openapi.yaml#L181-L182)
    > `post:`
  - The pricebook `meter` enum has 13 values and no egress or training meter (enumerated from `contracts/v1/schemas/pricebook.schema.json`).
- **Fixtures are clearly synthetic:** `demo.` ids, a `synthetic` tag, unverified provenance with a fixture note, four "(demo)" starters (counted) and one deliberately expired rate:
  - [`pick-your-ai-website/src/data/fixture/catalog.ts:L43`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/data/fixture/catalog.ts#L43)
    > `` id: `demo.${kind}.${input.slug}`, ``
  - [`pick-your-ai-website/src/data/fixture/catalog.ts:L52`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/data/fixture/catalog.ts#L52)
    > `tags: ['synthetic', ...(input.tags ?? [])],`
  - [`pick-your-ai-website/src/data/fixture/catalog.ts:L26`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/data/fixture/catalog.ts#L26)
    > `'SYNTHETIC DEMO FIXTURE for the PickYour.AI preview.`
  - [`pick-your-ai-website/src/data/fixture/pricebook.ts:L44`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/data/fixture/pricebook.ts#L44)
    > `// Deliberately expired`
- **Share links travel in the URL fragment:**
  - [`pick-your-ai-website/src/domain/share.ts:L4-L5`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/domain/share.ts#L4-L5)
    > `Share links carry the build in the URL fragment`
- **Evaluator parity matches upstream:** 41 passed, 4 skipped in both repositories:
  - [`pick-your-ai-website/tests/unit/evaluator-parity.test.ts:L51`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/tests/unit/evaluator-parity.test.ts#L51)
    > `{ passed: 41, failed: 0, unknown: 0, skipped: 4 }`
  - [`pick-your-ai-research/contracts/v1/README.md:L133`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/contracts/v1/README.md#L133)
    > `**41 passed, 4 skipped, 0 failed, 0 unknown**`
- **Research import manifest:** `IMPORT_MANIFEST.json` lists 43 files and `UPSTREAM_SHA256SUMS` has 43 lines (both counted):
  - [`pick-your-ai-research/contracts/v1/IMPORT_MANIFEST.json:L3`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/contracts/v1/IMPORT_MANIFEST.json#L3)
    > `"contract_version": "1.0.0"`

## Method and limits

- **Static evidence only.** No repository code, build or test was run. Findings come from reading files at the audited commits, plus small read-only scripts (`diff`, `grep`, `sha256`, isolated `python3` JSON readers) that took repository paths as arguments.
- **Every citation was re-checked.** After writing, a script opened each cited file at its line range and confirmed that the quoted text is present there.
- **Corrections to the working notes.** Several line references in the working notes were corrected during verification. Examples: the "Your stack" counter is at line 120, not 118. CONTRIBUTING:71 holds 6 old-name links, not 5. `SECURITY.md` was added to L7. One draft finding was dropped as not drift (the `contracts/v1/README.md` reference to a renamed file, which `ADOPTION.md` already maps). The "missing `services/planner-api`" item was downgraded to Low, because the Android baseline states the folder is a plan.
- **Not checked.** Live-site behaviour, GitHub settings (branch protection, redirects for the renamed repository) and anything that needs git history (the clones are shallow).
