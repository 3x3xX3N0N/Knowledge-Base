# Papers directory

> Status as of 2026-12-04 (code checked) · Sources: pick-your-ai-papers · Visibility: public

## What it is

[pick-your-ai-papers](https://github.com/Pick-Your-AI/pick-your-ai-papers/blob/main/README.md) plans a scholarly directory. It would link AI papers, their exact revisions, authors, labs, methods, claims, datasets and code, reproductions and corrections to the rest of Pick Your AI. A paper being listed means only that it has a recorded research status. It does not mean its conclusions are correct. "Cited", "peer reviewed", "has code" and "reproduced" are tracked as separate things. The repo uses its own scholarly contract (0.1.0), separate from the builder contract v1. It came from research issue #509.

## What exists vs planned

| | Exists | Planned |
| --- | --- | --- |
| Records | **4 arXiv metadata proposals**: exact revisions plus a one-sentence summary each. All are **withheld** from production release, and each has rights status `unknown` ([proposals](https://github.com/Pick-Your-AI/pick-your-ai-papers/blob/main/catalog/proposals/README.md)). | A full scholarly catalog |
| Graph | `research/graph.json`: 12 work/revision nodes and 8 identity links. It makes no author, affiliation or citation claims ([research README](https://github.com/Pick-Your-AI/pick-your-ai-papers/blob/main/research/README.md)). | Knowledge graph |
| Audit | [Existing references](https://github.com/Pick-Your-AI/pick-your-ai-papers/blob/main/research/EXISTING_REFERENCES.md): a 2026-10-22 snapshot of the papers already cited in the research repo (61 arXiv IDs in a sample). The counts are now dated. | |
| Plan | 165 issues (1 program, 20 epics, 144 work packages) in a 577 KB generated [BACKLOG](https://github.com/Pick-Your-AI/pick-your-ai-papers/blob/main/docs/BACKLOG.md) | |

Caveats:

- The README admits that the original enumeration "ended during item 02.05". Most of the backlog is therefore a model-proposed decomposition, not requested scope.
- The README is stale. It says the foundation is "submitted in PR #166" ([README](https://github.com/Pick-Your-AI/pick-your-ai-papers/blob/main/README.md)), but #166 was merged on 2026-10-23 and the foundation (planning files and the 4 proposals) is on main.
- The README says native assignees are empty, so no owner is recorded.
- The last commit was on 2026-11-07.

"Withheld" means held back from a production catalog release. The files are still public in git.

## Docs worth reading

- [Charter](https://github.com/Pick-Your-AI/pick-your-ai-papers/blob/main/docs/charter.md) and [research method](https://github.com/Pick-Your-AI/pick-your-ai-papers/blob/main/docs/RESEARCH_METHOD.md).
- [Publication rights](https://github.com/Pick-Your-AI/pick-your-ai-papers/blob/main/docs/PUBLICATION_RIGHTS.md): why arXiv metadata (CC0) can be used, and what "withheld" means.
- [CONTRIBUTING](https://github.com/Pick-Your-AI/pick-your-ai-papers/blob/main/CONTRIBUTING.md): the "Choose the correct contribution" table.
- [Sources](https://github.com/Pick-Your-AI/pick-your-ai-papers/blob/main/sources/README.md) and [rights notes](https://github.com/Pick-Your-AI/pick-your-ai-papers/blob/main/sources/RIGHTS_NOTES.md).

Skip unless needed: docs/BACKLOG.md (10,000+ lines, generated).

## How to contribute an entry (per CONTRIBUTING)

1. Check the backlog and existing T1, T5, T6 and market references first, so you don't create a duplicate source record.
2. Discoveries and incomplete identities go in `research/` using the [note template](https://github.com/Pick-Your-AI/pick-your-ai-papers/blob/main/templates/research-note.md). A complete metadata proposal goes in `catalog/proposals/`.
3. Keep the work, the exact revision and the published version distinct. Write an original summary with claim-level citations and access dates. Never copy abstracts or manuscripts.
4. Run the validators. The `--publication` mode is meant to fail while records are withheld. Do not weaken the gate to make it pass.
