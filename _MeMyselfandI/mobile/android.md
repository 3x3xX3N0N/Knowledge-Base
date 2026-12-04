# Android app

> Status as of 2026-12-04 (code checked) · Sources: pick-your-ai-android, pick-your-ai-research, Dec 1 all-hands · Visibility: private-derived

**Lead:** MrTrenchTrucker, with possum[👽] (Dec 1 all-hands). Android needs more contributors. MrTrenchTrucker said he will write a requirements file, put together a tools package for contributors, and start a GitHub Discussion that lists the tools. A Python requirements lock for the contract checks already exists ([`pick-your-ai-android/requirements-contracts.lock:L1-L3`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/requirements-contracts.lock#L1-L3), dated 2026-11-17), but there is no contributor tools package (checked 2026-12-04). No Discussion had appeared as of 2026-12-03.

**Tracking:** GitHub [Project 4](https://github.com/orgs/Pick-Your-AI/projects/4) and the program issue [pick-your-ai-android#1](https://github.com/Pick-Your-AI/pick-your-ai-android/issues/1). The repo docs do not name a person as lead.

## What it is meant to be

A phone app for planning an AI stack: describe the job, pick and compare components, check compatibility, see costs, and save, compare and share builds. The phone is not where the AI runs. The first release scope is **guest-only and local** (no account), for one text workload ([01-product-scope.md](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/docs/proposals/01-product-scope.md)). The plan has 18 epics and 110 work packages.

## What exists today

From the docs, checked against the code on 2026-12-04. Code and feature docs kept moving until the last commit on 2026-11-21 (PR #777). Only the progress ledger stopped at 2026-10-20.

- **Kotlin core (`:core`)**: plain Kotlin/JVM code with no Android dependency. It reads and checks the shared "frozen v1" files (catalog, builds, costs, rules). It has about 1,500 automated tests (about 2,700 counting the app's simulated UI tests).
- **Diagnostic app (`:preview`)**: an opt-in Android app built with standard Android Views. It is one screen (one Activity) made of stacked sections, and runs only on **bundled sample data**. You can:
  - browse a sample catalog
  - edit a draft build, with automatic saves and explicit save and reopen
  - keep a local library and history
  - compare builds and inspect reports
  - compare catalog items side by side and pick from compatible options
  - inspect costs, resources, findings and current-draft checks
  - use 17 typed settings editors (inference, accelerator, RAG, model and others)
  - read local help, privacy and deployment-planning guides

  The curated demo scenarios are bundled as data but no screen shows them yet. Screens: [`pick-your-ai-android/preview/src/main/kotlin/ai/pickyour/android/preview/PreviewActivity.kt:L207-L443`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/preview/src/main/kotlin/ai/pickyour/android/preview/PreviewActivity.kt#L207-L443).

  It has no real data, account, network, import or telemetry. Its app ID is `ai.pickyour.android.preview`. See [ANDROID_PREVIEW.md](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/docs/ANDROID_PREVIEW.md).
- **Automated emulator tests**: CI signs a throwaway copy of the APK, installs it on a fresh API 35 emulator and runs four checks. They passed in a reviewed run. A later run on main failed while preparing the emulator image ([EMULATOR_SMOKE.md](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/docs/EMULATOR_SMOKE.md)).
- **Progress:** the ledger says 54 of 441 acceptance criteria are complete ([delivery/README.md](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/docs/delivery/README.md)). It was last updated on 2026-10-20 (PR #663), while code continued to PR #777 on 2026-11-21, so it is not a current progress measure.

**Not there yet:** a signed or installable app, any real-data mode, the shared backend, Play Store setup, and testing on real phones. The docs say there is "no signed installable product, production backend or release yet". The app targets API 35 ([`pick-your-ai-android/preview/build.gradle.kts:L15-L19`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/preview/build.gradle.kts#L15-L19)), below the API 36 that Google Play has required for new apps since 2026-08-31 ([PLAY_POLICY_REGISTER.md](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/docs/PLAY_POLICY_REGISTER.md)). The release build is switched off.

## How to build it (per the docs)

You need JDK 21 (a full JDK, not a JRE) and Python 3.12. For the app module you also need Android SDK platform 35 and build-tools 35.0.0. Gradle 8.11.1 (via the wrapper), Kotlin 2.1.20 and AGP 8.9.2 are pinned. Set `JAVA_HOME` and `ANDROID_HOME`.

```sh
python3.12 -m venv .venv
.venv/bin/python -m pip install --require-hashes --only-binary=:all: --force-reinstall -r requirements-contracts.lock
.venv/bin/python scripts/check_contracts.py
sha256sum --check gradle/wrapper/wrapper.sha256
./gradlew --no-daemon :core:check :core:assemble                                # core only, no Android SDK needed
./gradlew --no-daemon -PandroidPreview=true :preview:assembleDebug :preview:lintDebug   # diagnostic app
```

The output is `preview/build/outputs/apk/debug/preview-debug-unsigned.apk`. It is **unsigned and cannot be installed as-is**. For your own phone or emulator, the docs only say to use "suitable diagnostic signing material". The repo's emulator script shows the steps: make a throwaway key with `keytool -genkeypair`, sign a copy with `apksigner sign`, then install it with `adb install` ([`pick-your-ai-android/scripts/android_emulator_smoke.py:L2693-L2702`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/scripts/android_emulator_smoke.py#L2693-L2702)). CI also keeps the unsigned APK as a download for 7 days ([`pick-your-ai-android/.github/workflows/core.yml:L4487-L4499`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/.github/workflows/core.yml#L4487-L4499)). No doc writes this up yet. The docs do not cover Android Studio or an emulator setup either.

Sources: [CORE_FOUNDATION.md § Reproduce](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/docs/CORE_FOUNDATION.md) and [ANDROID_PREVIEW.md § Reproduce](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/docs/ANDROID_PREVIEW.md).

## Where to start as a volunteer

1. Ask MrTrenchTrucker or possum[👽] on Discord what to pick up. Watch for the promised tools Discussion and requirements file.
2. Read [CONTRIBUTING.md](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/CONTRIBUTING.md). In short:
   - Early contributors push branches named `contrib/<your-login>/<topic>`. Everyone else works from a fork.
   - Commits must be signed.
   - Every PR needs one approval from someone other than its author, and only maintainers merge.
3. Build the core first. It needs no Android SDK. Then build the diagnostic app.
4. Pick an issue from Project 4. Each issue has strict acceptance criteria, and the repo expects evidence for each one.

## Guided reading list (out of about 190 docs)

Read these in order. Skip the rest unless an issue points you to one.

| # | Doc | Why read it | Size |
| --- | --- | --- | --- |
| 1 | [README.md](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/README.md) | What the repo is and its status | short |
| 2 | [CONTRIBUTING.md](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/CONTRIBUTING.md) | Branches, reviews, required checks | short |
| 3 | [proposals/01-product-scope.md](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/docs/proposals/01-product-scope.md) | Who the app is for and the first-release journey | 22 KB |
| 4 | [proposals/02-native-architecture.md](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/docs/proposals/02-native-architecture.md) | Why Kotlin and Views (Compose and Room are documented alternatives) | 18 KB |
| 5 | [REPOSITORY_SCOPE.md](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/docs/REPOSITORY_SCOPE.md) | Tool versions, app IDs, what is decided | 14 KB |
| 6 | [CORE_FOUNDATION.md](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/docs/CORE_FOUNDATION.md) | Setup and building the core | 23 KB |
| 7 | [ANDROID_PREVIEW.md](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/docs/ANDROID_PREVIEW.md) | What the diagnostic app does and how to build it. Read the first 100 lines. | 75 KB |
| 8 | [SYNTHETIC_PREVIEW_SCENARIOS.md](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/docs/SYNTHETIC_PREVIEW_SCENARIOS.md) | The sample data the app runs on | 11 KB |
| 9 | [CI_BASELINE.md](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/docs/CI_BASELINE.md) | CI check names and how to triage failures | 21 KB |
| 10 | [PLAY_POLICY_REGISTER.md](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/docs/PLAY_POLICY_REGISTER.md) | Play Store requirements still open | 12 KB |
| 11 | [security/DATA_INVENTORY_AND_THREAT_MODEL.md](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/docs/security/DATA_INVENTORY_AND_THREAT_MODEL.md) | What data the app handles | 40 KB |
| 12 | [delivery/README.md](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/docs/delivery/README.md) | Progress ledger. Read the first screen only. | 104 KB |

Background: the original maintainer prompts in research ([ANDROID.md](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/prompts/mobile/ANDROID.md), [android epics](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/prompts/mobile/android/README.md)) list what each epic must eventually prove. They are written for AI agents.
