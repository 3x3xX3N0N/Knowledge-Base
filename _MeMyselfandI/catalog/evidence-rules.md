# Evidence rules, in plain words

> Status as of 2026-12-03 · Sources: pick-your-ai-research, pick-your-ai-applications, pick-your-ai-datasets, pick-your-ai-papers · Visibility: public

All four catalog repos share the same core rules. The wording differs from repo to repo, but the ideas match. The research repo is upstream, and the three directories follow it. Each rule below links to where it is defined.

## 1. Unknown is not "no"

If nobody has checked a fact, it is **Unknown**. It never becomes false, zero, "unsupported" or "incompatible". Marking something **Unsupported** needs explicit negative evidence that someone has checked. A feature missing from a vendor page is Unknown. A check that failed is also Unknown. A missing price is unknown, never zero. In the builder this also means "unknown is not compatible": an unchecked pairing is not shown as working.
Defined in: [research vision](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/docs/vision.md) (Principles), [applications research method](https://github.com/Pick-Your-AI/pick-your-ai-applications/blob/main/docs/RESEARCH_METHOD.md#unknown-never-becomes-false-or-zero), [datasets research method](https://github.com/Pick-Your-AI/pick-your-ai-datasets/blob/main/docs/RESEARCH_METHOD.md) (rule 4), [research price proposals](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/pricing/proposals/README.md).

## 2. Source-checked is not verified

- **Source-checked** means someone read the claim against its cited source on a recorded date.
- **Verified** means someone reproduced the claim or confirmed it from independent evidence.
- **Vendor docs alone never make a claim verified.**

So new source-checked claims are stored as `unverified`. All 407 provenance entries in the research catalog proposals are `unverified`. Some older entries were labelled `verified` under an earlier, looser rule. Do not trust that label without reading the claim note.
Defined in: [T0 catalog data sources: evidence grades](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/research/T0-configuration/catalog-data-sources.md#evidence-grades-and-labels) and [mapping to v1](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/research/T0-configuration/catalog-data-sources.md#mapping-evidence-labels-to-frozen-v1), [research workflow](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/docs/RESEARCH_WORKFLOW.md#formats-and-unknowns), [application contract](https://github.com/Pick-Your-AI/pick-your-ai-applications/blob/main/docs/APPLICATION_CONTRACT.md).

## 3. Evidence types stay separate

Evidence is graded per claim, not per source. The grades are primary documentation, vendor claim, independent measurement and estimate. Feature claims use four labels: **Exercised** (we ran it), **Documented** (the vendor says so), **Unsupported** and **Unknown**. In the papers repo, "cites" never means "supports", and "has code" does not mean "reproduced".
Defined in: [T0 catalog data sources](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/research/T0-configuration/catalog-data-sources.md#evidence-grades-and-labels), [applications research method](https://github.com/Pick-Your-AI/pick-your-ai-applications/blob/main/docs/RESEARCH_METHOD.md#feature-matrix-states), [papers research method](https://github.com/Pick-Your-AI/pick-your-ai-papers/blob/main/docs/RESEARCH_METHOD.md#evidence-grades-and-confidence).

## 4. Dates, not expiry

Facts tied to a version, such as a spec at a given release, do not go stale. Current-state facts, such as prices, availability and terms, are shown "as of <checked date>". There is **no automatic expiry** (TTL): an old fact does not become false, and it does not become verified either.
Defined in: [T0 catalog data sources: freshness](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/research/T0-configuration/catalog-data-sources.md#freshness), [application contract](https://github.com/Pick-Your-AI/pick-your-ai-applications/blob/main/docs/APPLICATION_CONTRACT.md).

## 5. Merged is not published (the publication gate)

Getting a record merged into git makes it reviewed research. It does not make the record publishable. Publication is a separate gate, and roughly these conditions must all hold:

- usage rights are recorded per source, per field and per use (display, cache, export, API, commercial);
- someone other than the author has reviewed it;
- the consuming repo (for example the website) has accepted it.

Records that are **withheld** can never be released. Datasets uses the states candidate → withheld/eligible → published, plus withdrawn.

Today no record in any of the four repos has passed this gate.
Defined in: [research publication eligibility handoff](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/docs/PUBLICATION_ELIGIBILITY_HANDOFF.md), [datasets publication policy](https://github.com/Pick-Your-AI/pick-your-ai-datasets/blob/main/docs/PUBLICATION_POLICY.md), [papers publication rights](https://github.com/Pick-Your-AI/pick-your-ai-papers/blob/main/docs/PUBLICATION_RIGHTS.md), [application contract](https://github.com/Pick-Your-AI/pick-your-ai-applications/blob/main/docs/APPLICATION_CONTRACT.md).

## 6. Passing checks is not proof

The validators check that a record has the right shape, references and dates. They do not fetch sources, check rights, prove claims or confirm freshness. Human review does that.
Defined in: [research workflow: validation](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/docs/RESEARCH_WORKFLOW.md#validation), [datasets research method](https://github.com/Pick-Your-AI/pick-your-ai-datasets/blob/main/docs/RESEARCH_METHOD.md), [papers README](https://github.com/Pick-Your-AI/pick-your-ai-papers/blob/main/README.md).

## 7. Never invent a value

Do not invent a value to satisfy a schema. Keep incomplete findings in notes. Synthetic examples belong in `examples/` or `tests/` and never count as entries.
Defined in: [research README](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/README.md), [research method](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/docs/RESEARCH_METHOD.md).

## 8. Coverage needs a stated denominator

Do not claim "we cover X% of all AI apps, papers or datasets". Coverage is counted only against a declared, bounded survey, with its blind spots listed.
Defined in: [applications coverage ledger](https://github.com/Pick-Your-AI/pick-your-ai-applications/blob/main/coverage/README.md), [papers taxonomy](https://github.com/Pick-Your-AI/pick-your-ai-papers/blob/main/docs/TAXONOMY.md).
