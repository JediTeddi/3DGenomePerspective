# Local copies of journal articles

PDFs in this folder are **not committed**. `.gitignore` excludes `/References/*.pdf` deliberately:
these are publisher PDFs under copyright, and pushing them to a public GitHub repository would
redistribute them.

That has a consequence for cloud sessions: a PDF dropped in here **does not reach a cloud session
through git**, because git never carries it. To have Claude read one, attach the file to a message in
the conversation instead.

## Naming

Follow the pattern already in use: `Author, Firstname et al (Journal Year).pdf` — for example
`Lee, UkJin et al (Nat Genetics 2026).pdf`.

## Wanted

Papers the project cites but has not been able to read in full. Access status checked 2026-12-24
against Europe PMC; see `research_notes/Developmental competence/README.md` for the routes ruled out.

| Paper | DOI | PubMed | Status |
|---|---|---|---|
| Cruz-Molina et al. 2017, *Cell Stem Cell* 20, 689–705.e9 | [10.1016/j.stem.2017.02.004](https://doi.org/10.1016/j.stem.2017.02.004) | [28285903](https://pubmed.ncbi.nlm.nih.gov/28285903/) | Subscription. No PMCID, no author manuscript, no preprint. Needs institutional access. |
| Nocente et al. 2026, *Cell Reports* 45, 117402 | [10.1016/j.celrep.2026.117402](https://doi.org/10.1016/j.celrep.2026.117402) | [42250221](https://pubmed.ncbi.nlm.nih.gov/42250221/) | **CC BY.** Freely available from the publisher; simply not yet ingested by PMC or Europe PMC. |
| Lee et al. 2026, *Nature Genetics* 58, 892–902 | [10.1038/s41588-026-02556-4](https://doi.org/10.1038/s41588-026-02556-4) | [41974992](https://pubmed.ncbi.nlm.nih.gov/41974992/) | Subscription, no PMCID. A local copy is already named in `.gitignore`. |
