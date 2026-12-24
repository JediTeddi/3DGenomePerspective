# Developmental competence — paper summary chunks

One file per paper. Each records the system, the measurements with numbers, which figures carry the
claim, what the study cannot show, and why it matters for the perspective. Written from **full text
plus complete figure legends**, not abstracts.

## Figure access

PMC serves figure images from a separate CDN host, and during this round of reading it began
returning a bot-check interstitial to scripted requests. **Only one figure image was retrieved and
viewed directly: Pollex 2024, Figure 2.** Every other chunk was written from the full text and the
complete figure legends, which carry the panel-level numbers. Each file says so in its *Read* line.

## Covered

| Paper | Claim it carries | Full text |
|---|---|---|
| Wang 2015 | Competence is written in enhancer chromatin; no 3D data at all | yes |
| Peric-Hupkes 2010 | Silent genes leaving the lamina are "unlocked" for the next step | yes |
| Crispatzu 2021 | Poised-enhancer topology is real in the E6.5 epiblast; PcG/Trithorax, not cohesin | yes |
| Pachano 2021 | Orphan CpG islands decide which silent promoter responds, via contacts | yes |
| Rubin 2017 | Pre-established and gained contacts coexist; neither exists in hESC | yes |
| Pollex 2024 | Topology is permissive at specification, instructive at differentiation | yes + Fig. 2 image |
| Ing-Simmons 2021 | Tissue-specific conformation is not necessary for tissue-specific expression | yes |
| Chen 2024 | In mouse embryos only 13.3% of E–P contacts are invariant; the rest rise on activation | yes |
| Ni 2025 (preprint) | Removing folding alone blocks induction while priming stays intact | yes |
| Bleckwehl 2021 | Competence differs between states with identical silent transcriptomes, via H3K4me1 | yes |

## Still to read in full — do not cite from the abstract

Full text was unavailable through PubMed Central for these. They are **not** summarized here rather
than being summarized from their abstracts. Each is listed with its DOI number and a PubMed link so
the record can be reached directly.

**Cruz-Molina et al. 2017.** "PRC2 facilitates the regulatory topology required for poised enhancer
function during pluripotent stem cell differentiation." *Cell Stem Cell* 20 (2017), 689–705.e9.
DOI: `10.1016/j.stem.2017.02.004` — [DOI](https://doi.org/10.1016/j.stem.2017.02.004) ·
[PubMed 28285903](https://pubmed.ncbi.nlm.nih.gov/28285903/). No PMCID.
Also deposited as a metadata-only record at DIGITAL.CSIC,
[hdl.handle.net/10261/174515](https://digital.csic.es/handle/10261/174515).
The primary poised-enhancer paper, and the one the perspective leans on hardest: CRISPR deletions
show poised enhancers are necessary for inducing anterior neural regulators, and 4C-seq shows the
contacts are already present in ESCs in a PRC2-dependent manner.

**Access routes tried and ruled out** (checked 2026-12-24):
- *PubMed Central* — no PMCID; the NCBI ID converter returns none, so there is no author manuscript.
- *Europe PMC* — record found, but `isOpenAccess=N`, `inEPMC=N`, `hasPDF=N`, and the only full-text
  URL is marked "Subscription required". The Annotations API reports text-mined terms from the
  **title and abstract only**, confirming Europe PMC holds no body text.
- *DIGITAL.CSIC* — the record exists but its sole bitstream is `accesoRestringido.pdf` (15 kB), the
  repository's restricted-access placeholder, not the article. Expected: the work was done at CMMC
  Cologne, before Rada-Iglesias moved to IBBTEC/CSIC.
- *Preprint* — none. A Europe PMC title-and-author search returns no preprint record.
- *Publisher (cell.com)* — returns a Cloudflare challenge to any non-JavaScript client. Not pursued
  further: rendering past that interstitial would be working around an access control on a
  subscription journal, whatever Cell Press's general twelve-month free-access policy says.

This paper needs institutional access to Cell Press. Until then no specific number from it should be
quoted; the perspective currently cites it only for claims its abstract states outright.

**Nocente et al. 2026.** "Poising and connectivity of emergent human developmental enhancers in the
transition from naive to primed pluripotency." *Cell Reports* 45 (2026), 117402.
DOI: `10.1016/j.celrep.2026.117402` — [DOI](https://doi.org/10.1016/j.celrep.2026.117402) ·
[PubMed 42250221](https://pubmed.ncbi.nlm.nih.gov/42250221/). No PMCID.
Already cited in the Introduction (footnote 6). The human naive-to-primed counterpart of the
poised-enhancer work, with PE-targeted Capture Hi-C and PROTAC degradation of PRC2. The citation
stands, but no claim should be built on it until the full text is read.

**Lee et al. 2026.** "Postmitotic transcription and 3D regulation show locus-specific and
differentiation-specific sensitivity to cohesin depletion." *Nature Genetics* 58 (2026), 892–902.
DOI: `10.1038/s41588-026-02556-4` — [DOI](https://doi.org/10.1038/s41588-026-02556-4) ·
[PubMed 41974992](https://pubmed.ncbi.nlm.nih.gov/41974992/). No PMCID.
Already cited in the Introduction (footnote 11). Directly relevant to the competence argument — it
reports which genes are cohesin-sensitive during mitotic exit and differentiation — but only the
abstract has been read.

## Convention for unretrievable references

Where full text cannot be retrieved, the reference is recorded with its **DOI number plus a PubMed
link to the publication**, so it can be followed up directly rather than silently dropped or cited
from an abstract.
