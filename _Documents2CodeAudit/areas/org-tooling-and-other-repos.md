# Docs-to-code audit: Org tooling and other repositories

Audit date: 2026-12-04. Audience: the Pick Your AI project team (written so it can be shared publicly).

## Summary

This report covers the organization profile and tooling repository (`.github`), the `ai-usage-ledger-skill` repository, the applications, datasets and papers catalogs, and the new scaffold repositories. Two problems are High. First, a real person's work email address is committed in 7 files of `ai-usage-ledger-skill`, whose README describes the examples as synthetic. Second, the organization `SECURITY.md` that 9 public repositories link to from their nav bar does not exist, so security reporters following that link reach a missing page. The Medium findings are a privacy default in the ledger scanner, applications docs that still say no research has started, org routing and governance files that predate the newer repositories, and a third-party GitHub Action that the org's contribution rules do not allow. The Low findings are stale README details and links. The org automation is small and mostly read-only, and nothing in these repositories claims nonprofit status or tax-deductible giving.

Findings: 2 High, 4 Medium, 6 Low.

## Scope

| Repository | Audited commit |
| --- | --- |
| .github (org profile and tooling) | [`8c27065622dfdefe9ab284abd0951c21c225e4a7`](https://github.com/Pick-Your-AI/.github/tree/8c27065622dfdefe9ab284abd0951c21c225e4a7) |
| ai-usage-ledger-skill | [`2b8c64c63277d620d342fd3735de656c84981119`](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/tree/2b8c64c63277d620d342fd3735de656c84981119) |
| pick-your-ai-applications | [`96b3c6d8e504008eec63118183d0c169bba35171`](https://github.com/Pick-Your-AI/pick-your-ai-applications/tree/96b3c6d8e504008eec63118183d0c169bba35171) |
| pick-your-ai-datasets | [`7b4622c874113367c0c4f4acbdd557ed44414c50`](https://github.com/Pick-Your-AI/pick-your-ai-datasets/tree/7b4622c874113367c0c4f4acbdd557ed44414c50) |
| pick-your-ai-papers | [`12a9948799ed73e6efe468418e9d339dc5a1ff14`](https://github.com/Pick-Your-AI/pick-your-ai-papers/tree/12a9948799ed73e6efe468418e9d339dc5a1ff14) |
| pick-your-ai-research (cross-reference only) | [`01608126652bd67bafd61763039a2e2d9ffaf8e1`](https://github.com/Pick-Your-AI/pick-your-ai-research/tree/01608126652bd67bafd61763039a2e2d9ffaf8e1) |
| pick-your-ai-schema | [`3a467a7bd3f3f3d73ae85769ee221be225948cba`](https://github.com/Pick-Your-AI/pick-your-ai-schema/tree/3a467a7bd3f3f3d73ae85769ee221be225948cba) |
| pick-your-ai-hardware | [`3410ba0251c6bc75d8f26b48d661ed32582be529`](https://github.com/Pick-Your-AI/pick-your-ai-hardware/tree/3410ba0251c6bc75d8f26b48d661ed32582be529) |
| pick-your-ai-data-quality | [`7e2757091c9d45458c85c88a7e7ac7cdaf97635a`](https://github.com/Pick-Your-AI/pick-your-ai-data-quality/tree/7e2757091c9d45458c85c88a7e7ac7cdaf97635a) |
| pick-your-ai-voice-builder | [`cf95da3a007415989d7b8621550aeef0ad2f60b7`](https://github.com/Pick-Your-AI/pick-your-ai-voice-builder/tree/cf95da3a007415989d7b8621550aeef0ad2f60b7) |
| pick-your-ai-marketing | [`dcb4fb7e389808d7880ef1e3134eb623537c5616`](https://github.com/Pick-Your-AI/pick-your-ai-marketing/tree/dcb4fb7e389808d7880ef1e3134eb623537c5616) |
| pick-your-ai-volunteers | [`cddd346f447386ee452241c16c9a3079c3d64d5e`](https://github.com/Pick-Your-AI/pick-your-ai-volunteers/tree/cddd346f447386ee452241c16c9a3079c3d64d5e) |
| pick-your-ai-education | [`47128f9e2a27d503c36021995e32ca7e5a8a4c58`](https://github.com/Pick-Your-AI/pick-your-ai-education/tree/47128f9e2a27d503c36021995e32ca7e5a8a4c58) |
| pick-your-ai-market | [`733f6d9875aea0765fdbdbf1f343920d03623c68`](https://github.com/Pick-Your-AI/pick-your-ai-market/tree/733f6d9875aea0765fdbdbf1f343920d03623c68) |
| pick-your-ai-cloud-agents | [`093f4be2a1d011bb1b6ce5d32d6342b9b729fc75`](https://github.com/Pick-Your-AI/pick-your-ai-cloud-agents/tree/093f4be2a1d011bb1b6ce5d32d6342b9b729fc75) |
| pick-your-ai-android (nav-bar link only) | [`341da99db84a2cc86c959698c4bcf826dafa08cf`](https://github.com/Pick-Your-AI/pick-your-ai-android/tree/341da99db84a2cc86c959698c4bcf826dafa08cf) |
| pick-your-ai-apple (nav-bar link only) | [`26e24e6a7a9510011b981ca117bae57c74420e00`](https://github.com/Pick-Your-AI/pick-your-ai-apple/tree/26e24e6a7a9510011b981ca117bae57c74420e00) |
| pick-your-ai-sustainability (nav-bar link only) | [`e65b31956ee98b31e453299438ea9412caa9f615`](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/tree/e65b31956ee98b31e453299438ea9412caa9f615) |
| Knowledge-Base (nav-bar link only) | [`1bf7e33a5cca0ca1eaf149c8e959351dbe5430b1`](https://github.com/Pick-Your-AI/Knowledge-Base/tree/1bf7e33a5cca0ca1eaf149c8e959351dbe5430b1) |

The private `internal-discussion` and `meeting-transcriptions-pipeline` repositories were counted but are not quoted or linked. Every link below is a permalink pinned to the audited commit. The line numbers are shown in the link text, and the quoted text after each link is copied from that line in the clone.

## Findings

### High

#### 1. A real person's work email address is committed in 7 files of the ledger skill (High, privacy)

**Docs say**
- [`ai-usage-ledger-skill/README.md:L110`](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/2b8c64c63277d620d342fd3735de656c84981119/README.md#L110): "The committed examples are synthetic."

**Code shows** (recount: a byte search of every tracked file plus the XML parts inside `.docx`, `.xlsx` and `.pptx` archives; the same address is in 6 text files and 1 Word document)
- [`ai-usage-ledger-skill/scripts/render_pdf.py:L23`](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/2b8c64c63277d620d342fd3735de656c84981119/scripts/render_pdf.py#L23) (line contains a real person's work email address; not reproduced). Here it is the hard-coded default `contact` value in the PDF branding.
- [`ai-usage-ledger-skill/examples/report_config.completetech.json:L23`](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/2b8c64c63277d620d342fd3735de656c84981119/examples/report_config.completetech.json#L23) (line contains a real person's work email address; not reproduced)
- [`ai-usage-ledger-skill/examples/config.example.json:L14`](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/2b8c64c63277d620d342fd3735de656c84981119/examples/config.example.json#L14) (line contains a real person's work email address; not reproduced)
- [`ai-usage-ledger-skill/assets/examples/example-executive-summary.md:L3`](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/2b8c64c63277d620d342fd3735de656c84981119/assets/examples/example-executive-summary.md#L3) (line contains a real person's work email address; not reproduced)
- [`ai-usage-ledger-skill/assets/examples/example.html:L105`](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/2b8c64c63277d620d342fd3735de656c84981119/assets/examples/example.html#L105) (line contains a real person's work email address; not reproduced)
- [`ai-usage-ledger-skill/assets/examples/example-study.html:L54`](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/2b8c64c63277d620d342fd3735de656c84981119/assets/examples/example-study.html#L54) (line contains a real person's work email address; not reproduced)
- [`ai-usage-ledger-skill/assets/examples/example.docx`](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/2b8c64c63277d620d342fd3735de656c84981119/assets/examples/example.docx) (binary Word file; the address is inside `word/document.xml`, so there is no line number)

**Why it matters:** The repository is public and says its examples are synthetic. A real address in the default config and script will also be copied into every PDF that users generate without changing the setting.

**Suggested fix:** Replace the address with a reserved example domain in all 7 files (the `.docx` needs to be regenerated), make the PDF contact default empty, and add a check that rejects non-example email domains. Ask the address owner whether history should be rewritten.

#### 2. The org SECURITY.md that 9 public repositories link to does not exist (High)

**Docs say** (each nav bar links `[Security](https://github.com/Pick-Your-AI/.github/blob/main/SECURITY.md)`)
- [`.github/README.md:L8`](https://github.com/Pick-Your-AI/.github/blob/8c27065622dfdefe9ab284abd0951c21c225e4a7/README.md#L8): `[Security](https://github.com/Pick-Your-AI/.github/blob/main/SECURITY.md)`
- [`pick-your-ai-applications/README.md:L8`](https://github.com/Pick-Your-AI/pick-your-ai-applications/blob/96b3c6d8e504008eec63118183d0c169bba35171/README.md#L8): `[Security](https://github.com/Pick-Your-AI/.github/blob/main/SECURITY.md)`
- [`pick-your-ai-market/README.md:L8`](https://github.com/Pick-Your-AI/pick-your-ai-market/blob/733f6d9875aea0765fdbdbf1f343920d03623c68/README.md#L8): `[Security](https://github.com/Pick-Your-AI/.github/blob/main/SECURITY.md)`
- [`pick-your-ai-cloud-agents/README.md:L8`](https://github.com/Pick-Your-AI/pick-your-ai-cloud-agents/blob/093f4be2a1d011bb1b6ce5d32d6342b9b729fc75/README.md#L8): `[Security](https://github.com/Pick-Your-AI/.github/blob/main/SECURITY.md)`
- [`pick-your-ai-education/README.md:L8`](https://github.com/Pick-Your-AI/pick-your-ai-education/blob/47128f9e2a27d503c36021995e32ca7e5a8a4c58/README.md#L8): `[Security](https://github.com/Pick-Your-AI/.github/blob/main/SECURITY.md)`
- [`pick-your-ai-sustainability/README.md:L8`](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/e65b31956ee98b31e453299438ea9412caa9f615/README.md#L8): `[Security](https://github.com/Pick-Your-AI/.github/blob/main/SECURITY.md)`
- [`pick-your-ai-android/README.md:L8`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/README.md#L8): `[Security](https://github.com/Pick-Your-AI/.github/blob/main/SECURITY.md)`
- [`pick-your-ai-apple/README.md:L8`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/README.md#L8): `[Security](https://github.com/Pick-Your-AI/.github/blob/main/SECURITY.md)`
- [`Knowledge-Base/README.md:L8`](https://github.com/Pick-Your-AI/Knowledge-Base/blob/1bf7e33a5cca0ca1eaf149c8e959351dbe5430b1/README.md#L8): `[Security](https://github.com/Pick-Your-AI/.github/blob/main/SECURITY.md)`
- The org profile also tells people to use a repository's security policy: [`.github/profile/README.md:L59`](https://github.com/Pick-Your-AI/.github/blob/8c27065622dfdefe9ab284abd0951c21c225e4a7/profile/README.md#L59): "Report security concerns privately through the affected repository's security policy"

**Code shows**
- At the audited commit ([`8c27065622dfdefe9ab284abd0951c21c225e4a7`](https://github.com/Pick-Your-AI/.github/tree/8c27065622dfdefe9ab284abd0951c21c225e4a7)), `git ls-files` lists no `SECURITY.md` in the root, in `.github/` or in [`.github/docs/`](https://github.com/Pick-Your-AI/.github/tree/8c27065622dfdefe9ab284abd0951c21c225e4a7/docs), which are the three places GitHub looks for an org-wide default.
- Recount (`grep` of every clone's README for a `[Security](` link): 10 repositories link to the org file, the 9 public ones above plus one private repository. Only 7 repositories have their own `SECURITY.md`: applications, catalog-pipeline, datasets, leaderboard, papers, research and website. Papers, research and website link to their own file. Applications has its own file but its nav bar points to the missing org file.

**Why it matters:** Someone who wants to report a vulnerability privately in one of these repositories, or in the org, gets a missing page and no instructions.

**Suggested fix:** Add `SECURITY.md` to the root of the `.github` repository (GitHub also uses it as the default for repositories without their own), or point the nav bars to an existing policy such as research's.

### Medium

#### 3. The standalone scanner records prompt text by default, while the docs say prompt capture is off by default (Medium, privacy)

**Docs say**
- [`ai-usage-ledger-skill/SKILL.md:L36`](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/2b8c64c63277d620d342fd3735de656c84981119/SKILL.md#L36): "| Opt-in: prompt text | `prompts.capture` (default off)."
- [`ai-usage-ledger-skill/SKILL.md:L185`](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/2b8c64c63277d620d342fd3735de656c84981119/SKILL.md#L185): "Off, the scanners run with `--no-prompts`"

**Code shows**
- [`ai-usage-ledger-skill/scripts/compile_ai_logs.py:L1291`](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/2b8c64c63277d620d342fd3735de656c84981119/scripts/compile_ai_logs.py#L1291): "capture = not getattr(a, "no_prompts", False)"
- [`ai-usage-ledger-skill/scripts/compile_ai_logs.py:L1944`](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/2b8c64c63277d620d342fd3735de656c84981119/scripts/compile_ai_logs.py#L1944): "s.add_argument("--no-prompts", action="store_true", help="do not record prompt text". Run directly, `compile_ai_logs.py scan` captures prompts unless this flag is given. The pipeline wrapper passes the flag when the setting is off, so the documented default holds only when the scanner is run through the wrapper.

**Why it matters:** A user or agent who runs the scanner directly, as `scan` is a public subcommand, gets their prompt text written to `prompts.<host>.jsonl` without opting in.

**Suggested fix:** Make `--prompts` an explicit opt-in flag on the scanner itself (default off), or document in SKILL.md that direct scanner runs capture prompts.

#### 4. The applications docs say research has not started, but the data has a record and two categories in progress (Medium)

**Docs say**
- [`pick-your-ai-applications/README.md:L29`](https://github.com/Pick-Your-AI/pick-your-ai-applications/blob/96b3c6d8e504008eec63118183d0c169bba35171/README.md#L29): "Product research has not started."
- [`pick-your-ai-applications/data/applications/README.md:L3`](https://github.com/Pick-Your-AI/pick-your-ai-applications/blob/96b3c6d8e504008eec63118183d0c169bba35171/data/applications/README.md#L3): "No real application records have been added."
- [`pick-your-ai-applications/research/notes/README.md:L3`](https://github.com/Pick-Your-AI/pick-your-ai-applications/blob/96b3c6d8e504008eec63118183d0c169bba35171/research/notes/README.md#L3): "No product research has been performed as part of repository initialization."
- [`pick-your-ai-applications/docs/TAXONOMY_AND_COVERAGE.md:L104`](https://github.com/Pick-Your-AI/pick-your-ai-applications/blob/96b3c6d8e504008eec63118183d0c169bba35171/docs/TAXONOMY_AND_COVERAGE.md#L104): "The initial ledger has **48 `not_started` category rows**."

**Code shows**
- [`pick-your-ai-applications/data/applications/immaculate-sdk-agent-builder.json:L561`](https://github.com/Pick-Your-AI/pick-your-ai-applications/blob/96b3c6d8e504008eec63118183d0c169bba35171/data/applications/immaculate-sdk-agent-builder.json#L561): ""state": "notes"". Recount with Python: 1 record with 12 claims, all `review.status: pending`. Two candidate files are in [`pick-your-ai-applications/research/candidates/`](https://github.com/Pick-Your-AI/pick-your-ai-applications/tree/96b3c6d8e504008eec63118183d0c169bba35171/research/candidates).
- [`pick-your-ai-applications/coverage/ledger.json:L408-L411`](https://github.com/Pick-Your-AI/pick-your-ai-applications/blob/96b3c6d8e504008eec63118183d0c169bba35171/coverage/ledger.json#L408-L411): ""category_id": "APP-C09",…"research_status": "in_progress"," and [`pick-your-ai-applications/coverage/ledger.json:L658-L661`](https://github.com/Pick-Your-AI/pick-your-ai-applications/blob/96b3c6d8e504008eec63118183d0c169bba35171/coverage/ledger.json#L658-L661): ""category_id": "APP-C14",…"research_status": "in_progress",". Recount: 48 rows, 46 `not_started` and 2 `in_progress`, each with 1 deduplicated product and 0 reviewed or published (snapshot 2026-12-01).

**Why it matters:** New contributors read the README first, and it tells them no research exists. The repository's first record (PR #179) is not visible from the docs.

**Suggested fix:** Update the four statements to "research started: 1 notes-state record; APP-C09 and APP-C14 in progress; nothing reviewed or published".

#### 5. Org routing and governance files predate 10 of the 24 repositories (Medium)

**Docs say**
- [`.github/AGENTS.md:L9`](https://github.com/Pick-Your-AI/.github/blob/8c27065622dfdefe9ab284abd0951c21c225e4a7/AGENTS.md#L9): "Education requires owner bootstrap before any branch is pushed."
- [`.github/CONTRIBUTING.md:L74`](https://github.com/Pick-Your-AI/.github/blob/8c27065622dfdefe9ab284abd0951c21c225e4a7/CONTRIBUTING.md#L74): "including Market, Cloud Agents and unbootstrapped Education."
- [`.github/docs/NAMING.md:L32`](https://github.com/Pick-Your-AI/.github/blob/8c27065622dfdefe9ab284abd0951c21c225e4a7/docs/NAMING.md#L32): "Hardware & Infrastructure is a specialist area sharing the research repository and Project #1; no separate Project or repository is implied."
- [`.github/docs/governance/DECISIONS.md:L52`](https://github.com/Pick-Your-AI/.github/blob/8c27065622dfdefe9ab284abd0951c21c225e4a7/docs/governance/DECISIONS.md#L52): "Knowledge-Base and Volunteers were not in the earlier routing collection and have no selected mapping in this policy"
- [`.github/docs/directory/README.md:L3`](https://github.com/Pick-Your-AI/.github/blob/8c27065622dfdefe9ab284abd0951c21c225e4a7/docs/directory/README.md#L3): "Content unchanged since: 2026-10-30T03:21:19Z."

**Code shows**
- [`.github/governance/escalation-policy.json:L9`](https://github.com/Pick-Your-AI/.github/blob/8c27065622dfdefe9ab284abd0951c21c225e4a7/governance/escalation-policy.json#L9): ""repositories": [" lists 14 repositories (recount with Python: 14 `full_name` entries). It has no entry for schema, hardware, data-quality, voice-builder, marketing, volunteers, Knowledge-Base, ai-usage-ledger-skill or meeting-transcriptions-pipeline, plus one private repository whose exception the AGENTS file deliberately keeps private. That makes 10 of the 24 repositories cloned for this audit.
- [`.github/governance/escalation-policy.json:L435-L438`](https://github.com/Pick-Your-AI/.github/blob/8c27065622dfdefe9ab284abd0951c21c225e4a7/governance/escalation-policy.json#L435-L438): ""full_name": "Pick-Your-AI/pick-your-ai-education",…"reason": "Empty repository; owner bootstrap is required before entrypoint publication."," Yet education now has 9 tracked files, including a README and LICENSE: [`pick-your-ai-education/LICENSE:L1`](https://github.com/Pick-Your-AI/pick-your-ai-education/blob/47128f9e2a27d503c36021995e32ca7e5a8a4c58/LICENSE#L1): "MIT License"
- For any unmapped repository the router stops: [`.github/governance/router.py:L868-L869`](https://github.com/Pick-Your-AI/.github/blob/8c27065622dfdefe9ab284abd0951c21c225e4a7/governance/router.py#L868-L869): "if not matches:…raise RoutingError("Repository has no governed mapping")"
- A separate hardware repository now exists: [`pick-your-ai-hardware/README.md:L10`](https://github.com/Pick-Your-AI/pick-your-ai-hardware/blob/3410ba0251c6bc75d8f26b48d661ed32582be529/README.md#L10): "**Here:** hardware records and research"

**Why it matters:** Escalation and routing for 10 repositories is undefined, and DECISIONS names only 2 of them. Education is still treated as empty.

**Suggested fix:** Add policy entries (or explicit "unmapped by decision" entries) for the 9 public repositories, clear the Education exception, update NAMING.md's Hardware sentence, and regenerate the routing directory.

#### 6. A ledger skill workflow uses a third-party action, which the org rules do not allow (Medium)

**Docs say**
- [`.github/CONTRIBUTING.md:L68`](https://github.com/Pick-Your-AI/.github/blob/8c27065622dfdefe9ab284abd0951c21c225e4a7/CONTRIBUTING.md#L68): "Workflows can use only GitHub-owned actions (`actions/*`)."

**Code shows**
- [`ai-usage-ledger-skill/.github/workflows/muse-integration.yml:L46`](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/2b8c64c63277d620d342fd3735de656c84981119/.github/workflows/muse-integration.yml#L46): `- uses: pnpm/action-setup`. Recount: `grep 'uses:'` over all 9 workflow files finds this as the only non-`actions/*` action.

**Why it matters:** Either the org setting blocks this workflow (so its CI silently does not run), or the setting is not enforced as documented. A static read cannot tell which.

**Suggested fix:** Check the org's Actions "allowed actions" setting. Then either replace the step with `corepack enable` (no third-party action) or document an approved exception pinned to a commit SHA.

### Low

#### 7. Public scaffold READMEs link to issues in a private repository (Low, privacy-adjacent)

**Docs say**
- [`pick-your-ai-schema/README.md:L15`](https://github.com/Pick-Your-AI/pick-your-ai-schema/blob/3a467a7bd3f3f3d73ae85769ee221be225948cba/README.md#L15): `Tracked in internal-discussion: [#19 Data schema and database](https://github.com/Pick-Your-AI/internal-discussion/issues/19)`
- [`pick-your-ai-voice-builder/README.md:L13`](https://github.com/Pick-Your-AI/pick-your-ai-voice-builder/blob/cf95da3a007415989d7b8621550aeef0ad2f60b7/README.md#L13): `[internal-discussion#44](https://github.com/Pick-Your-AI/internal-discussion/issues/44)`
- [`pick-your-ai-hardware/README.md:L15`](https://github.com/Pick-Your-AI/pick-your-ai-hardware/blob/3410ba0251c6bc75d8f26b48d661ed32582be529/README.md#L15): "Tracked in internal-discussion:" and [`pick-your-ai-data-quality/README.md:L15`](https://github.com/Pick-Your-AI/pick-your-ai-data-quality/blob/7e2757091c9d45458c85c88a7e7ac7cdaf97635a/README.md#L15): "Tracked in internal-discussion:" (issue numbers without links)

**Code shows**
- `internal-discussion` is a private repository (its showcase metadata says `"visibility": "private"`; not linked here). Public readers following these links get a 404.

**Why it matters:** The "open work" in these scaffolds cannot be seen by the volunteers the READMEs are written for.

**Suggested fix:** Move the open-work issues into each public repository, or summarize them in the README without links to the private repository.

#### 8. Early-contributor intake stops automatically 30 days after the start date, and the docs do not say so (Low)

**Docs say**
- [`.github/CONTRIBUTING.md:L10`](https://github.com/Pick-Your-AI/.github/blob/8c27065622dfdefe9ab284abd0951c21c225e4a7/CONTRIBUTING.md#L10): "| Early contributor | Members of the `early-contributors` team | Write access to `pick-your-ai-research`, `pick-your-ai-website`, `pick-your-ai-leaderboard`, `pick-your-ai-android` and `pick-your-ai-apple`". No time limit is mentioned (text search for "30 days", "window").

**Code shows**
- [`.github/.github/workflows/early-contributors.yml:L50-L51`](https://github.com/Pick-Your-AI/.github/blob/8c27065622dfdefe9ab284abd0951c21c225e4a7/.github/workflows/early-contributors.yml#L50-L51): "WINDOW_DAYS: 30…PROJECT_START: ${{ vars.PROJECT_START }}"
- [`.github/.github/workflows/early-contributors.yml:L71-L75`](https://github.com/Pick-Your-AI/.github/blob/8c27065622dfdefe9ab284abd0951c21c225e4a7/.github/workflows/early-contributors.yml#L71-L75): "start="$PROJECT_START"…start=$(gh api "orgs/$ORG" --jq '.created_at' | cut -c1-10)…cutoff=$(date -u -d "$start + $WINDOW_DAYS days" +%Y-%m-%d)"
- [`.github/.github/workflows/early-contributors.yml:L79-L81`](https://github.com/Pick-Your-AI/.github/blob/8c27065622dfdefe9ab284abd0951c21c225e4a7/.github/workflows/early-contributors.yml#L79-L81): ""$today" > "$cutoff"…echo "The Early Contributors window closed on $cutoff. Nothing to do.""

**Why it matters:** New contributors may expect to be added to the team after a merged PR. If the org started in mid-October, the window has probably already closed (the start date is not in the files, so this is not confirmed).

**Suggested fix:** State the 30-day window and its end date in CONTRIBUTING.md, or retire the workflow and describe how the team is joined now.

#### 9. The org profile shows 6 of 24 repositories and 7 of 13 Projects (Low)

**Docs say**
- Repository cards (6): [`.github/profile/README.md:L92`](https://github.com/Pick-Your-AI/.github/blob/8c27065622dfdefe9ab284abd0951c21c225e4a7/profile/README.md#L92): "pick-your-ai-website" through [`.github/profile/README.md:L119`](https://github.com/Pick-Your-AI/.github/blob/8c27065622dfdefe9ab284abd0951c21c225e4a7/profile/README.md#L119): "https://github.com/Pick-Your-AI/.github"
- Project badges (7, Projects 1 to 7): [`.github/profile/README.md:L133`](https://github.com/Pick-Your-AI/.github/blob/8c27065622dfdefe9ab284abd0951c21c225e4a7/profile/README.md#L133): "projects/1" through [`.github/profile/README.md:L141`](https://github.com/Pick-Your-AI/.github/blob/8c27065622dfdefe9ab284abd0951c21c225e4a7/profile/README.md#L141): "projects/7"

**Code shows**
- [`.github/docs/NAMING.md:L18-L30`](https://github.com/Pick-Your-AI/.github/blob/8c27065622dfdefe9ab284abd0951c21c225e4a7/docs/NAMING.md#L18-L30): "projects/1…projects/13" lists 13 Projects (recount: 13 table rows). 24 repositories were cloned for this audit.
- The 6 cards match the assets: [`.github/README.md:L62`](https://github.com/Pick-Your-AI/.github/blob/8c27065622dfdefe9ab284abd0951c21c225e4a7/README.md#L62): "six repository social-preview cards" (recount: 6 PNG and 6 WebP files in `assets/repo-cards/`).

**Why it matters:** Visitors to the org page do not see the catalog, sustainability, education or volunteer repositories, where newcomers could help.

**Suggested fix:** Add a compact "All repositories" list or one card per area, and badges for Projects 8 to 13.

#### 10. The hardware README points to the wrong folder for the 16 NVIDIA records (Low)

**Docs say**
- [`pick-your-ai-hardware/README.md:L24`](https://github.com/Pick-Your-AI/pick-your-ai-hardware/blob/3410ba0251c6bc75d8f26b48d661ed32582be529/README.md#L24): "Existing hardware research: research `research/T2-infrastructure/` (16 NVIDIA accelerator records, edge accelerators, measurements)."

**Code shows**
- The 16 records are in [`pick-your-ai-research/catalog/proposals/`](https://github.com/Pick-Your-AI/pick-your-ai-research/tree/01608126652bd67bafd61763039a2e2d9ffaf8e1/catalog/proposals) as `t2-compute-nvidia-*.json` (recount: 16 files, all `"kind": "accelerator"`, read with Python). [`pick-your-ai-research/research/T2-infrastructure/`](https://github.com/Pick-Your-AI/pick-your-ai-research/tree/01608126652bd67bafd61763039a2e2d9ffaf8e1/research/T2-infrastructure) holds prose, rules and measurement scripts, and contains no NVIDIA JSON files.

**Why it matters:** Contributors looking for the records will not find them.

**Suggested fix:** Change the line to point at `catalog/proposals/t2-compute-nvidia-*.json` for records and at `research/T2-infrastructure/` for research notes.

#### 11. The papers README still describes its foundation as an open PR (Low)

**Docs say**
- [`pick-your-ai-papers/README.md:L34`](https://github.com/Pick-Your-AI/pick-your-ai-papers/blob/12a9948799ed73e6efe468418e9d339dc5a1ff14/README.md#L34): `**Current state: the planning foundation is published on the [contribution branch](https://github.com/Pick-Your-AI/pick-your-ai-papers/tree/contrib/papers-bootstrap/foundation) and submitted in [PR #166](https://github.com/Pick-Your-AI/pick-your-ai-papers/pull/166).**`

**Code shows**
- The foundation is on the audited main commit: [`pick-your-ai-papers/planning/`](https://github.com/Pick-Your-AI/pick-your-ai-papers/tree/12a9948799ed73e6efe468418e9d339dc5a1ff14/planning) (11 tracked files) and [`pick-your-ai-papers/catalog/proposals/`](https://github.com/Pick-Your-AI/pick-your-ai-papers/tree/12a9948799ed73e6efe468418e9d339dc5a1ff14/catalog/proposals) (4 proposals).

**Why it matters:** It suggests that the work is still under review.

**Suggested fix:** Change it to "The planning foundation is on main (merged via PR #166)."

#### 12. The ledger scanner's docstring lists 4 agents, but the code supports 16 sources (Low)

**Docs say**
- [`ai-usage-ledger-skill/scripts/compile_ai_logs.py:L3-L4`](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/2b8c64c63277d620d342fd3735de656c84981119/scripts/compile_ai_logs.py#L3-L4): "scan AI coding-agent logs (Claude Code, Codex, Copilot CLI,…opencode) and normalise every model call into one event stream."

**Code shows**
- [`ai-usage-ledger-skill/scripts/compile_ai_logs.py:L1928-L1943`](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/2b8c64c63277d620d342fd3735de656c84981119/scripts/compile_ai_logs.py#L1928-L1943): "s.add_argument("--claude-root", action="append")…s.add_argument("--generic-root", action="append",". Recount: 16 source options (15 named agents plus a generic sniffer).

**Why it matters:** It is minor, but the docstring is what `--help` readers and reviewers see first when judging what the scanner reads.

**Suggested fix:** Update the docstring to refer to SKILL.md's source list.

## Confirmed matches

- **Datasets decisions are consistent.** The PR #79 branch name mentions "accept", but the merged content correctly returns DEC-006 and DEC-007 to `proposed`: [`pick-your-ai-datasets/docs/GOVERNANCE.md:L71-L72`](https://github.com/Pick-Your-AI/pick-your-ai-datasets/blob/7b4622c874113367c0c4f4acbdd557ed44414c50/docs/GOVERNANCE.md#L71-L72): "with DEC-006 and DEC-007 returned to `proposed` and null…acceptance fields". Recount with Python: all 7 decisions (DEC-001 to DEC-007) in `planning/decision-register.json` are `proposed` with `accepted_on: null`, e.g. [`pick-your-ai-datasets/planning/decision-register.json:L77`](https://github.com/Pick-Your-AI/pick-your-ai-datasets/blob/7b4622c874113367c0c4f4acbdd557ed44414c50/planning/decision-register.json#L77): ""id": "DEC-006","
- **Datasets has no records, as stated.** [`pick-your-ai-datasets/README.md:L15`](https://github.com/Pick-Your-AI/pick-your-ai-datasets/blob/7b4622c874113367c0c4f4acbdd557ed44414c50/README.md#L15): "**No dataset or benchmark record has been researched, accepted or published yet.**" [`pick-your-ai-datasets/catalog/proposals/`](https://github.com/Pick-Your-AI/pick-your-ai-datasets/tree/7b4622c874113367c0c4f4acbdd557ed44414c50/catalog/proposals) contains only a README.
- **Papers proposals are withheld, as stated.** [`pick-your-ai-papers/README.md:L40`](https://github.com/Pick-Your-AI/pick-your-ai-papers/blob/12a9948799ed73e6efe468418e9d339dc5a1ff14/README.md#L40): "Four metadata proposals remain withheld from production release." Recount: 4 files in `catalog/proposals/`, each `publication_status: withheld` (and `rights_status: unknown`).
- **The `contrib/` branch rule matches the recorded ruleset.** [`.github/CONTRIBUTING.md:L79`](https://github.com/Pick-Your-AI/.github/blob/8c27065622dfdefe9ab284abd0951c21c225e4a7/CONTRIBUTING.md#L79): "Branches outside `contrib/` and `dependabot/` are maintainer-only." and [`pick-your-ai-papers/planning/ruleset-spec.json:L14-L17`](https://github.com/Pick-Your-AI/pick-your-ai-papers/blob/12a9948799ed73e6efe468418e9d339dc5a1ff14/planning/ruleset-spec.json#L14-L17): ""refs/heads/contrib/**",…"refs/heads/dependabot/**/*"". The docs are honest that others can push to your branch: [`.github/CONTRIBUTING.md:L47`](https://github.com/Pick-Your-AI/.github/blob/8c27065622dfdefe9ab284abd0951c21c225e4a7/CONTRIBUTING.md#L47): "Other contributors can also push to `contrib/` branches."
- **The org router is read-only, as documented.** [`.github/governance/router.py:L3-L4`](https://github.com/Pick-Your-AI/.github/blob/8c27065622dfdefe9ab284abd0951c21c225e4a7/governance/router.py#L3-L4): "REST transport is GET only.…GitHub access never writes or sends messages."
- **No nonprofit or deductibility claims.** A case-insensitive search for "tax-deductible", "deductible", "501(c)(3)" and "registered nonprofit/charity" found no matches in `.github`, the ledger skill, applications, datasets, papers, market, cloud-agents, education, the scaffold repositories or the Knowledge-Base repository (excluding its `_MeMyselfandI` folder, which is out of scope here). The volunteers README is explicit: [`pick-your-ai-volunteers/README.md:L2`](https://github.com/Pick-Your-AI/pick-your-ai-volunteers/blob/cddd346f447386ee452241c16c9a3079c3d64d5e/README.md#L2): "Planned nonprofit; legal status unverified."
- **Prompt capture through the main ledger path is opt-in**, matching SKILL.md (the exception is finding 3).

## Method and limits

- This report is based on static evidence only. We read files in clones at the audited commits with `grep`, `sed`, `git show`, `git ls-files` and isolated Python (`python3 -I`) scripts. No repository code, build, test or workflow was run.
- Every cited line range was re-opened at the audited commit, and the quoted text was matched against it automatically before publishing. Counts were recounted from the clones as noted in each finding.
- GitHub settings (rulesets, Actions permissions, Discussions, repository visibility, team membership, the org creation date) are not in files and were not inspected. Where a finding depends on them, it says so.
- The clones are shallow, so PR merge dates and repository history were not checked.
- Private repositories were used only to count repositories and to confirm that a link target is private. Their content is not quoted.
