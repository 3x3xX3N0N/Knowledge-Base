# iPhone / iPad app

> Status as of 2026-12-04 (code checked) · Sources: pick-your-ai-apple, pick-your-ai-research, Dec 1 all-hands · Visibility: private-derived

**Lead:** —ARI— (Dec 1 all-hands). The repo docs do not name a person as lead.

**Tracking:** GitHub [Project 5](https://github.com/orgs/Pick-Your-AI/projects/5) and the program issue [pick-your-ai-apple#1](https://github.com/Pick-Your-AI/pick-your-ai-apple/issues/1). The issue map is in [docs/acceptance/README.md](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/docs/acceptance/README.md).

## What it is meant to be

The same planning app as Android, for iPhone and adaptive iPad. The first release is **guest-first and local**. The planned journey is: discover → build → evaluate → estimate → save locally → compare → preview, export or share ([issue-21-scope.md](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/docs/decisions/issue-21-scope.md)).

The plan has 18 epics and 110 work packages (129 issues), with IDs like `IOS-11.04` that match the Android numbering. Real data, the shared backend, TestFlight and the App Store are later phases ([APPLE_DELIVERY_PLAN.md](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/docs/APPLE_DELIVERY_PLAN.md), [roadmap.md](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/docs/roadmap.md)).

**Platform decision** ([issue-22-platform.md](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/docs/decisions/issue-22-platform.md)): SwiftUI, Swift 6, iOS/iPadOS 17, local SQLite. An earlier Core Data recommendation was dropped for the local store.

## What exists today

From the docs, checked against the code on 2026-12-04. Docs last dated 2026-10-30. The repo's last commit was on 2026-11-19.

- **The app** ([App/README.md](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/App/README.md)): an unsigned SwiftUI app for **local draft notes and their revision history**. The docs say it has "no catalog, evaluation, snapshot export, account, remote sync or release configuration". You can create, duplicate, delete and auto-save drafts and restore an old revision. Its placeholder bundle ID `invalid.pickyourai.localpreview` and switched-off signing mean it runs in the simulator only.
- **Swift packages** (code libraries). The app links only PlannerUI and PlannerData ([`pick-your-ai-apple/App/Planner.xcodeproj/project.pbxproj:L19-L25`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/App/Planner.xcodeproj/project.pbxproj#L19-L25)):
  - PlannerUI: the draft list and editor screens. **Used by the app.** It also holds evaluation-report views that no app screen uses yet ([EVIDENCE_RENDERING.md](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/Packages/PlannerUI/EVIDENCE_RENDERING.md)).
  - [PlannerData](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/Packages/PlannerData/README.md): SQLite storage. **Used by the app.**
  - [PlannerCore](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/Packages/PlannerCore/README.md): client core. Compiled into the app through PlannerUI, but no screen uses it.
  - [PlannerTransfer](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/Packages/PlannerTransfer/README.md): reads the shared "frozen v1" files, compares configurations and estimates costs. Not linked.
  - [PlannerCatalog](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/Packages/PlannerCatalog/README.md): catalog cache that accepts only sample ("synthetic") data. It refuses real data on purpose. Not linked.
  - [PlannerConformance](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/Packages/PlannerConformance/README.md): contract checks. Not linked.
- **Contract:** the bundled schema files are identical to the research repo's contract v1.0.0, the same version Android bundles.
- **CI on simulators** is unreliable:
  - Some runs launched the app on an iPhone simulator.
  - iPad launches and later runs timed out or failed.
  - A trial on a new runner started on 2026-10-30. Its result is not recorded in the docs.
- **Progress:** the acceptance table marks 8 of 129 issues closed (#20, #22, #24, #25, #32, #33, #35, #36). Its headline still says 5, from a read on 2026-10-18. The live GitHub count was not checked.

**Not there yet:** catalog browsing in the app, compatibility checks, costs, comparison screens, export, signing, any real iPhone install, TestFlight and real data.

## How to build it (per the docs)

You need **a Mac**. The docs pin **Xcode 16.4 (build 16F6)** at `/Applications/Xcode_16.4.app` for package tests. The command-line tools alone are not enough. Open Xcode once to finish setup. Then run these from the repo root:

```sh
python3 App/scripts/toolchain.py -- swift test --package-path Packages/PlannerUI
python3 App/scripts/toolchain.py -- xcodebuild -project App/Planner.xcodeproj -scheme Planner -configuration Debug -sdk iphonesimulator -destination 'generic/platform=iOS Simulator' -derivedDataPath .build/native -clonedSourcePackagesDirPath .build/native-source-packages CODE_SIGNING_ALLOWED=NO
python3 App/scripts/toolchain.py -- python3 App/scripts/simulator-smoke.py
```

`toolchain.py` stops with exit code 2 if your Xcode version does not match exactly. The third command differs from CI: CI runs the app's simulator build and launch checks under **Xcode 26.3** (build 17C529, iOS SDK 26.2) ([`pick-your-ai-apple/.github/workflows/native-ui.yml:L123`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/.github/workflows/native-ui.yml#L123), [`pick-your-ai-apple/App/submission-toolchain.json:L3-L4`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/App/submission-toolchain.json#L3-L4)). Any TestFlight or App Store upload also needs Xcode 26 ([submission-sdk.md](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/docs/validation/submission-sdk.md)). For app and CES work, install both.

Source: [App/README.md § Pinned toolchain](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/App/README.md#pinned-toolchain).

There are no steps for running the app on a physical iPhone. That needs an Apple Developer team and signing, which the docs list as open.

## Where to start as a volunteer

1. Ask —ARI— on Discord what is most useful toward the CES demo.
2. Read [CONTRIBUTING.md](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/CONTRIBUTING.md). The rules match Android's:
   - Branches are named `contrib/<your-login>/<topic>`, or work from a fork.
   - Commits must be signed.
   - Every PR needs one approval from someone other than its author.
3. Without a Mac you can still review Swift code or the docs. You cannot build the app.

## Guided reading list (out of about 80 docs)

| # | Doc | Why read it | Size |
| --- | --- | --- | --- |
| 1 | [README.md](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/README.md) | What exists and where things live | short |
| 2 | [CONTRIBUTING.md](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/CONTRIBUTING.md) | Branches, reviews | short |
| 3 | [App/README.md](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/App/README.md) | The app and the build steps. Read the top and § Pinned toolchain; the middle is CI logs. | 38 KB |
| 4 | [docs/proposals/issue-20-journey-map.md](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/docs/proposals/issue-20-journey-map.md) | The user journey | 29 KB |
| 5 | [docs/decisions/issue-21-scope.md](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/docs/decisions/issue-21-scope.md) | What is in or out of the first release | 47 KB |
| 6 | [docs/decisions/issue-22-platform.md](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/docs/decisions/issue-22-platform.md) | SwiftUI / iOS 17 / SQLite decision | 10 KB |
| 7 | [docs/decisions/issue-23-services.md](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/docs/decisions/issue-23-services.md) | How the app will use the website's shared services | 21 KB |
| 8 | [docs/decisions/foundation-disposition.md](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/docs/decisions/foundation-disposition.md) | What the early work does and does not prove | 21 KB |
| 9 | [Packages/PlannerData/README.md](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/Packages/PlannerData/README.md) | Local storage | 25 KB |
| 10 | [docs/validation/toolchain-pin.md](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/docs/validation/toolchain-pin.md) | Xcode pin details | 11 KB |
| 11 | [docs/acceptance/README.md](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/docs/acceptance/README.md) | Issue-by-issue status table | 49 KB |

Background: [APPLE_DELIVERY_PLAN.md](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/docs/APPLE_DELIVERY_PLAN.md) (the original full plan), [APPLE_DELIVERY_TRACKING.md](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/docs/APPLE_DELIVERY_TRACKING.md), and the agent prompts in [prompts/mobile/APPLE.md](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/prompts/mobile/APPLE.md). Parts of these research docs are out of date; see [README.md](README.md) § Open problems.
