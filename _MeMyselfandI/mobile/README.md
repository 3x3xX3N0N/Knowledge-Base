# Mobile apps (Android and iPhone)

> Status as of 2026-12-04 (code checked) · Sources: pick-your-ai-android, pick-your-ai-apple, pick-your-ai-research, Dec 1 all-hands · Visibility: private-derived

Pick Your AI is building two native phone apps. Both are **planning clients**: you use the phone to describe, configure, check, cost and compare an AI stack. The phone is not where the AI runs.

**Team goal (Dec 1 all-hands):** working iPhone and Android apps to demo at CES, Jan 6-9 2027. The repo docs were written before that goal was set and do not mention CES.

Pages in this section:

- [android.md](android.md): the Android app
- [ios.md](ios.md): the iPhone/iPad app
- [ces-demo-gap.md](ces-demo-gap.md): what a CES demo needs compared with what the docs say exists (the Knowledge Hub's reading, not a team decision)

## Side by side

| | Android | iPhone / iPad |
| --- | --- | --- |
| Repo | [pick-your-ai-android](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/README.md) | [pick-your-ai-apple](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/README.md) |
| Lead (Dec 1 all-hands) | MrTrenchTrucker, with possum[👽]. Needs more hands. | —ARI— |
| Tech | Kotlin, Gradle, native Android Views, a local save store. Min Android 8 (API 26), target API 35. | Swift 6, SwiftUI, iOS/iPadOS 17, local SQLite. Needs a Mac: Xcode 16.4 for package tests, Xcode 26.3 for the app's simulator checks and any TestFlight upload. |
| What exists today | A test ("diagnostic") app that runs on **made-up sample data**. You can browse a sample catalog, edit and auto-save a draft build, keep a local library and history, compare saved builds and view reports. Everything sits in one screen (one Activity) with 17 typed settings editors, side-by-side catalog comparison and cost, resource and findings checks. | An app that lets you edit **local draft notes** with revision history. The app is built from two packages (PlannerUI, PlannerData). Packages for the shared file format, comparing configurations and a sample-catalog cache exist but are not linked into the app. |
| What the app does not do yet | No real data, no account, no network, no signed build. The debug build must be re-signed before it installs on a phone (see [android.md](android.md)). | No catalog, evaluation, export, account or sync in the app. Builds for the simulator only; no signing identity. |
| Planned | 1 program, 18 epics, 110 work packages (GitHub Project 4) | Same structure, 129 issues (GitHub Project 5) |
| How progress is tracked | Counted per acceptance criterion: **54 of 441 complete** in [docs/delivery/README.md](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/docs/delivery/README.md). That ledger was last updated 2026-10-20; work continued after it. | Per issue: **8 of 129 marked closed** in the table in [docs/acceptance/README.md](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/docs/acceptance/README.md). Its headline still says 5 (from a 2026-10-18 read). |
| Last activity | Progress ledger frozen at 2026-10-20. Code and feature docs continued to 2026-11-21 (PR #777). | Docs mostly 2026-10-18 to 10-20, last section 2026-10-30. Last commit 2026-11-19. |

Both apps are meant to reuse the website's shared services and data format ("frozen v1" contract) instead of building their own backend. Both already bundle identical copies of contract v1.0.0 (Android all 15 schema files, iPhone 11 of them; checked against the research repo). No doc compares feature parity between the two apps.

## CES readiness, as the docs show it

Honest summary: **neither app is demo-ready according to its own docs.**

- Both run only on sample data. Real catalog data is deliberately blocked until a separate publishing and rights review is done.
- Neither has a signed build. Android's debug APK "cannot be installed directly", but the repo's emulator script already re-signs it with a throwaway key; that route works for sideloading and is not written up as a how-to. Android's target API 35 is below Google Play's API 36 floor, so Play is not a quick route. The iPhone app has a simulator-only placeholder ID and no signing team; no doc walks through a device install.
- Android has passed automated emulator tests in CI. The iPhone app's simulator tests in CI were still failing or timing out on and off as of 2026-10-30.
- Android already has a Python requirements lock for its contract checks (dated 2026-11-17). The contributor tools package promised at the all-hands is not in the repo (checked 2026-12-04), and the GitHub Discussion had not appeared as of 2026-12-03.
- There is no CES demo plan, script or device list.

See [ces-demo-gap.md](ces-demo-gap.md) for detail.

## Open problems

1. **Docs are hard to use.** Android has about 140 flat files in `docs/`, one per small feature. Some are huge (EMULATOR_SMOKE.md is 200 KB). Most text is review and evidence records full of commit IDs. Neither repo has a "what works today" page or a beginner setup guide. Start with the short lists in [android.md](android.md) and [ios.md](ios.md).
2. **Status records lag the code.** Android's progress ledger stopped at 2026-10-20, while its code and feature docs kept moving until 2026-11-21 (PR #777). The iPhone docs stop at 2026-10-30, with the last commit on 2026-11-19. Neither repo has changed since, and nothing records the Dec 1 decisions.
3. **"Accepted" usually means reviewed by an AI agent.** The records say reviews were done "in-session" or by agents under one maintainer's delegation, sometimes from the same account. Accepted does not mean a second human checked it.
4. **The move of mobile planning out of the research repo is only half finished.** Research says mobile planning moved to the two app repos ([MIGRATION.md](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/prompts/mobile/MIGRATION.md)), but:
   - [docs/roadmap.md](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/docs/roadmap.md) still says Apple delivery is tracked by "program #163" in the old `Pick-Your-AI/pickyour.ai` repo.
   - [prompts/mobile/INDEX.md](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/prompts/mobile/INDEX.md) says most Android records "remain an intended path in pickyour.ai" and counts seven records moved. The Android repo now has 15 placement decisions (ADR 0001-0015).
   - [docs/APPLE_DELIVERY_PLAN.md](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/docs/APPLE_DELIVERY_PLAN.md) (lines 258-263) and [prompts/mobile/SHARED.md](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/prompts/mobile/SHARED.md) link website issues `pickyour.ai#15-18` and `#31-33`. `pickyour.ai` looks like the website repo's older name. This page has not checked whether those links still redirect.
5. **Personal detail in public files.** Both `AGENTS.md` files tell agents never to shut down "the shared WSL VM", which describes one person's machine.
6. **Many links in the docs point to code files** (.kt, .swift, .json) that are not in this docs-only copy. Open them on GitHub: all of them resolve in the repos (checked 2026-12-04).

## Key originals

- Android: [README](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/README.md) · [CONTRIBUTING](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/CONTRIBUTING.md)
- Apple: [README](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/README.md) · [CONTRIBUTING](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/CONTRIBUTING.md)
- Research (history and maintainer prompts): [prompts/mobile/README.md](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/prompts/mobile/README.md) · [MIGRATION.md](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/prompts/mobile/MIGRATION.md) · [APPLE_DELIVERY_PLAN.md](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/docs/APPLE_DELIVERY_PLAN.md) · [APPLE_DELIVERY_TRACKING.md](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/docs/APPLE_DELIVERY_TRACKING.md)
