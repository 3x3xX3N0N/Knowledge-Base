# Voice builder

> Status as of 2026-12-04 (code checked) · Sources: pick-your-ai-voice-builder, pick-your-ai-website · Visibility: public

## What it is

A **local, voice-driven** build picker. You say what you need, and it compares the ways to run it:
- apps
- APIs
- hosted models
- rented GPUs
- local hardware

For each option it estimates speed, memory and running cost.

## What exists today

- The repo has **only a README and a LICENSE** (README created 2026-12-02, LICENSE added 2026-12-03).
- The prototype code lives in **website pull request #365**, branch `demo/voice-builder`. The README says it "will move here", with no date given.
- This prototype could not be inspected: it is in a pull request, not on the website's `main` branch. A full code check of website `main` on 2026-12-04 found no voice-builder code or mention.

## Planned work

- Move the prototype into this repo.
- Bring the prototype's catalog data into the shared contract (`internal-discussion` #44, members only).

## Who leads

**LARS (dagon.so)**, who also leads the website front end.

## Open problems

- There is no date for the move and no description of how the prototype runs, what it needs or how "local" works (local speech? local model?).
- Its catalog data sits outside the contract until #44 is done. Whether it uses synthetic or real data is not documented.
- It is unclear whether it is part of the CES demo.

## Start here

Not defined yet. Look at website PR #365 on GitHub and ask LARS.

## Originals

- [pick-your-ai-voice-builder/README.md](https://github.com/Pick-Your-AI/pick-your-ai-voice-builder/blob/main/README.md) (2026-12-02)
