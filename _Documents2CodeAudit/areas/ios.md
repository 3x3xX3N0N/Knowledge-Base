# Docs-to-code audit: iPhone/iPad app (`pick-your-ai-apple`)

**Audit date:** 2026-12-04 · **Method:** static reading of the repository at one pinned commit (nothing was built, run or tested)

## Summary

The Apple repository's docs describe the app accurately. It is an unsigned SwiftUI iPhone/iPad app that composes the `PlannerUI` and `PlannerData` packages into a local draft-notes editor with revision history. There is no catalog, evaluation, network, signing or store configuration in the app target, exactly as the App README states. The bundled contract schemas are byte-identical to the research repo's frozen contract v1.0.0. The drift is small and sits inside the docs themselves. The acceptance headline still reports 5 closed issues while the table below it marks 8. The "Pinned toolchain" command block runs the simulator smoke check under Xcode 16.4, but CI runs it under Xcode 26.3, the version line Apple requires for uploads. Two descriptions are stale. No High-severity drift was found. For CES (Jan 6-9, 2027), the main gap is consistent between docs and code rather than drift: no device-signing or TestFlight path exists yet. There are 0 High, 2 Medium and 2 Low findings.

## Scope

| Item | Value |
|---|---|
| Repository | [Pick-Your-AI/pick-your-ai-apple](https://github.com/Pick-Your-AI/pick-your-ai-apple/tree/26e24e6a7a9510011b981ca117bae57c74420e00) |
| Audited commit | [`26e24e6a7a9510011b981ca117bae57c74420e00`](https://github.com/Pick-Your-AI/pick-your-ai-apple/tree/26e24e6a7a9510011b981ca117bae57c74420e00), "Reject duplicate JSON members in acceptance-map inputs (#450)", committed 2026-11-19 |
| Cross-references (contract check and parity table) | [pick-your-ai-research @ `01608126652bd67bafd61763039a2e2d9ffaf8e1`](https://github.com/Pick-Your-AI/pick-your-ai-research/tree/01608126652bd67bafd61763039a2e2d9ffaf8e1) and [pick-your-ai-android @ `341da99db84a2cc86c959698c4bcf826dafa08cf`](https://github.com/Pick-Your-AI/pick-your-ai-android/tree/341da99db84a2cc86c959698c4bcf826dafa08cf) |
| Compared | Repository docs (`README.md`, `App/README.md`, `docs/**`, package READMEs) against the Xcode project, Swift sources, package manifests, toolchain pins and CI workflows in the same commit |

Every link below is a permalink pinned to the audited commit. The line numbers are shown in the link text, and the quote under each link was copied from that line range.

## Findings (ordered by severity)

### M1. The acceptance headline says 5 issues are closed; the table below it marks 8 (Medium)

**Docs say:** the headline count, from an issue read on 2026-10-18, gives 124 open and five closed: #20, #22, #24, #25 and #33.

- [`pick-your-ai-apple/docs/acceptance/README.md:L9`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/docs/acceptance/README.md#L9)
  > verified 129 issues: 124 open and five closed. The closed outputs are #20, #22, #24, #25 and #33

**Code shows (same file, acceptance table):** eight rows have a status that starts with "Closed". The five above plus #32, #35 and #36.

- [`pick-your-ai-apple/docs/acceptance/README.md:L62`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/docs/acceptance/README.md#L62)
  > [#32 Adopt versioned contracts and generate models]
- [`pick-your-ai-apple/docs/acceptance/README.md:L65-L66`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/docs/acceptance/README.md#L65-L66)
  > [#35 Model component placement and relationships]

**Numbers:** recounted by parsing every table row that starts with `| [#` in `docs/acceptance/README.md`: 129 rows, 8 with status "Closed" (#20, #22, #24, #25, #32, #33, #35, #36). The machine-readable snapshot `docs/acceptance/issues.json` still holds all 129 issues as `open`, captured 2026-10-18 (recounted). Its own notes describe it as a capture, not live status. The live GitHub count was not checked.

**Why it matters:** "5 of 129 closed" is the figure most likely to be quoted in status updates and CES planning. It understates recorded progress by three issues.

**Suggested fix:** Update the L9 headline to match the table (8 closed, with the date of the read), or replace it with "see table" so that it cannot drift again.

---

### M2. The "Pinned toolchain" commands run the simulator smoke under Xcode 16.4; CI uses Xcode 26.3 (Medium)

**Docs say:** the setup section pins Xcode 16.4 (16F6). Its third command runs the simulator smoke script through `toolchain.py`, which selects that 16.4 pin. Earlier in the same README, the simulator job is described as using Xcode 26.3, and a separate validation doc states that App Store Connect uploads have required Xcode 26 since 2026-04-28.

- [`pick-your-ai-apple/App/README.md:L395-L396`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/App/README.md#L395-L396)
  > pins the full Xcode bundle to version 16.4, build
- [`pick-your-ai-apple/App/README.md:L407`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/App/README.md#L407)
  > python3 App/scripts/toolchain.py -- python3 App/scripts/simulator-smoke.py
- [`pick-your-ai-apple/App/README.md:L19-L21`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/App/README.md#L19-L21)
  > The simulator qualification job uses the existing Xcode 26.3 / 17C529 and SDK 26.2
- [`pick-your-ai-apple/docs/validation/submission-sdk.md:L5-L8`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/docs/validation/submission-sdk.md#L5-L8)
  > has required Xcode 26 or later and a version-26 SDK since

**Code shows:** the simulator job verifies Xcode 26.3 and then runs the same smoke script. Only the rendering and package jobs check for 16.4.

- [`pick-your-ai-apple/.github/workflows/native-ui.yml:L123`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/.github/workflows/native-ui.yml#L123)
  > diff -u <(printf 'Xcode 26.3\nBuild version 17C529\n') .build/native-evidence/xcode.txt
- [`pick-your-ai-apple/.github/workflows/native-ui.yml:L141`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/.github/workflows/native-ui.yml#L141)
  > python3 App/scripts/simulator-smoke.py
- [`pick-your-ai-apple/.github/workflows/native-ui.yml:L65`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/.github/workflows/native-ui.yml#L65)
  > diff -u <(printf 'Xcode 16.4\nBuild version 16F6\n') .build/native-evidence/xcode.txt
- [`pick-your-ai-apple/App/submission-toolchain.json:L3-L4`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/App/submission-toolchain.json#L3-L4)
  > "xcodeVersion": "26.3",

**Numbers:** the versions 16.4/16F6, 26.3/17C529 and SDK 26.2 are read from the cited pin files and workflow lines. The 2026-04-28 Apple rule is from the docs and was not re-checked with Apple.

**Why it matters (CES):** a volunteer who follows the setup block installs only Xcode 16.4. That is enough for package tests, but it does not reproduce CI's app simulator check and cannot produce a TestFlight or App Store upload. Any CES device or TestFlight build needs the Xcode 26.3 setup, which the quick-start never mentions.

**Suggested fix:** In `App/README.md` under "Pinned toolchain", state that package tests use 16.4 while the app simulator check and any upload use 26.3 (`submission-toolchain.json`). Change the third command to run under the 26.3 pin, or mark it "package baseline only".

---

### L1. The App README calls the #22 platform ADR "proposed"; the root README and acceptance table call it accepted and closed (Low)

**Docs say (App README):**
- [`pick-your-ai-apple/App/README.md:L8-L10`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/App/README.md#L8-L10)
  > implemented in PlannerData for this executable slice. This advances the proposed

**Docs say (elsewhere in the same repo):**
- [`pick-your-ai-apple/README.md:L38`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/README.md#L38)
  > Repository and framework decision: [the accepted #22 ADR]
- [`pick-your-ai-apple/docs/acceptance/README.md:L52`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/docs/acceptance/README.md#L52)
  > [#22 Apple platform scope, technology and repository structure]

**Code shows:** the decision the ADR records is implemented. The project file sets Swift 6.0 and iOS 17.0, and the app opens a SQLite draft store.

- [`pick-your-ai-apple/App/Planner.xcodeproj/project.pbxproj:L10-L11`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/App/Planner.xcodeproj/project.pbxproj#L10-L11)
  > IPHONEOS_DEPLOYMENT_TARGET = 17.0; SWIFT_VERSION = 6.0;
- [`pick-your-ai-apple/App/PlannerApp.swift:L14`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/App/PlannerApp.swift#L14)
  > store = try DraftStore(url: root.appendingPathComponent("drafts.sqlite"))

**Why it matters:** new contributors may think the platform choice is still open.

**Suggested fix:** Change "proposed" to "accepted" in `App/README.md` L9.

---

### L2. The PlannerTransfer README table says six hashes; `source-manifest.json` pins 17 files (Low)

**Docs say:** the reference table says the manifest "records the six SHA-256 values" for four schemas and two examples. The prose earlier in the same README already lists the larger set.

- [`pick-your-ai-apple/Packages/PlannerTransfer/README.md:L150`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/Packages/PlannerTransfer/README.md#L150)
  > records the six SHA-256 values for build, selection, common and catalog-item schemas plus the two synthetic examples
- [`pick-your-ai-apple/Packages/PlannerTransfer/README.md:L49`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/Packages/PlannerTransfer/README.md#L49)
  > cost-estimate/resource-estimate/dependency-graph/ruleset schemas

**Code shows:** the manifest pins 17 files, 10 schemas and 7 examples.

- [`pick-your-ai-apple/Packages/PlannerTransfer/source-manifest.json:L2-L22`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/Packages/PlannerTransfer/source-manifest.json#L2-L22)
  > "contractVersion": "1.0.0",

**Numbers:** 17 entries were counted in `files`, and each hash was recomputed against `pick-your-ai-research/contracts/v1` at the audited research commit: all 17 match.

**Why it matters:** a reviewer checking the pins against the table would think 11 of them are unexpected.

**Suggested fix:** Update the L150 table cell to "17 SHA-256 values (10 schemas, 7 examples)", or link to the prose at L49.

## Confirmed matches

These doc statements were checked against code and hold.

- **The app is a local drafts editor built from two packages.** The App README says the app "composes `PlannerUI` and `PlannerData`" and has no catalog, evaluation, export, account or sync. The project has one source file and links only those two packages. The screen shows a fixed notice, and supports drafts, duplicate and delete, and revision restore.
  - [`App/README.md:L3-L6`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/App/README.md#L3-L6)
  - [`App/Planner.xcodeproj/project.pbxproj:L19-L25`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/App/Planner.xcodeproj/project.pbxproj#L19-L25)
  - [`Packages/PlannerUI/Sources/PlannerUI/DraftLibraryView.swift:L16`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/Packages/PlannerUI/Sources/PlannerUI/DraftLibraryView.swift#L16): "Local drafts only. Compatibility is unknown. Pricing is unknown. No evaluation or service connection is available."
  - [`DraftLibraryView.swift:L40-L43`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/Packages/PlannerUI/Sources/PlannerUI/DraftLibraryView.swift#L40-L43)
  - [`DraftLibraryView.swift:L81-L106`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/Packages/PlannerUI/Sources/PlannerUI/DraftLibraryView.swift#L81-L106)
- **Unsigned, simulator-only identity.** The bundle ID is `invalid.pickyourai.localpreview`, and `CODE_SIGNING_ALLOWED = NO` is set in both build configurations. The shared scheme has `buildForArchiving="NO"`. A repo-wide grep (excluding `.md` files) found no `DEVELOPMENT_TEAM`, provisioning profile, `ExportOptions`, `-exportArchive`, `altool` or `notarytool`.
  - [`App/Planner.xcodeproj/project.pbxproj:L17-L18`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/App/Planner.xcodeproj/project.pbxproj#L17-L18)
  - [`App/Planner.xcodeproj/xcshareddata/xcschemes/Planner.xcscheme:L3`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/App/Planner.xcodeproj/xcshareddata/xcschemes/Planner.xcscheme#L3)
  - CI does compile an unsigned Release build for physical-device hardware (`iphoneos`), but nothing in the repo can sign it.
  - [`.github/workflows/submission-sdk.yml:L104-L108`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/.github/workflows/submission-sdk.yml#L104-L108)
  - CES note: a demo-device install needs a real bundle ID, a development team and signing enabled in the project. None of these exist yet.
- **Offline / no network in the app.** The only `URLSession` use in non-test sources is `PlannerCatalog`'s `PublicArtifactClient`, and the app target does not link `PlannerCatalog`. The package README documents the client as HTTPS-only, with redirects refused and "No endpoint is hard-coded or provisioned."
  - [`Packages/PlannerCatalog/Sources/PlannerCatalog/PublicArtifactClient.swift:L16`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/Packages/PlannerCatalog/Sources/PlannerCatalog/PublicArtifactClient.swift#L16)
  - [`Packages/PlannerCatalog/README.md:L75-L89`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/Packages/PlannerCatalog/README.md#L75-L89)
  - Catalog caches accept synthetic data only: [`Packages/PlannerCatalog/Sources/PlannerCatalog/OfflineReleaseStore.swift:L226`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/Packages/PlannerCatalog/Sources/PlannerCatalog/OfflineReleaseStore.swift#L226) contains `guard catalog.isSynthetic`.
- **Contract byte-identity.** All 11 schema files bundled in `PlannerTransfer/Sources/PlannerTransfer/Resources/` are byte-identical to the research repo's `contracts/v1/schemas/` (`cmp`, 11 of 11). Research has 15 schema files (counted). Apple leaves out `component-registry`, `evaluation-report`, `event` and `pricebook`.
  - [`Packages/PlannerTransfer/source-manifest.json:L4`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/Packages/PlannerTransfer/source-manifest.json#L4) pins `"contractVersion": "1.0.0"`.
  - [`pick-your-ai-research/contracts/v1/IMPORT_MANIFEST.json:L3`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/contracts/v1/IMPORT_MANIFEST.json#L3) declares the same version.
- **Toolchain.** The project sets Swift 6.0 and iOS 17.0 and targets iPhone and iPad (`TARGETED_DEVICE_FAMILY = "1,2"`).
  - [`project.pbxproj:L10-L11`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/App/Planner.xcodeproj/project.pbxproj#L10-L11)
  - [`project.pbxproj:L17`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/App/Planner.xcodeproj/project.pbxproj#L17)
  - All 6 packages declare `swift-tools-version: 6.0` and `.iOS(.v17)` (checked). 4 of 6 also state `swiftLanguageModes: [.v6]`; `PlannerData` and `PlannerConformance` rely on the tools-version default.
  - The development pin is [`App/toolchain.json:L3-L4`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/App/toolchain.json#L3-L4) (16.4 / 16F6).
- **Simulator CI status matches its docs.** The App README records three failed Intel attempts in run 41133558633 and no recorded result yet for the ARM-runner trial. The workflow does use `macos-15` for the simulator job.
  - [`App/README.md:L534-L548`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/App/README.md#L534-L548)
  - [`.github/workflows/native-ui.yml:L94`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/.github/workflows/native-ui.yml#L94)
- **Evaluation views exist but are not on any app screen (documented).** `PlannerUI` contains `EvaluationReportView` and `ClaimEvidenceView`, which are called only from the separate unsigned test harness. This is described in `Packages/PlannerUI/EVIDENCE_RENDERING.md`.
  - [`Packages/PlannerUI/Sources/PlannerUI/EvaluationReportView.swift:L7`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/Packages/PlannerUI/Sources/PlannerUI/EvaluationReportView.swift#L7)
  - [`tools/evidence-rendering/EvidenceHarnessApp.swift:L59`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/tools/evidence-rendering/EvidenceHarnessApp.swift#L59)
  - CES note: these views are a ready starting point if an evaluation screen is wanted for the demo.
- **Contribution rules.** Branches are named `contrib/<your-login>/<topic>` or come from forks, commits are signed, and each PR needs one non-author approval.
  - [`CONTRIBUTING.md:L7`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/CONTRIBUTING.md#L7)
  - [`CONTRIBUTING.md:L11`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/CONTRIBUTING.md#L11)

## Android vs iOS parity (at the audited commits)

| Aspect | Android (`341da99`) | iOS (`26e24e6`) |
|---|---|---|
| Contract version | 1.0.0; all 15 research schema files, byte-identical ([`IMPORT_MANIFEST.json:L3`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/contracts/v1/IMPORT_MANIFEST.json#L3)) | 1.0.0; 11 of 15 schema files, byte-identical ([`source-manifest.json:L4`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/Packages/PlannerTransfer/source-manifest.json#L4)) |
| Screens | One Activity, `PreviewActivity`, with many stacked sections: draft checks, workload, selection editor, catalog browse and comparison, cost/resource/findings inspection, snapshot evaluation, plus 17 settings editors ([`PreviewActivity.kt:L207-L443`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/preview/src/main/kotlin/ai/pickyour/android/preview/PreviewActivity.kt#L207-L443)) | One draft list plus a title/notes editor with revision history ([`DraftLibraryView.swift:L13-L110`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/Packages/PlannerUI/Sources/PlannerUI/DraftLibraryView.swift#L13-L110)) |
| Data | Bundled synthetic catalog (29 items, same SHA-256 `2e9120db…0fbf8` as research) as APK assets ([`build.gradle.kts:L30`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/preview/build.gradle.kts#L30)) | User-typed drafts in local SQLite ([`PlannerApp.swift:L14`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/App/PlannerApp.swift#L14)); the same catalog hash is pinned only in an unlinked package ([`source-manifest.json:L11`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/Packages/PlannerTransfer/source-manifest.json#L11)) |
| Network | None: no permissions, cleartext off ([`AndroidManifest.xml:L2-L4`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/preview/src/main/AndroidManifest.xml#L2-L4)) | None in the app target; an HTTPS client exists only in the unlinked `PlannerCatalog` |
| Signing | Debug unsigned, release disabled ([`build.gradle.kts:L24`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/preview/build.gradle.kts#L24), [`:L34`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/preview/build.gradle.kts#L34)); a self-signing recipe exists in the CI script ([`android_emulator_smoke.py:L2693-L2702`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/scripts/android_emulator_smoke.py#L2693-L2702)) | `CODE_SIGNING_ALLOWED = NO`, `invalid.` bundle ID, no team ([`project.pbxproj:L17-L18`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/App/Planner.xcodeproj/project.pbxproj#L17-L18)) |
| Store readiness | Not ready: target API 35, while Play requires 36 ([`PLAY_POLICY_REGISTER.md:L34`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/docs/PLAY_POLICY_REGISTER.md#L34)); no release variant or AAB | Not ready: the Xcode 26.3 / SDK 26.2 build lane exists, but there is no signing, archive or upload step ([`docs/validation/submission-sdk.md:L5-L8`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/docs/validation/submission-sdk.md#L5-L8)) |
| Fastest CES route | Re-sign the debug APK with a disposable key and sideload it (see Android report H2) | Change the bundle ID, set a team, enable signing, and install from Xcode 26.x to a registered device. None of this is prepared yet |

## Method and limits

- **Static evidence only.** No Xcode build, Swift test, simulator or script was run. Statements about runtime behaviour are inferred from source, project settings and CI configuration.
- **Shallow clone.** The audited clone has a single commit. The newest date in any repo doc is 2026-10-30 (found by scanning `.md` files), while the head commit is 2026-11-19, so work between those dates could not be traced commit by commit.
- **Verification.** Every cited line range was re-opened in the clone at the audited commit, and each quote was checked as an exact substring of that range (whitespace collapsed across wrapped lines). Counts marked "recounted", "counted" or "checked" were computed from the files. Other figures are labelled as taken from the docs.
- **Scope.** This report compares repository docs with repository code only. It does not assess internal planning pages or private repositories.
