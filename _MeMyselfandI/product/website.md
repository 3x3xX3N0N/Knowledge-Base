# Website (pickyour.ai)

> Status as of 2026-12-04 (code checked) · Sources: pick-your-ai-website, Dec 1 all-hands · Visibility: private-derived

## What it is

The public builder at https://pickyour.ai. You choose components tier by tier (T0 Requirements to T6 Operations), and it shows:
- what is selected and what is still needed
- which choices conflict, and why
- what is **unknown**
- what the stack may cost, where prices are evidenced

It is a decision-support tool, not a chatbot or a model leaderboard ([PRODUCT](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/main/docs/PRODUCT.md)).

## What exists today

- **A working preview.** All 29 component kinds, compatibility checks from the v1 ruleset, local drafts with revisions, export/import, share links, a Starter stacks page (`/templates`), side-by-side comparison of up to 3 parts, preview cost estimates and accessibility work aimed at WCAG 2.2 AA.
- **All data is synthetic.** There are 65 fictional catalog items ([`pick-your-ai-website/src/data/fixture/catalog.ts:L63-L801`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/data/fixture/catalog.ts#L63-L801); the repo's DATA_INTEGRATION doc still says 64), each labelled and with a `demo.*` ID, plus a synthetic pricebook and four demo starter stacks. A banner says so.
- **Stack:** React 19, TypeScript, Vite, TanStack Query and Playwright. It is a **static** site on GoDaddy shared hosting, with no server-side code.
- **Builds are saved in your browser only.** There are no accounts. Share links carry the build in the URL fragment, so they are not stored on a server.
- **Ready for a real API, but off by default.** This is a build-time setting. `http` mode needs `VITE_DATA_MODE=http` plus `VITE_API_BASE_URL` and `VITE_CATALOG_SNAPSHOT`, or the site refuses to start ([`pick-your-ai-website/src/data/config.ts:L25-L37`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/data/config.ts#L25-L37)). `.env.example` lists only the first two. Builds stay in the browser unless `VITE_BUILD_STORE=http`. The client sends no login token ([`pick-your-ai-website/src/data/http/client.ts:L38-L48`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/data/http/client.ts#L38-L48)), while the contract's OpenAPI requires one on every route (see [api-and-contract.md](api-and-contract.md)). Production builds in `fixture` mode because no API exists yet.
- **Recent work:** a large "parts list" redesign modelled on PCPartPicker, still under "Unreleased" in the [CHANGELOG](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/main/CHANGELOG.md).
- **Deploys automatically:** every merge to `main` goes to production once full CI passes.

## Who leads

The Dec 1 all-hands named **LARS (dagon.so)** as front-end lead, with **—ARI—** and **hasselnuts**. It is the biggest team, so **coordinate with them rather than rebuild pages**.

The repo's [CONTRIBUTING](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/main/CONTRIBUTING.md) still shows an Oct 19 roster (CompleteTech and BunsDev as lead maintainers) and calls it a historical snapshot.

## Open problems

- **No backend.** Saving builds to a server, accounts, server-side sharing and real prices all need the API, which doesn't exist. Using one also requires a hosting change: the content security policy only allows the site's own origin.
- **Conflict over the API.** Other repos plan the API inside this repo's `services/planner-api` folder. That folder does not exist yet, and this repo's docs never mention it and describe the site as static only. See [README](README.md#open-conflicts).
- [DATA_INTEGRATION](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/main/docs/DATA_INTEGRATION.md) was last reconciled on 2026-10-19. Four of its links (issues #15-#18) still use the old repo name `pickyour.ai`, as do the site's own "Source on GitHub" and Legal links.
- The docs don't explain how a new front-end volunteer coordinates with LARS's team or what will be shown at CES.
- Capacity (VRAM) estimates always show "Unknown", because v1 has no endpoint to read resource estimates.

## Start here

1. Install Node 22 or newer, then `npm ci` and `npm run dev` (http://localhost:5173, synthetic data).
2. Read [AGENTS.md](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/main/AGENTS.md) (the rules every change must follow) and [CONTRIBUTING.md](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/main/CONTRIBUTING.md). Early contributors branch as `contrib/<login>/<topic>`; everyone else works from a fork. Merging needs one approval from someone other than you and a green `ci-required` check, and only maintainers merge.
3. Before changing pages, talk to LARS's team.

## Originals

- [README](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/main/README.md) · [ARCHITECTURE](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/main/docs/ARCHITECTURE.md) · [PRODUCT](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/main/docs/PRODUCT.md) · [DATA_INTEGRATION](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/main/docs/DATA_INTEGRATION.md) · [DESIGN_SYSTEM](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/main/docs/DESIGN_SYSTEM.md) · [TESTING](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/main/docs/TESTING.md)
- Deployment: [DEPLOYMENT_CONTRACT](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/main/docs/DEPLOYMENT_CONTRACT.md) · [operations/](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/main/docs/operations/README.md)
- Research traceability: [RESEARCH_MAPPING](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/main/docs/RESEARCH_MAPPING.md) · UX notes: [pcpartpicker-ux-notes](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/main/docs/research/pcpartpicker-ux-notes.md)
