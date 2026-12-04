# Pick Your AI: documentation vs. code audit

**Audit date:** 2026-12-04 · **Scope:** all 24 repositories in the Pick-Your-AI GitHub organization · **Method:** static reading of each repository at one pinned commit. Nothing was built, run or tested.

This report checks whether the project's documentation still matches what the code and data actually do. Every finding links to the exact lines on GitHub, pinned to the commit that was audited, so the line numbers stay correct as the repositories change. The line numbers also appear in each link's text. The full evidence, with exact quotes of each cited line, is in the six area reports in [`areas/`](areas/).

## Summary

**The code mostly matches its own technical documentation.** The drift is in status lines, counts and setup instructions that stopped being updated while the work went on. The shared v1 data contract is byte-identical everywhere it is copied. The website and both phone apps really do run on synthetic data only, as documented.

Six findings need prompt attention:

1. **Two privacy issues:** a real work email address is committed in 7 files of `ai-usage-ledger-skill`, and that skill's scanner records prompt text by default.
2. **The API spec contradicts itself on authentication.** The website's client would fail against a server built strictly to the spec.
3. **The website's `http`-mode setup steps** leave out a variable the site needs to start.
4. **The org `SECURITY.md` doesn't exist.** Nine public READMEs link to it.
5. **The Android progress ledger is a month behind the code.**
6. **Android's docs say the APK can't be installed,** although the repo already contains the re-signing steps that make sideloading possible. That is the realistic route to a CES demo device.

| Area | High | Medium | Low | Report |
|---|---|---|---|---|
| Website and v1 contract | 2 | 3 | 8 | [areas/website-and-contract.md](areas/website-and-contract.md) |
| Research and catalog pipeline | 0 | 3 | 6 | [areas/research-and-pipeline.md](areas/research-and-pipeline.md) |
| Android app | 2 | 1 | 3 | [areas/android.md](areas/android.md) |
| iPhone / iPad app | 0 | 2 | 2 | [areas/ios.md](areas/ios.md) |
| Leaderboard and sustainability | 0 | 1 | 5 | [areas/leaderboard-and-sustainability.md](areas/leaderboard-and-sustainability.md) |
| Org tooling and other repositories | 2 | 4 | 6 | [areas/org-tooling-and-other-repos.md](areas/org-tooling-and-other-repos.md) |
| **Total** | **6** | **14** | **30** | **50 findings** |

**Severity:** *High* means a reader acting on the docs would do the wrong thing, or personal data is exposed. *Medium* means the docs are materially out of date or contradict the code. *Low* means a small inaccuracy or a gap.

## High findings

### 1. A real person's work email address is committed in 7 files (privacy)
*ai-usage-ledger-skill.* The README calls the examples synthetic, but a real work address is the default contact in the PDF renderer and appears in six more example and config files.
- **Docs say:** [`ai-usage-ledger-skill/README.md:L110`](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/2b8c64c63277d620d342fd3735de656c84981119/README.md#L110)
- **Code shows:** [`ai-usage-ledger-skill/scripts/render_pdf.py:L23`](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/2b8c64c63277d620d342fd3735de656c84981119/scripts/render_pdf.py#L23) and [`examples/report_config.completetech.json:L23`](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/2b8c64c63277d620d342fd3735de656c84981119/examples/report_config.completetech.json#L23) (the address itself is not reproduced here)
- **Fix:** replace it with `example@example.com` in all 7 files, including `example.docx`, and make the default contact empty. → [details](areas/org-tooling-and-other-repos.md)

### 2. The org `SECURITY.md` linked from 9 public repositories does not exist
- **Docs say:** the shared navigation bar, e.g. [`.github/README.md:L8`](https://github.com/Pick-Your-AI/.github/blob/8c27065622dfdefe9ab284abd0951c21c225e4a7/README.md#L8), [`pick-your-ai-applications/README.md:L8`](https://github.com/Pick-Your-AI/pick-your-ai-applications/blob/96b3c6d8e504008eec63118183d0c169bba35171/README.md#L8)
- **Code shows:** `git ls-files` at [`.github@8c27065`](https://github.com/Pick-Your-AI/.github/tree/8c27065622dfdefe9ab284abd0951c21c225e4a7) lists no `SECURITY.md`.
- **Fix:** add an org `SECURITY.md` with a private reporting route. → [details](areas/org-tooling-and-other-repos.md)

### 3. The OpenAPI spec requires auth on every route, but the site's HTTP client sends none
- **Docs say:** [`pick-your-ai-website/contracts/v1/api/openapi.yaml:L7-L8`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/contracts/v1/api/openapi.yaml#L7-L8) describes only writes as authenticated.
- **Code shows:** global security at [`openapi.yaml:L11-L12`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/contracts/v1/api/openapi.yaml#L11-L12) and [`L303-L307`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/contracts/v1/api/openapi.yaml#L303-L307) applies to reads too. The site client sends no `Authorization` header.
- **Fix:** decide whether reads are public. Then either add `security: []` to the read operations or add auth to the client, and document the choice. → [details](areas/website-and-contract.md)

### 4. The `http`-mode setup docs and `.env.example` omit a required variable
- **Docs say:** [`pick-your-ai-website/CONTRIBUTING.md:L15`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/CONTRIBUTING.md#L15), [`docs/DEPLOYMENT_CONTRACT.md:L7-L11`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/docs/DEPLOYMENT_CONTRACT.md#L7-L11)
- **Code shows:** [`.env.example:L1-L4`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/.env.example#L1-L4) has no `VITE_CATALOG_SNAPSHOT`, and the config throws without it in `http` mode.
- **Fix:** add the variable (and the related pricebook and build-store variables) to `.env.example` and the deployment docs. → [details](areas/website-and-contract.md)

### 5. The Android progress ledger is a month behind the code
- **Docs say:** "54 of 441" criteria complete, in [`pick-your-ai-android/docs/delivery/README.md:L5-L8`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/docs/delivery/README.md#L5-L8) and [`criterion-evidence.json:L2-L3`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/docs/delivery/criterion-evidence.json#L2-L3). It was last updated for PR #663 on 2026-10-20.
- **Code shows:** work continued to PR #777 (2026-11-21).
- **Fix:** refresh the ledger, or label it with its as-of date and PR. → [details](areas/android.md)

### 6. The Android docs say the APK can't be installed, but omit the re-signing steps the repo already uses
- **Docs say:** [`pick-your-ai-android/docs/ANDROID_PREVIEW.md:L99`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/docs/ANDROID_PREVIEW.md#L99), [`L104-L106`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/docs/ANDROID_PREVIEW.md#L104-L106)
- **Code shows:** the emulator smoke script signs a throwaway copy with `keytool` and `apksigner` before installing it ([`docs/EMULATOR_SMOKE.md:L127-L129`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/docs/EMULATOR_SMOKE.md#L127-L129)).
- **Why it matters for CES:** the target API is 35, below Google Play's API 36 floor (see Medium below), so sideloading a re-signed debug build is the realistic way onto a demo phone.
- **Fix:** document a "sideload onto a demo device" procedure. → [details](areas/android.md)

## Medium findings

| # | Finding | Evidence | Report |
|---|---|---|---|
| M1 | The ledger skill's standalone scanner records prompt text by default; its docs say capture is off by default (privacy) | [`SKILL.md:L36`](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/2b8c64c63277d620d342fd3735de656c84981119/SKILL.md#L36) vs [`compile_ai_logs.py:L1291`](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/2b8c64c63277d620d342fd3735de656c84981119/scripts/compile_ai_logs.py#L1291) | [org](areas/org-tooling-and-other-repos.md) |
| M2 | The leaderboard's private collector cache can keep some emails (e.g. release taggers) that the policy excludes. Nothing with emails is published (privacy) | [`GOVERNANCE.md:L23`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/docs/GOVERNANCE.md#L23), [`evidence-contributor-rights.md:L19`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/docs/evidence-contributor-rights.md#L19) | [leaderboard](areas/leaderboard-and-sustainability.md) |
| M3 | Android targets API 35, below Google Play's API 36 floor; this is recorded only in the policy register | [`PLAY_POLICY_REGISTER.md:L34`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/docs/PLAY_POLICY_REGISTER.md#L34) | [android](areas/android.md) |
| M4 | The iOS "Pinned toolchain" runs the simulator smoke under Xcode 16.4; CI uses Xcode 26.3 | [`App/README.md:L395-L396`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/App/README.md#L395-L396), [`L407`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/App/README.md#L407) | [ios](areas/ios.md) |
| M5 | The iOS acceptance headline says 5 issues are closed; its own table marks 8 | [`docs/acceptance/README.md:L9`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/docs/acceptance/README.md#L9) vs [`L62`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/docs/acceptance/README.md#L62) | [ios](areas/ios.md) |
| M6 | The website's demo banner does not disappear in `http` mode, contrary to the docs | [`DATA_INTEGRATION.md:L58`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/docs/DATA_INTEGRATION.md#L58) vs [`layout.tsx:L243`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/components/layout.tsx#L243) | [website](areas/website-and-contract.md) |
| M7 | The fixture catalog has 65 items, not 64 | [`DATA_INTEGRATION.md:L76`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/docs/DATA_INTEGRATION.md#L76) | [website](areas/website-and-contract.md) |
| M8 | `/templates` and `/ascii-study` exist but are missing from both sitemaps | [`PRODUCT.md:L21-L33`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/docs/PRODUCT.md#L21-L33) vs [`routes.tsx:L17`](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/9d0558bb1be3c2633d94bebb3dcaf030e5957419/src/app/routes.tsx#L17) | [website](areas/website-and-contract.md) |
| M9 | Research docs describe existing `verified` provenance entries; all 421 entries are `unverified` | [`catalog-data-sources.md:L32`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/research/T0-configuration/catalog-data-sources.md#L32), [`RESEARCH_WORKFLOW.md:L26`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/docs/RESEARCH_WORKFLOW.md#L26) | [research](areas/research-and-pipeline.md) |
| M10 | The publication-eligibility inventory covers 66 of today's 124 catalog proposals | [`PUBLICATION_ELIGIBILITY_HANDOFF.md:L3`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/docs/PUBLICATION_ELIGIBILITY_HANDOFF.md#L3) | [research](areas/research-and-pipeline.md) |
| M11 | Workstreams marked research-complete have component kinds with no catalog records (10 of 29 kinds are empty) | [`T3 README.md:L3`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/research/T3-knowledge-retrieval/README.md#L3), [`T5 README.md:L3-L4`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/research/T5-training-fine-tuning/README.md#L3-L4) | [research](areas/research-and-pipeline.md) |
| M12 | The applications docs say research has not started; the data has one record and two categories in progress | [`pick-your-ai-applications/README.md:L29`](https://github.com/Pick-Your-AI/pick-your-ai-applications/blob/96b3c6d8e504008eec63118183d0c169bba35171/README.md#L29) | [org](areas/org-tooling-and-other-repos.md) |
| M13 | Org routing and governance files predate 10 of the 24 repositories | [`.github/AGENTS.md:L9`](https://github.com/Pick-Your-AI/.github/blob/8c27065622dfdefe9ab284abd0951c21c225e4a7/AGENTS.md#L9), [`docs/NAMING.md:L32`](https://github.com/Pick-Your-AI/.github/blob/8c27065622dfdefe9ab284abd0951c21c225e4a7/docs/NAMING.md#L32) | [org](areas/org-tooling-and-other-repos.md) |
| M14 | A ledger skill workflow uses a third-party action, which the org rules do not allow | [`.github/CONTRIBUTING.md:L68`](https://github.com/Pick-Your-AI/.github/blob/8c27065622dfdefe9ab284abd0951c21c225e4a7/CONTRIBUTING.md#L68) vs [`muse-integration.yml:L46`](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/2b8c64c63277d620d342fd3735de656c84981119/.github/workflows/muse-integration.yml#L46) | [org](areas/org-tooling-and-other-repos.md) |

## Low findings

The 30 Low findings are listed with evidence in each area report. They include:
- **Old repository name:** links and two live site links still use `Pick-Your-AI/pickyour.ai`.
- **Inconsistent branch-naming rules** across README, AGENTS and CONTRIBUTING.
- **Website limits:** the compare limit is 3, not 4.
- **Pipeline status:** the test count is stale, and the README claims builder compatibility that no code implements yet.
- **Unbuilt metrics:** 7 of the 98 leaderboard metrics have no code.
- **Sustainability:** the IP register still says the repo has no license, and the dashboard counts are behind the data.
- **Public scaffold READMEs** link issues in a private repository.
- **The org profile** shows 6 of 24 repositories.
- **Hardware:** the README points to the wrong folder for its 16 NVIDIA records.
- **Papers:** the README still describes a merged foundation PR as open.

## What matches

The checks confirmed these. The evidence is in each area report's "Confirmed matches" section.
- **The v1 contract is byte-identical everywhere it is copied:** 46 files in the website and 15 schema files in Android match research `contracts/v1`, and the iOS bundle's 11 schema files match too. All copies are version 1.0.0, with 29 component kinds, 45 rules and 59 edges.
- **Synthetic data only.** The website's default build, the Android app and the iOS app make no live data calls. Android requests no network permission and has no HTTP client.
- **Android tooling matches its docs:** JDK 21, Gradle 8.11.1, Kotlin 2.1.20, AGP 8.9.2, min SDK 26 and target 35. Every documented script and Gradle task exists.
- **Research data counts match the docs:** 124 component proposals (T1 12, T2 33, T3 5, T4 35, T5 4, T6 35), 3 pricebooks with 14 rates, and 421 provenance entries, all `unverified`. Every documented validation command runs in CI.
- **Sustainability:** the funding pipeline has 50 records (32 Discovered, 18 Verified), and docs and data agree. No code, template or data claims the nonprofit exists or that donations are tax-deductible.
- **The leaderboard's published output excludes email addresses.**

## Method and limits

- **One snapshot.** Each repository was shallow-cloned at the commit listed below on 2026-12-04 and read statically. No code, build, test or CI job was run, so runtime behavior is inferred from source.
- **Verified citations.** Every citation was re-opened at the audited commit by a script. All 395 links resolve to an existing file and line range at the pinned commit. All 265 quoted lines in the area reports match the text at those lines.
- **Recounted numbers.** Numbers were recounted from the files, and each area report says how. Numbers that could not be recounted are marked "from docs, not recounted".
- **Limits of a shallow clone.** It cannot show PR history, live CI runs or GitHub settings (for example, which repositories have Discussions enabled). Those are not assessed here.
- **Private repositories.** The two private repositories (`internal-discussion`, `meeting-transcriptions-pipeline`) were counted but are not quoted or linked.
- **Scope.** This report covers repository docs vs. repository code only. It does not review the Knowledge Hub's own summary pages.

### Audited commits

| Repository | Audited commit |
|---|---|
| [.github](https://github.com/Pick-Your-AI/.github) | [`8c27065`](https://github.com/Pick-Your-AI/.github/tree/8c27065622dfdefe9ab284abd0951c21c225e4a7) |
| [ai-usage-ledger-skill](https://github.com/Pick-Your-AI/ai-usage-ledger-skill) | [`2b8c64c`](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/tree/2b8c64c63277d620d342fd3735de656c84981119) |
| [Knowledge-Base](https://github.com/Pick-Your-AI/Knowledge-Base) | [`1bf7e33`](https://github.com/Pick-Your-AI/Knowledge-Base/tree/1bf7e33a5cca0ca1eaf149c8e959351dbe5430b1) |
| [pick-your-ai-android](https://github.com/Pick-Your-AI/pick-your-ai-android) | [`341da99`](https://github.com/Pick-Your-AI/pick-your-ai-android/tree/341da99db84a2cc86c959698c4bcf826dafa08cf) |
| [pick-your-ai-apple](https://github.com/Pick-Your-AI/pick-your-ai-apple) | [`26e24e6`](https://github.com/Pick-Your-AI/pick-your-ai-apple/tree/26e24e6a7a9510011b981ca117bae57c74420e00) |
| [pick-your-ai-applications](https://github.com/Pick-Your-AI/pick-your-ai-applications) | [`96b3c6d`](https://github.com/Pick-Your-AI/pick-your-ai-applications/tree/96b3c6d8e504008eec63118183d0c169bba35171) |
| [pick-your-ai-catalog-pipeline](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline) | [`a568ef2`](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/tree/a568ef2ebe4035175c51f2fee521a630981cc39a) |
| [pick-your-ai-cloud-agents](https://github.com/Pick-Your-AI/pick-your-ai-cloud-agents) | [`093f4be`](https://github.com/Pick-Your-AI/pick-your-ai-cloud-agents/tree/093f4be2a1d011bb1b6ce5d32d6342b9b729fc75) |
| [pick-your-ai-data-quality](https://github.com/Pick-Your-AI/pick-your-ai-data-quality) | [`7e27570`](https://github.com/Pick-Your-AI/pick-your-ai-data-quality/tree/7e2757091c9d45458c85c88a7e7ac7cdaf97635a) |
| [pick-your-ai-datasets](https://github.com/Pick-Your-AI/pick-your-ai-datasets) | [`7b4622c`](https://github.com/Pick-Your-AI/pick-your-ai-datasets/tree/7b4622c874113367c0c4f4acbdd557ed44414c50) |
| [pick-your-ai-education](https://github.com/Pick-Your-AI/pick-your-ai-education) | [`47128f9`](https://github.com/Pick-Your-AI/pick-your-ai-education/tree/47128f9e2a27d503c36021995e32ca7e5a8a4c58) |
| [pick-your-ai-hardware](https://github.com/Pick-Your-AI/pick-your-ai-hardware) | [`3410ba0`](https://github.com/Pick-Your-AI/pick-your-ai-hardware/tree/3410ba0251c6bc75d8f26b48d661ed32582be529) |
| [pick-your-ai-leaderboard](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard) | [`8a6ede0`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/tree/8a6ede022da721d6d7432df2c8de7d2769fb5cb1) |
| [pick-your-ai-market](https://github.com/Pick-Your-AI/pick-your-ai-market) | [`733f6d9`](https://github.com/Pick-Your-AI/pick-your-ai-market/tree/733f6d9875aea0765fdbdbf1f343920d03623c68) |
| [pick-your-ai-marketing](https://github.com/Pick-Your-AI/pick-your-ai-marketing) | [`dcb4fb7`](https://github.com/Pick-Your-AI/pick-your-ai-marketing/tree/dcb4fb7e389808d7880ef1e3134eb623537c5616) |
| [pick-your-ai-papers](https://github.com/Pick-Your-AI/pick-your-ai-papers) | [`12a9948`](https://github.com/Pick-Your-AI/pick-your-ai-papers/tree/12a9948799ed73e6efe468418e9d339dc5a1ff14) |
| [pick-your-ai-research](https://github.com/Pick-Your-AI/pick-your-ai-research) | [`0160812`](https://github.com/Pick-Your-AI/pick-your-ai-research/tree/01608126652bd67bafd61763039a2e2d9ffaf8e1) |
| [pick-your-ai-schema](https://github.com/Pick-Your-AI/pick-your-ai-schema) | [`3a467a7`](https://github.com/Pick-Your-AI/pick-your-ai-schema/tree/3a467a7bd3f3f3d73ae85769ee221be225948cba) |
| [pick-your-ai-sustainability](https://github.com/Pick-Your-AI/pick-your-ai-sustainability) | [`e65b319`](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/tree/e65b31956ee98b31e453299438ea9412caa9f615) |
| [pick-your-ai-voice-builder](https://github.com/Pick-Your-AI/pick-your-ai-voice-builder) | [`cf95da3`](https://github.com/Pick-Your-AI/pick-your-ai-voice-builder/tree/cf95da3a007415989d7b8621550aeef0ad2f60b7) |
| [pick-your-ai-volunteers](https://github.com/Pick-Your-AI/pick-your-ai-volunteers) | [`cddd346`](https://github.com/Pick-Your-AI/pick-your-ai-volunteers/tree/cddd346f447386ee452241c16c9a3079c3d64d5e) |
| [pick-your-ai-website](https://github.com/Pick-Your-AI/pick-your-ai-website) | [`9d0558b`](https://github.com/Pick-Your-AI/pick-your-ai-website/tree/9d0558bb1be3c2633d94bebb3dcaf030e5957419) |

The private `internal-discussion` and `meeting-transcriptions-pipeline` repositories were also cloned and counted, but are not linked.
