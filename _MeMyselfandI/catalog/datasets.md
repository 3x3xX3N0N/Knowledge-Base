# Datasets and benchmarks directory

> Status as of 2026-12-04 (code checked) · Sources: pick-your-ai-datasets · Visibility: public

## What it is

[pick-your-ai-datasets](https://github.com/Pick-Your-AI/pick-your-ai-datasets/blob/main/README.md) plans a directory of AI datasets and benchmarks. For each one it wants to show, with evidence, what it is, which exact version is meant, what you may do with it, where it came from, and whether results reported on it can be compared ([charter](https://github.com/Pick-Your-AI/pick-your-ai-datasets/blob/main/docs/charter.md)). The repo stores **metadata and evidence pointers only, never dataset contents**. It does not run benchmarks or publish leaderboards. It came from research issue #509 (routing row G11). The training-dataset rules (research T5) and evaluation rules (research T6) for the builder stay in the research repo.

## What exists vs planned

| | Exists | Planned |
| --- | --- | --- |
| Records | **0**. `catalog/proposals/` is empty. | One JSON record per dataset or benchmark version |
| Research notes | **0**. The research README says "No notes have been written yet". | Notes per work package |
| Foundation | The repo, GitHub Project #11, the issue tree, governance, validators and draft schema 0.1.0 | Accepted foundation, then research |
| Plan | 73 issues (1 program, 12 epics, 60 work packages), all in Backlog ([delivery plan](https://github.com/Pick-Your-AI/pick-your-ai-datasets/blob/main/docs/DELIVERY_PLAN.md), generated) | |
| Vocabulary | Draft: 12 modalities and 7 categories, such as training corpus, evaluation benchmark and safety/red-team ([taxonomy](https://github.com/Pick-Your-AI/pick-your-ai-datasets/blob/main/docs/TAXONOMY.md)) | Approval under work package DATA-01.02 |

The latest activity was on 2026-12-03, when PR #79 was merged. Despite its branch name ("accept-dec-006-007"), it returned decisions DEC-006 and DEC-007 to `proposed`, with empty acceptance fields, until the required acceptance is actually evidenced ([governance](https://github.com/Pick-Your-AI/pick-your-ai-datasets/blob/main/docs/GOVERNANCE.md)). All seven decisions, DEC-001 to DEC-007, are `proposed` ([`pick-your-ai-datasets/planning/decision-register.json:L77-L84`](https://github.com/Pick-Your-AI/pick-your-ai-datasets/blob/7b4622c874113367c0c4f4acbdd557ed44414c50/planning/decision-register.json#L77-L84)). The README gives no dates.

## Docs worth reading

- [README](https://github.com/Pick-Your-AI/pick-your-ai-datasets/blob/main/README.md): status and layout. It is short and plain.
- [Charter](https://github.com/Pick-Your-AI/pick-your-ai-datasets/blob/main/docs/charter.md): scope and who owns what.
- [Publication policy](https://github.com/Pick-Your-AI/pick-your-ai-datasets/blob/main/docs/PUBLICATION_POLICY.md): the record states and the six publication gates.
- [Research method](https://github.com/Pick-Your-AI/pick-your-ai-datasets/blob/main/docs/RESEARCH_METHOD.md): the "keep unknowns explicit" rules.
- [Source rights](https://github.com/Pick-Your-AI/pick-your-ai-datasets/blob/main/docs/SOURCE_RIGHTS.md).

Skip unless needed: the 73 generated files in `planning/issues/`.

## How to add the first real entry (per CONTRIBUTING)

1. Pick or open an issue. Branch as `contrib/<login>/<topic>`.
2. Use the [dataset proposal template](https://github.com/Pick-Your-AI/pick-your-ai-datasets/blob/main/templates/dataset-proposal.md) or the issue form. Add one JSON record directly in `catalog/proposals/`, matching the dataset-record schema. The validator rejects any other file types there.
3. The record must cite public sources with access dates, keep versions separate, record rights per version and per use, and start in the `candidate` state.
4. Run the four checks in the README. A PR needs approval from someone other than the author, given after the latest push.
