# Frozen dictionary

The shared vocabulary of Pick Your AI. Future agents and tools look up a word here and get one stable concept ID.

| File | What |
|---|---|
| `upper.json` | Upper (merged) ontology: the 16 top classes (`upper.*`) from the org-wide vocabulary run (Knowledge-Base#5) |
| `terms.json` | Concepts (`term.<area>.<thing>`), seeded from the research#544 glossary v0.1 draft, same SKOS shape |
| `epics.json` | Tracker and epic issue numbers the handback workflow ticks |
| `../vocab/<repo>.yaml` | Each repo's hand-back: index, glossary terms, freeze requests, codeowners |

## Rules (enforced by `.github/workflows/dictionary-gate.yml`)

- IDs are unique, references (`broader`, `not_to_confuse_with`, `deprecated_by`) resolve.
- `status` is `draft`, `frozen` or `deprecated`. A **frozen** concept never changes and is never removed. To retire a
  meaning, set `status: deprecated` plus `deprecated_by: <new id>` and add the new concept. Nothing else may change.
- Labels are never identifiers: one word may label several concepts. The check reports such labels (and concepts
  not yet under an upper class) without failing.
- Hand-back files must name the lead, link the repo's five issues (index, glossary, codeowners, dictionary, llms) and
  attach every term to an `upper.*` class.

Run locally: `pip install pyyaml && python3 scripts/check_dictionary.py --base origin/main`

## Flow

1. Each repo has five issues (index, glossary, codeowners, dictionary, llms) linked from the matching epic here (#6 #7 #8 #9 #11, roadmap #10).
2. The lead (and any agents they run) fills `vocab/<repo>.yaml` from `vocab/_template.yaml` and opens a PR.
3. Merging it with `handback: ready` checks the ball back: the handback workflow ticks the repo on the tracker and epics.
4. Once all repos are back, the Roadmap epic converges the hand-backs into a dictionary version; concepts the leads
   asked to freeze move to `frozen`, and from then on the gate keeps them fixed.

Licence: CC0-1.0.
