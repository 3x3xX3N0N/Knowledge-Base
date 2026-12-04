# CES demo: what is needed vs what the docs show

> Status as of 2026-12-03 · Sources: pick-your-ai-android, pick-your-ai-apple, pick-your-ai-research, Dec 2 all-hands · Visibility: private-derived

> **This is the Knowledge Hub's reading of the docs, not a team decision.** The team set the goal ("working iPhone and Android apps to demo at CES, Jan 6-9 2027") at the Dec 2 all-hands. The repos do not mention CES at all. The "needed" column below is our inference of what any live phone demo requires. The app leads (MrTrenchTrucker and possum[👽] for Android, —ARI— for iPhone) decide what the demo actually is.

There are about five weeks from 2026-12-03 to CES. The repo docs were last updated in mid-to-late October, so the real state may be further along than shown here.

## Gap table

| A live demo needs | Android, per the docs | iPhone, per the docs |
| --- | --- | --- |
| **The app installed on a real phone** | Not yet. The debug APK is unsigned and "cannot be installed directly". CI signs a throwaway copy for the emulator only. Signing for your own device is mentioned but not explained. | Not yet. Simulator-only bundle ID, no signing team, no device steps. Needs an Apple Developer account. Docs list signing and TestFlight as open release work. |
| **A screen flow worth showing** (pick parts → see checks and cost → save/compare) | Partly. The diagnostic app can browse a sample catalog, edit and auto-save a draft, compare saved builds and inspect reports. Many screens are labeled as diagnostics. | Mostly missing. The app edits draft notes with history. Catalog, evaluation and cost code exists in packages but is not in the app screens. |
| **Data that looks real** | Sample data only. A real-data mode is deliberately absent. | Sample data only. The catalog cache refuses real data on purpose. |
| **Stable builds** | Emulator tests passed in a reviewed run. One later run on main failed while setting up the emulator. | Simulator CI was failing or timing out on and off up to 2026-10-30. Result of the latest trial not recorded. |
| **Works offline at a trade-show booth** | Yes in principle: local only, no network code. | Yes in principle: local only. |
| **Matching story on both phones** | — | The two apps are at very different stages. No doc compares their features. |
| **Hands to do the work** | Needs more contributors (all-hands). The promised requirements file, tools package and Discussion are not in the repo yet. | One named lead. Building needs a Mac with Xcode 16.4. |
| **A demo plan** (script, devices, fallback video, who runs the booth) | None in any repo. | None in any repo. |

## Questions the leads may want to settle early

These are suggestions, not decisions.

1. **Demo scope.** Is a clearly labeled "preview with sample data" acceptable for CES? Both apps' docs insist sample data stays labeled as synthetic, and Android's says not to publish the diagnostic "as the product". A demo can respect that if the label stays visible.
2. **Device installs.** For Android, who sets up a signing key for demo phones? For iPhone, which Apple Developer account and team will sign the app? Do you need TestFlight, or will a direct Xcode install to booth devices do?
3. **iPhone screens.** The iPhone app needs the most new UI work. Which flow (browse, build, compare) will you wire up first?
4. **Process vs deadline.** The repos require strict evidence for every acceptance criterion before work counts as done. Should demo work follow that process or use a lighter demo branch?
5. **Recording status.** Nothing since October records progress. A short "what works today" note in each repo would help new volunteers and anyone preparing the booth.

## Where the facts come from

- Android: [ANDROID_PREVIEW.md](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/docs/ANDROID_PREVIEW.md) (Reproduce section), [EMULATOR_SMOKE.md](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/docs/EMULATOR_SMOKE.md) (top), [README.md](https://github.com/Pick-Your-AI/pick-your-ai-android/blob/main/README.md)
- iPhone: [App/README.md](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/App/README.md), [PlannerCatalog/README.md](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/Packages/PlannerCatalog/README.md), [issue-21-scope.md](https://github.com/Pick-Your-AI/pick-your-ai-apple/blob/main/docs/decisions/issue-21-scope.md)
- Phases (alpha with sample data, then beta with real data and TestFlight, then launch): [research roadmap.md](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/docs/roadmap.md)
