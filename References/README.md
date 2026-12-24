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

## Read

All three papers previously listed as wanted were supplied as publisher PDFs on 2026-12-24 and have
been read in full with their figures. Their summary chunks are in
`research_notes/Developmental competence/`. Status checked against Europe PMC the same day.

| Paper | DOI | PubMed | Access status |
|---|---|---|---|
| Cruz-Molina et al. 2017, *Cell Stem Cell* 20, 689-705.e9 | [10.1016/j.stem.2017.02.004](https://doi.org/10.1016/j.stem.2017.02.004) | [28285903](https://pubmed.ncbi.nlm.nih.gov/28285903/) | Subscription. No PMCID, no author manuscript, no preprint. Read from a supplied PDF. |
| Nocente et al. 2026, *Cell Reports* 45, 117402 | [10.1016/j.celrep.2026.117402](https://doi.org/10.1016/j.celrep.2026.117402) | [42250221](https://pubmed.ncbi.nlm.nih.gov/42250221/) | **CC BY.** Openly licensed, simply not yet ingested by PMC or Europe PMC. |
| Lee et al. 2026, *Nature Genetics* 58, 892-902 | [10.1038/s41588-026-02556-4](https://doi.org/10.1038/s41588-026-02556-4) | [41974992](https://pubmed.ncbi.nlm.nih.gov/41974992/) | Subscription, no PMCID. Read from a supplied PDF. |

## Wanted

Nothing outstanding for the competence section. Add rows here as new papers are cited but cannot be
read in full, recording the **DOI number and a PubMed link** in each case.
