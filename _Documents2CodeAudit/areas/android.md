# Docs-to-code audit: Android app (`pick-your-ai-android`)

**Audit date:** 2026-12-04 · **Method:** static reading of the repository at one pinned commit (nothing was built, run or tested)

## Summary

The Android repository's technical documentation matches its code closely. The toolchain pins, app ID, unsigned debug build, disabled release variant, refusal of real-data environments, offline-only behaviour, bundled contract and catalog fixture, and typed settings editors all check out against the build files and sources. The drift is concentrated in two places. First, the **progress ledger** (54 of 441 criteria complete) was last amended for PR #663 on 2026-10-20, while code and feature docs continued through PR #777 on 2026-11-21. Second, the docs say the debug APK "cannot be installed directly" but do not give the short re-signing steps that already exist in the repo's own emulator script, which is the most direct way to get the app onto a demo phone for CES (Jan 6-9, 2027). Store distribution through Google Play is a separate, documented blocker (target API 35 vs the API 36 floor). There are 2 High, 1 Medium and 3 Low findings.

## Scope

| Item | Value |
|---|---|
| Repository | [Pick-Your-AI/pick-your-ai-android](https://github.com/Pick-Your-AI/pick-your-ai-android/tree/341da99db84a2cc86c959698c4bcf826dafa08cf) |
| Audited commit | [`341da99db84a2cc86c959698c4bcf826dafa08cf`](https://github.com/Pick-Your-AI/pick-your-ai-android/tree/341da99db84a2cc86c959698c4bcf826dafa08cf), "feat(current): bind unknown phase to produced findings (#777)", committed 2026-11-21 |
| Cross-reference (Low finding 3 and contract check only) | [Pick-Your-AI/pick-your-ai-research @ `01608126652bd67bafd61763039a2e2d9ffaf8e1`](https://github.com/Pick-Your-AI/pick-your-ai-research/tree/01608126652bd67bafd61763039a2e2d9ffaf8e1) |
| Compared | Repository docs (`README.md`, `docs/**`, `CONTRIBUTING.md`, `AGENTS.md`) against build files, manifest, Kotlin sources, scripts and CI workflows in the same commit |

Every link below is a permalink pinned to the audited commit. The line numbers are shown in the link text, and the quote under each link was copied from that line range.

## Findings (ordered by severity)

### H1. The progress ledger is a month behind the code (High)

**Docs say:** 54 of 441 acceptance criteria are complete. The latest ledger amendment (version 17) was delivered by PR #663 on 2026-10-20.

- [`pick-your-ai-android/docs/delivery/README.md:L5-L8`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/docs/delivery/README.md#L5-L8)
  > There are **54 complete criteria out of 441**
- [`pick-your-ai-android/docs/delivery/README.md:L24-L27`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/docs/delivery/README.md#L24-L27)
  > on **2026-10-20 03:36:23 UTC**.
- [`pick-your-ai-android/docs/delivery/criterion-evidence.json:L2-L3`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/docs/delivery/criterion-evidence.json#L2-L3)
  > "observed_on": "2026-10-18",

**Code shows:** work continued for another month after the ledger's last amendment. The audited head commit is PR #777, dated 2026-11-21. Its feature ("producer-observed unknown phase") is documented and implemented, and other feature docs cite PRs #706 to #752, all later than #663.

- [`pick-your-ai-android/docs/CURRENT_FINDING_OUTCOMES.md:L26-L30`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/docs/CURRENT_FINDING_OUTCOMES.md#L26-L30)
  > ## Producer-observed unknown phase
- [`pick-your-ai-android/core/src/main/kotlin/ai/pickyour/core/evaluation/DraftCurrentEvaluation.kt:L194`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/core/src/main/kotlin/ai/pickyour/core/evaluation/DraftCurrentEvaluation.kt#L194)
  > enum class DraftCurrentUnknownPhase { APPLICABILITY, ASSERTION }
- [`pick-your-ai-android/preview/src/main/kotlin/ai/pickyour/android/preview/CurrentDraftCheckSection.kt:L203-L205`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/preview/src/main/kotlin/ai/pickyour/android/preview/CurrentDraftCheckSection.kt#L203-L205)
  > } + when (state.outcome.unknownPhase(row.ruleId)) {
- [`pick-your-ai-android/docs/CI_BASELINE.md:L62`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/docs/CI_BASELINE.md#L62)
  > The [PR #747 receiving job]
- [`pick-your-ai-android/docs/CURRENT_FINDING_OUTCOMES.md:L198`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/docs/CURRENT_FINDING_OUTCOMES.md#L198)
  > pull/752#issuecomment-6295381457

**Numbers:** "54 complete / 387 incomplete / 441 total" was recounted by parsing every criterion's `status` in `criterion-evidence.json` (129 issues, 441 criteria; 54 `complete`, 387 `incomplete`). The ledger is internally consistent. "PR #663" and "2026-10-20" are taken from the docs and not recounted. "#777 on 2026-11-21" comes from the audited commit's message and date. The clone is shallow, so the number of merged PRs between #663 and #777 could not be counted.

**Why it matters:** "54 of 441" is the only progress figure the repo publishes. Anyone reading it to judge CES readiness sees a picture from 2026-10-20. Over the following month, docs and code added features such as current-draft checks, unknown-phase reporting and settings-editor fixes, and the ledger does not say whether any of that work completes a criterion.

**Suggested fix:** Add a dated version-18 note to `docs/delivery/README.md` that either lists the criteria affected by PRs #664 to #777 or states explicitly that none changed status.

---

### H2. The docs say the APK cannot be installed but omit the re-signing steps the repo already uses (High)

**Docs say:** the debug APK is unsigned and "cannot be installed directly". For manual device testing they only advise "suitable diagnostic signing material". The emulator page describes the CI signing step in prose without giving commands.

- [`pick-your-ai-android/docs/ANDROID_PREVIEW.md:L99`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/docs/ANDROID_PREVIEW.md#L99)
  > is disabled: this unsigned build creates no key and cannot be installed directly.
- [`pick-your-ai-android/docs/ANDROID_PREVIEW.md:L104-L106`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/docs/ANDROID_PREVIEW.md#L104-L106)
  > separately authorized manual device testing, use suitable diagnostic signing
- [`pick-your-ai-android/docs/EMULATOR_SMOKE.md:L127-L129`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/docs/EMULATOR_SMOKE.md#L127-L129)
  > It creates a two-day disposable PKCS12 certificate

**Code shows:** the build deliberately produces an unsigned debug APK and disables release variants, which matches the docs. The repo's emulator script already contains a complete, working re-signing recipe: `keytool -genkeypair` creates a throwaway PKCS12 key, then `apksigner sign` writes a signed copy. CI also uploads the unsigned APK as a downloadable artifact kept for 7 days.

- [`pick-your-ai-android/preview/build.gradle.kts:L24`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/preview/build.gradle.kts#L24)
  > buildTypes.getByName("debug") { signingConfig = null }
- [`pick-your-ai-android/preview/build.gradle.kts:L34`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/preview/build.gradle.kts#L34)
  > androidComponents { beforeVariants(selector().withBuildType("release")) { it.enable = false } }
- [`pick-your-ai-android/scripts/android_emulator_smoke.py:L2693-L2702`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/scripts/android_emulator_smoke.py#L2693-L2702)
  > command(["keytool", "-genkeypair", "-noprompt", "-alias", "synthetic-emulator",
- [`pick-your-ai-android/.github/workflows/core.yml:L4487-L4499`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/.github/workflows/core.yml#L4487-L4499)
  > preview/build/outputs/apk/debug/*-unsigned.apk

**Numbers:** the 7-day retention appears in the cited workflow step (`retention-days: 7`).

**Why it matters (CES):** sideloading a self-signed debug APK is the most direct way to get the Android app onto a demo phone by Jan 6, 2027 (see M1 for why Google Play is not). The steps already work in CI, but a volunteer reading the docs would conclude that installing is blocked or needs special material. This is a documentation gap, not a code gap.

**Suggested fix:** Add a short "Install the diagnostic on your own test device" section to `docs/ANDROID_PREVIEW.md` (around L102-L106): build or download the unsigned APK, generate a disposable key with `keytool`, sign a copy with `apksigner`, then `adb install` it. Name who holds the demo key.

---

### M1. Target API 35 is below Google Play's API 36 floor; this is recorded only in the policy register (Medium)

**Docs say:** the repo's own Play policy register records that new apps and updates must target API 36 since 2026-08-31, and that the preview's target "does not satisfy" that floor. It also records that new personal developer accounts need a closed test with at least 12 testers for 14 days before applying for production access. The scope doc describes the pins as "not Play compliance".

- [`pick-your-ai-android/docs/PLAY_POLICY_REGISTER.md:L22`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/docs/PLAY_POLICY_REGISTER.md#L22)
  > Its target does not satisfy the current new-mobile-app submission floor below.
- [`pick-your-ai-android/docs/PLAY_POLICY_REGISTER.md:L34`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/docs/PLAY_POLICY_REGISTER.md#L34)
  > Since 2026-08-31, new mobile apps and mobile-app updates must target Android 16 / API 36 or later.
- [`pick-your-ai-android/docs/PLAY_POLICY_REGISTER.md:L37`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/docs/PLAY_POLICY_REGISTER.md#L37)
  > require a closed test with at least 12 testers continuously opted in for 14
- [`pick-your-ai-android/docs/REPOSITORY_SCOPE.md:L10-L11`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/docs/REPOSITORY_SCOPE.md#L10-L11)
  > The pins describe this experiment, not Play compliance

**Code shows:** compile and target SDK are both 35. There is no release variant, no signing config, no app bundle (AAB) task and no publishing workflow; the only workflows are `core.yml` and `secrets.yml`.

- [`pick-your-ai-android/preview/build.gradle.kts:L15-L19`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/preview/build.gradle.kts#L15-L19)
  > targetSdk = 35
- [`pick-your-ai-android/.github/workflows/`](https://github.com/Pick-Your-AI/pick-your-ai-android/tree/341da99db84a2cc86c959698c4bcf826dafa08cf/.github/workflows) (folder: `core.yml`, `secrets.yml`)

**Numbers:** API 35 and API 36 are read directly from the cited lines. "12 testers / 14 days" and "2026-08-31" are from the docs (Google policy as read by the repo on 2026-10-19), not re-checked against Google.

**Why it matters (CES):** docs and code agree, so this is a visibility problem rather than drift. The blocker sits only in a detailed register, while the scope doc and `ANDROID_PREVIEW.md` don't flag it as a release blocker. A "Play internal or closed testing for CES" plan would need a target-API bump, a release variant, signing and, for a new personal account, a 14-day closed test. Even if it started today (2026-12-04), that test would run to about Dec 18 at the earliest, before review time. Sideloading (H2) is the realistic CES route.

**Suggested fix:** Add one line to `docs/REPOSITORY_SCOPE.md` listing "target API 36, release variant and signing" as explicit blockers for any Play track, with a link to the register.

---

### L1. Two docs give different Python venv commands (Low)

**Docs say:** `CORE_FOUNDATION.md` uses the unversioned `python`, while `PYTHON_DEPENDENCIES.md` uses `python3.12`.

- [`pick-your-ai-android/docs/CORE_FOUNDATION.md:L43`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/docs/CORE_FOUNDATION.md#L43)
  > python -m venv .venv
- [`pick-your-ai-android/docs/PYTHON_DEPENDENCIES.md:L13`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/docs/PYTHON_DEPENDENCIES.md#L13)
  > python3.12 -m venv .venv

**Code shows:** the lock file is labelled for Python 3.12, CI installs 3.12, and the contributor tooling file uses `python3.12`.

- [`pick-your-ai-android/requirements-contracts.lock:L1`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/requirements-contracts.lock#L1)
  > # Python 3.12 reference validators
- [`pick-your-ai-android/.github/workflows/core.yml:L27`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/.github/workflows/core.yml#L27)
  > python-version: '3.12'
- [`pick-your-ai-android/paseo.json:L4`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/paseo.json#L4)
  > "python3.12 -m venv .venv",

**Why it matters:** on machines where `python` is not 3.12, a new contributor can create a venv that differs from CI. The risk is small because the lock carries wheels for several Python versions.

**Suggested fix:** Change `CORE_FOUNDATION.md` L43 to `python3.12 -m venv .venv`.

---

### L2. `paseo.json` is undocumented and assumes macOS with Homebrew (Low)

**Docs say:** no Markdown file in the repo mentions `paseo` (searched across all `.md` files, no matches).

**Code shows:** a root `paseo.json` defines worktree setup and a `test` script. Both locate JDK 21 through `brew --prefix openjdk@21`, which only works on macOS with Homebrew.

- [`pick-your-ai-android/paseo.json:L6`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/paseo.json#L6)
  > "JAVA_HOME=\"$(brew --prefix openjdk@21)/libexec/openjdk.jdk/Contents/Home\" ./gradlew
- [`pick-your-ai-android/paseo.json:L15`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/paseo.json#L15)
  > "command": "JAVA_HOME=\"$(brew --prefix openjdk@21)

**Why it matters:** Linux and Windows/WSL contributors who find this file get commands that fail, with no doc explaining what the file is for.

**Suggested fix:** Add a one-line mention in `CONTRIBUTING.md` or `docs/CORE_FOUNDATION.md` that names the tool and its macOS-only assumption, or make the JDK lookup portable.

---

### L3. The research repo's placement register still counts seven Android records (Low, cross-repo)

**Docs say (research repo):** the mobile placement register, checked 2026-10-18 against Android ledger v6, lists seven Android records established by five ADRs.

- [`pick-your-ai-research/prompts/mobile/INDEX.md:L5`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/prompts/mobile/INDEX.md#L5)
  > identifies seven Android records now located in `Pick-Your-AI/pick-your-ai-android`
- [`pick-your-ai-research/prompts/mobile/ACCEPTANCE_PLACEMENTS.md:L3-L5`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/prompts/mobile/ACCEPTANCE_PLACEMENTS.md#L3-L5)
  > Checked 2026-10-18 against Android's [current v6 acceptance ledger at

**Code shows (Android repo):** 15 placement ADRs (`0001` to `0015`), plus 16 work-package records and 1 epic record under `docs/delivery/android/`.

- [`pick-your-ai-android/docs/decisions/`](https://github.com/Pick-Your-AI/pick-your-ai-android/tree/341da99db84a2cc86c959698c4bcf826dafa08cf/docs/decisions) (folder)
- [`pick-your-ai-android/docs/delivery/android/work-packages/`](https://github.com/Pick-Your-AI/pick-your-ai-android/tree/341da99db84a2cc86c959698c4bcf826dafa08cf/docs/delivery/android/work-packages) (folder)

**Numbers:** 15 ADRs, 16 work-package files and 1 epic file were counted by listing the folders at the audited commit. "Seven" and "five ADRs" are quoted from the research docs.

**Why it matters:** the research index is the cross-project map. Readers following it would miss more than half of the Android acceptance records.

**Suggested fix:** Refresh `ACCEPTANCE_PLACEMENTS.md` and `INDEX.md` in the research repo against the current Android ledger (v17), or point them at the Android ledger as the source of truth.

## Confirmed matches

These doc statements were checked against code and hold.

- **Toolchain pins.** The scope doc says "JDK 21, Java 17 bytecode, Gradle 8.11.1, Kotlin 2.1.20, AGP 8.9.2, compile/target SDK 35 and minSdk 26", and the code agrees.
  - [`pick-your-ai-android/docs/REPOSITORY_SCOPE.md:L10-L11`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/docs/REPOSITORY_SCOPE.md#L10-L11)
  - Gradle: [`gradle/wrapper/gradle-wrapper.properties:L3-L4`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/gradle/wrapper/gradle-wrapper.properties#L3-L4) shows `gradle-8.11.1-bin.zip` with a pinned distribution SHA-256.
  - Kotlin and AGP: [`build.gradle.kts:L5-L9`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/build.gradle.kts#L5-L9) shows `gradle:8.9.2` and `version "2.1.20"`.
  - JDK and bytecode: [`core/build.gradle.kts:L2-L3`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/core/build.gradle.kts#L2-L3) and [`preview/build.gradle.kts:L33`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/preview/build.gradle.kts#L33) show `jvmToolchain(21)` and `JVM_17`.
  - CI: [`.github/workflows/core.yml:L21-L27`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/.github/workflows/core.yml#L21-L27) shows `java-version: '21'` and `python-version: '3.12'`.
- **App identity and environments.** The app ID is `ai.pickyour.android.preview`. Gradle refuses `staging` and `production` builds, the app label is "Synthetic contract preview", and the `:preview` module is included only with `-PandroidPreview=true`.
  - [`preview/build.gradle.kts:L6-L11`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/preview/build.gradle.kts#L6-L11)
  - [`preview/build.gradle.kts:L17`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/preview/build.gradle.kts#L17)
  - [`preview/src/main/res/values/strings.xml:L2`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/preview/src/main/res/values/strings.xml#L2)
  - [`settings.gradle.kts:L10`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/settings.gradle.kts#L10)
- **Offline, no network.** The manifest declares no permissions and sets `allowBackup="false"` and `usesCleartextTraffic="false"`. It has a single launcher activity, `.PreviewActivity`.
  - [`preview/src/main/AndroidManifest.xml:L1-L11`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/preview/src/main/AndroidManifest.xml#L1-L11)
  - The only `java.net` imports in `core/src/main` and `preview/src/main` are `URI` and `URISyntaxException`, used for parsing, for example in [`core/src/main/kotlin/ai/pickyour/core/navigation/ExternalLinkPolicy.kt:L3-L4`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/core/src/main/kotlin/ai/pickyour/core/navigation/ExternalLinkPolicy.kt#L3-L4). A grep for HTTP clients (`HttpURLConnection`, OkHttp, Ktor, `URL(`) found no matches.
- **Contract byte-identity.** `contracts/v1` is byte-identical to the research repo's `contracts/v1` (`diff -rq`; research only adds `ADOPTION.md`). Both declare `"contract_version": "1.0.0"`, and both have 15 files in `schemas/` (counted).
  - [`pick-your-ai-android/contracts/v1/IMPORT_MANIFEST.json:L3`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/contracts/v1/IMPORT_MANIFEST.json#L3)
  - [`pick-your-ai-research/contracts/v1/IMPORT_MANIFEST.json:L3`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/contracts/v1/IMPORT_MANIFEST.json#L3)
- **Bundled synthetic catalog.** `contracts/v1/examples` is packaged as APK assets.
  - [`preview/build.gradle.kts:L30`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/preview/build.gradle.kts#L30)
  - `catalog.json` holds 29 items (counted `items`). Its SHA-256 `2e9120db…0fbf8` (recomputed) equals the pin in [`preview/src/main/kotlin/ai/pickyour/android/preview/CatalogFixtureData.kt:L30`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/preview/src/main/kotlin/ai/pickyour/android/preview/CatalogFixtureData.kt#L30).
- **Settings editors have docs.** There are 17 `*SettingsEditor.kt` files in `preview/src/main/kotlin/ai/pickyour/android/preview/` (counted): Accelerator, Compute, ContextPolicy, CostPolicy, DataSource, DeploymentTarget, EmbeddingModel, EvaluationSuite, HostingPlatform, Inference, KnowledgeBase, Model, ModelProvider, MonitoringStack, RagPipeline, TrainingCompute and WorkloadSelection. Each has a matching doc in [`docs/`](https://github.com/Pick-Your-AI/pick-your-ai-android/tree/341da99db84a2cc86c959698c4bcf826dafa08cf/docs): 16 `*_EDITOR.md` files plus `TYPED_KNOWLEDGE_BASE_SETTINGS.md`.
- **Demo scenarios are documented as not yet on screen.** The docs say the scenario screen is "pending". In code, the 5 scenario assets are referenced only by `SyntheticScenarioData.kt` and `SyntheticScenarioPins.kt`, not by `PreviewActivity`.
  - [`docs/ANDROID_PREVIEW.md:L3-L5`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/docs/ANDROID_PREVIEW.md#L3-L5)
  - [`preview/src/main/assets/preview-scenarios/v1/`](https://github.com/Pick-Your-AI/pick-your-ai-android/tree/341da99db84a2cc86c959698c4bcf826dafa08cf/preview/src/main/assets/preview-scenarios/v1)
  - CES note: the curated empty, core, failed and partial-estimate demo builds exist as data but no screen in the app shows them.
- **Implemented screens.** `PreviewActivity` builds sections for the draft summary, current-draft checks, workload, optional tiers, the selection editor, T6 planning, catalog comparison, catalog browse, cost, resource and findings inspection, and snapshot evaluation.
  - [`preview/src/main/kotlin/ai/pickyour/android/preview/PreviewActivity.kt:L207-L443`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/preview/src/main/kotlin/ai/pickyour/android/preview/PreviewActivity.kt#L207-L443)
- **Emulator CI status matches its docs.** The doc records a passing receiving run and a later main-branch failure during SDK image preparation. The CI job uses a fresh API 35 x86_64 image. Whether later runs passed cannot be checked statically.
  - [`docs/EMULATOR_SMOKE.md:L14-L16`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/docs/EMULATOR_SMOKE.md#L14-L16)
  - [`docs/EMULATOR_SMOKE.md:L22-L24`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/docs/EMULATOR_SMOKE.md#L22-L24)
  - [`.github/workflows/core.yml:L4562`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/.github/workflows/core.yml#L4562)
  - [`scripts/android_emulator_smoke.py:L31`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/scripts/android_emulator_smoke.py#L31)
- **Contribution rules.** Branches are named `contrib/<your-login>/<topic>` or come from forks, commits are signed, each PR needs one approval from someone other than its author, and only maintainers merge.
  - [`CONTRIBUTING.md:L7`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/CONTRIBUTING.md#L7)
  - [`CONTRIBUTING.md:L11`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/CONTRIBUTING.md#L11)

## Method and limits

- **Static evidence only.** No Gradle task, script, emulator or test was run. Claims about runtime behaviour, such as whether the re-signed APK installs on a specific phone, are inferred from code and CI configuration.
- **Shallow clone.** The audited clone has a single commit, so the history between PR #663 and PR #777 and the CI results after 2026-10-19 could not be inspected.
- **Verification.** Every cited line range was re-opened in the clone at the audited commit, and each quote was checked as an exact substring of that range (whitespace collapsed across wrapped lines). Counts marked "recounted" or "counted" were computed from the files. Other figures are labelled as taken from the docs.
- **Scope.** This report compares repository docs with repository code only. It does not assess internal planning pages or private repositories.
