# CES demo: what is needed vs what the docs show

> Status as of 2026-12-04 (code checked) · Sources: pick-your-ai-android, pick-your-ai-apple, pick-your-ai-research, Dec 1 all-hands · Visibility: private-derived

> **This is the Knowledge Hub's reading of the docs, not a team decision.** The team set the goal ("working iPhone and Android apps to demo at CES, Jan 6-9 2027") at the Dec 1 all-hands. The repos do not mention CES at all. The "needed" column below is our inference of what any live phone demo requires. The app leads (MrTrenchTrucker and possum[👽] for Android, —ARI— for iPhone) decide what the demo actually is.

There are about five weeks from 2026-12-04 to CES. The table below was checked against the code on 2026-12-04. Android's progress ledger stopped at 2026-10-20, but its code continued to 2026-11-21 (PR #777); the iPhone repo's last commit was 2026-11-19.

## Gap table

| A live demo needs | Android, per the docs | iPhone, per the docs |
| --- | --- | --- |
| **The app installed on a real phone** | Not yet, but a route exists. The debug APK is unsigned and "cannot be installed directly". The repo's emulator script re-signs a copy with a throwaway key ([`pick-your-ai-android/scripts/android_emulator_smoke.py:L2693-L2702`](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/341da99db84a2cc86c959698c4bcf826dafa08cf/scripts/android_emulator_smoke.py#L2693-L2702)); the same steps would sideload it onto a demo phone. No doc writes this up. Google Play is not a quick route: the app targets API 35, below Play's API 36 floor, and has no release build. | Not yet. Placeholder bundle ID with signing switched off ([`pick-your-ai-apple/App/Planner.xcodeproj/project.pbxproj:L17-L18`](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/26e24e6a7a9510011b981ca117bae57c74420e00/App/Planner.xcodeproj/project.pbxproj#L17-L18)), no signing team, no device steps. Needs an Apple Developer account. TestFlight needs Xcode 26. Docs list signing and TestFlight as open release work. |
| **A screen flow worth showing** (pick parts → see checks and cost → save/compare) | Partly. The diagnostic app can browse a sample catalog, compare items side by side, edit and auto-save a draft, see current-draft checks, inspect costs, resources and findings, and compare saved builds. Many screens are labeled as diagnostics. The curated demo scenarios are bundled but no screen shows them. | Mostly missing. The app edits draft notes with history. Catalog and cost code exists in packages that are not linked into the app. Evaluation-report views exist in the app's UI package but no screen uses them. |
| **Data that looks real** | Sample data only. A real-data mode is deliberately absent. | Sample data only. The catalog cache refuses real data on purpose. |
| **Stable builds** | Emulator tests passed in a reviewed run. One later run on main failed while setting up the emulator. | Simulator CI was failing or timing out on and off up to 2026-10-30. Result of the latest trial not recorded. |
| **Works offline at a trade-show booth** | Yes: no network permission and no network client in the code. | Yes: no network code is linked into the app. |
| **Matching story on both phones** | — | The two apps are at very different stages. No doc compares their features. |
| **Hands to do the work** | Needs more contributors (all-hands). A Python requirements lock exists; the promised tools package and Discussion are not there yet. | One named lead. Building needs a Mac: Xcode 16.4 for package tests, Xcode 26.3 for the app's simulator checks and any TestFlight upload. |
| **A demo plan** (script, devices, fallback video, who runs the booth) | None in any repo. | None in any repo. |

## Questions the leads may want to settle early

These are suggestions, not decisions.

1. **Demo scope.** Is a clearly labeled "preview with sample data" acceptable for CES? Both apps' docs insist sample data stays labeled as synthetic, and Android's says not to publish the diagnostic "as the product". A demo can respect that if the label stays visible.
2. **Device installs.** For Android, who writes up the re-signing steps and holds the key for demo phones? For iPhone, which Apple Developer account and team will sign the app? Do you need TestFlight, or will a direct Xcode install to booth devices do?
3. **iPhone screens.** The iPhone app needs the most new UI work. Which flow (browse, build, compare) will you wire up first?
4. **Process vs deadline.** The repos require strict evidence for every acceptance criterion before work counts as done. Should demo work follow that process or use a lighter demo branch?
5. **Recording status.** Android's progress ledger has not been updated since 2026-10-20, and the iPhone headline count is out of date. A short "what works today" note in each repo would help new volunteers and anyone preparing the booth.

## Where the facts come from

- Android: [ANDROID_PREVIEW.md](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/docs/ANDROID_PREVIEW.md) (Reproduce section), [EMULATOR_SMOKE.md](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/docs/EMULATOR_SMOKE.md) (top), [README.md](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/README.md)
- iPhone: [App/README.md](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/App/README.md), [PlannerCatalog/README.md](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/Packages/PlannerCatalog/README.md), [issue-21-scope.md](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/docs/decisions/issue-21-scope.md)
- Phases (alpha with sample data, then beta with real data and TestFlight, then launch; this table sits in the roadmap's Apple section): [research roadmap.md](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/docs/roadmap.md)
