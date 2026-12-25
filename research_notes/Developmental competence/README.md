# Developmental competence — paper summary chunks

These support the section now titled **Predicting activation from spatial organization**, which asks
whether the spatial organization of a silent gene predicts *when*, *where* and *how reliably* it is
activated. The folder keeps its original name; the evidence is the same, sorted by readout.

One file per paper. Each records the system, the measurements with numbers, which figures carry the
claim, what the study cannot show, and why it matters for the perspective. Written from **full text
plus figures**, never from abstracts.

## Figure access

Two routes were used. For the open-access papers, full text came through PubMed Central; PMC serves
figure images from a separate CDN host, and during this round of reading it began returning a
bot-check interstitial to scripted requests, so most of those chunks rest on the full text and the
complete figure legends, which carry the panel-level numbers. **Pollex 2024, Figure 2** was the one
image retrieved that way.

For the three subscription papers, the author of this repository supplied publisher PDFs through
institutional access, so **Cruz-Molina 2017, Nocente 2026 and Lee 2026 were read with their figure
images**. Each file's *Read* line says which applies.

## Covered

| Paper | Claim it carries | Read |
|---|---|---|
| Wang 2015 | Competence is written in enhancer chromatin; no 3D data at all | text + legends |
| Peric-Hupkes 2010 | Silent genes leaving the lamina are "unlocked" for the next step | text + legends |
| Cruz-Molina 2017 | The primary poised-enhancer paper: contacts precede activity, deletions cost 78–96% of induction, PRC2-dependent, no CTCF/cohesin | **text + figures** |
| Crispatzu 2021 | Poised-enhancer topology is real in the E6.5 epiblast; PcG/Trithorax, not cohesin | text + legends |
| Pachano 2021 | Orphan CpG islands decide which silent promoter responds, via contacts | text + legends |
| Nocente 2026 | Human naive-to-primed: contact, not distance, picks the responding gene; PRC2 as complex, not as mark | **text + figures** |
| Rubin 2017 | Pre-established and gained contacts coexist; neither exists in hESC | text + legends |
| Pollex 2024 | Topology is permissive at specification, instructive at differentiation | text + Fig. 2 image |
| Ing-Simmons 2021 | Tissue-specific conformation is not necessary for tissue-specific expression | text + legends |
| Chen 2024 | In mouse embryos only 13.3% of E–P contacts are invariant; the rest rise on activation | text + legends |
| Lee 2026 | Cohesin is dispensable for postmitotic reactivation, required for de novo activation in differentiation | **text + figures** |
| Ni 2025 (preprint) | Removing folding alone blocks induction while priming stays intact | text + legends |
| Bleckwehl 2021 | Competence differs between states with identical silent transcriptomes, via H3K4me1 | text + legends |

## What the three new readings changed

- **Nocente 2026** separates PRC2 the complex from H3K27me3 the mark: a PROTAC that degrades
  EED/EZH2/SUZ12 cuts poised-enhancer connectivity (P = 2.6 × 10⁻¹⁷) while a catalytic inhibitor
  that strips the same mark does not (P = 0.38). Any claim that these contacts are
  "H3K27me3-dependent" is wrong. Its *DLX1*/*DLX2* CRISPRa experiment — the nearer gene, same TAD,
  same signal, no contact, no response — is now the section's strongest single result.
- **Lee 2026** supplies a peer-reviewed home for the burst-probability signature that was previously
  sourced to the Ni preprint, and quantifies the permissive/instructive split: 24 genes affected
  under self-renewal against 134 under differentiation, odds ratio 16.6 for dynamically regulated
  genes.
- **Cruz-Molina 2017** turned out to carry a claim the section had attributed to Crispatzu 2021, and
  to contain a lineage prediction — anterior neural pre-wired, mesoderm and endoderm built de novo —
  that the Ni preprint's germ-layer sensitivities independently support. The closing paragraph now
  makes that argument.

## Convention for unretrievable references

Where full text cannot be retrieved, the reference is recorded with its **DOI number plus a PubMed
link to the publication**, so it can be followed up directly rather than silently dropped or cited
from an abstract. Nothing in this folder currently falls into that category.

For the record, the routes that failed for Cruz-Molina 2017 before the PDF was supplied: no PMCID
(so no author manuscript); Europe PMC holding title and abstract only, confirmed through its
Annotations API; a DIGITAL.CSIC record whose sole bitstream is a restricted-access placeholder; no
preprint; and a Cloudflare challenge at cell.com, which was not worked around.
