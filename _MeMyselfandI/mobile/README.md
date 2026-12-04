# Mobile apps (Android and iPhone)

> Status as of 2026-12-03 · Sources: pick-your-ai-android, pick-your-ai-apple, pick-your-ai-research, Dec 2 all-hands · Visibility: private-derived

Pick Your AI is building two native phone apps. Both are **planning clients**: you use the phone to describe, configure, check, cost and compare an AI stack. The phone is not where the AI runs.

**Team goal (Dec 2 all-hands):** working iPhone and Android apps to demo at CES, Jan 6-9 2027. The repo docs were written before that goal was set and do not mention CES.

Pages in this section:

- [android.md](android.md): the Android app
- [ios.md](ios.md): the iPhone/iPad app
- [ces-demo-gap.md](ces-demo-gap.md): what a CES demo needs compared with what the docs say exists (the Knowledge Hub's reading, not a team decision)

## Side by side

| | Android | iPhone / iPad |
| --- | --- | --- |
| Repo | [pick-your-ai-android](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/README.md) | [pick-your-ai-apple](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/README.md) |
| Lead (Dec 2 all-hands) | MrTrenchTrucker, with possum[👽]. Needs more hands. | —ARI— |
| Tech | Kotlin, Gradle, native Android Views, a local save store. Min Android 8 (API 26), target API 35. | Swift 6, SwiftUI, iOS/iPadOS 17, local SQLite. Needs a Mac with Xcode 16.4. |
| What exists today | A test ("diagnostic") app that runs on **made-up sample data**. You can browse a sample catalog, edit and auto-save a draft build, keep a local library and history, compare saved builds and view reports. Many settings editors exist. | An app that lets you edit **local draft notes** with revision history. Separate code packages handle the shared file format, comparing configurations and a sample-catalog cache, but the app screens do not use them yet. |
| What the app does not do yet | No real data, no account, no network, no signed build. The debug build cannot be installed on a phone as-is. | No catalog, evaluation, export, account or sync in the app. Builds for the simulator only; no signing identity. |
| Planned | 1 program, 18 epics, 110 work packages (GitHub Project 4) | Same structure, 129 issues (GitHub Project 5) |
| How progress is tracked | Counted per acceptance criterion: **54 of 441 complete** (as of 2026-10-20) in [docs/delivery/README.md](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/docs/delivery/README.md) | Per issue: **5 of 129 closed** (as of 2026-10-18) in [docs/acceptance/README.md](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/docs/acceptance/README.md) |
| Last dated doc | Mostly 2026-10-18 to 10-20; a few mentions up to 2026-11-17 | Mostly 2026-10-18 to 10-20; last section 2026-10-30 |

Both apps are meant to reuse the website's shared services and data format ("frozen v1" contract) instead of building their own backend. No doc compares feature parity between the two apps.

## CES readiness, as the docs show it

Honest summary: **neither app is demo-ready according to its own docs.**

- Both run only on sample data. Real catalog data is deliberately blocked until a separate publishing and rights review is done.
- Neither has a signed build. Android's debug APK "cannot be installed directly". The iPhone app has a simulator-only placeholder ID. Getting either app onto a real phone needs signing setup that no doc walks through.
- Android has passed automated emulator tests in CI. The iPhone app's simulator tests in CI were still failing or timing out on and off as of 2026-10-30.
- The Android tools package, requirements file and GitHub Discussion promised at the all-hands are not in the repos yet (checked 2026-12-03).
- There is no CES demo plan, script or device list.

See [ces-demo-gap.md](ces-demo-gap.md) for detail.

## Open problems

1. **Docs are hard to use.** Android has about 140 flat files in `docs/`, one per small feature. Some are huge (EMULATOR_SMOKE.md is 200 KB). Most text is review and evidence records full of commit IDs. Neither repo has a "what works today" page or a beginner setup guide. Start with the short lists in [android.md](android.md) and [ios.md](ios.md).
2. **About two months of silence.** Nearly all docs date from Oct 17-20. Nothing records the Dec 2 decisions.
3. **"Accepted" usually means reviewed by an AI agent.** The records say reviews were done "in-session" or by agents under one maintainer's delegation, sometimes from the same account. Accepted does not mean a second human checked it.
4. **The move of mobile planning out of the research repo is only half finished.** Research says mobile planning moved to the two app repos ([MIGRATION.md](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/prompts/mobile/MIGRATION.md)), but:
   - [docs/roadmap.md](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/docs/roadmap.md) still says Apple delivery is tracked by "program #163" in the old `Pick-Your-AI/pickyour.ai` repo.
   - [prompts/mobile/INDEX.md](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/prompts/mobile/INDEX.md) says most Android records "remain an intended path in pickyour.ai" and counts seven records moved. The Android repo now has 15 placement decisions (ADR 0001-0015).
   - [docs/APPLE_DELIVERY_PLAN.md](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/docs/APPLE_DELIVERY_PLAN.md) (lines 258-263) and [prompts/mobile/SHARED.md](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/prompts/mobile/SHARED.md) link website issues `pickyour.ai#15-18` and `#31-33`. `pickyour.ai` looks like the website repo's older name. This page has not checked whether those links still redirect.
5. **Personal detail in public files.** Both `AGENTS.md` files tell agents never to shut down "the shared WSL VM", which describes one person's machine.
6. **Many links in the docs point to code files** (.kt, .swift, .json) that are not in this docs-only copy. They probably work on GitHub.

## Key originals

- Android: [README](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/README.md) · [CONTRIBUTING](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/CONTRIBUTING.md)
- Apple: [README](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/README.md) · [CONTRIBUTING](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/CONTRIBUTING.md)
- Research (history and maintainer prompts): [prompts/mobile/README.md](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/prompts/mobile/README.md) · [MIGRATION.md](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/prompts/mobile/MIGRATION.md) · [APPLE_DELIVERY_PLAN.md](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/docs/APPLE_DELIVERY_PLAN.md) · [APPLE_DELIVERY_TRACKING.md](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/docs/APPLE_DELIVERY_TRACKING.md)
