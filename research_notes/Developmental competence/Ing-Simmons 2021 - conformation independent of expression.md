# Ing-Simmons et al. 2021 — Chromatin conformation is independent of dorsoventral gene expression

**Citation.** Ing-Simmons E, Vaid R, Bing XY, Levine M, Mannervik M, Vaquerizas JM. "Independence of chromatin conformation and gene regulation during Drosophila dorsoventral patterning." *Nature Genetics* 53 (2021), 487–499. [DOI](https://doi.org/10.1038/s41588-021-00799-x) · [PubMed 33795866](https://pubmed.ncbi.nlm.nih.gov/33795866/) · PMC8035076
**Read.** Full text and complete figure legends via PubMed Central. Figure images were not retrievable.

## System
*Drosophila* maternal-effect mutants that convert the whole embryo to one dorsoventral fate: *gd⁷* (dorsal ectoderm), *Toll^rm9/rm10^* (neuroectoderm), *Toll^10B^* (mesoderm). H3K27ac and H3K27me3 ChIP-seq at 2–4 h; scRNA-seq of 16,790 cells at 2.5–3.5 h; Hi-C at **2 kb resolution** in all three mutants plus control at late nc14.

## What was measured
- A stringent tissue-specific enhancer set, each required to be enriched in one genotype against **both** others: **302** gd⁷-specific, **235** Toll^rm9/rm10^-specific, **337** Toll^10B^-specific H3K27ac regions, each depleted of H3K27me3 in the genotype where it was active.
- Developmental genes sit with their enhancers in self-interacting domains **larger** than other domains (mean **94 kb vs 66 kb**, P < 2.22 × 10⁻¹⁶) and overlapping genomic regulatory blocks; housekeeping genes sit at boundaries and in small domains.
- scRNA-seq confirmed the mutants genuinely lose specific cell fates, while also showing substantial residual heterogeneity.
- **The central negative result.** Compartment strength (saddle plots), aggregate domain strength, aggregate loop strength and contact-probability decay P(s) were all **similar across genotypes** (Fig. 3). A genome-wide structural-similarity comparison (CHESS, 5 kb resolution, 500 kb windows) found **no association between differential gene expression and differential chromatin structure** (Fig. 4a–c). The few regions that did differ traced to **balancer-chromosome rearrangements**, not to differentially expressed genes.

## What it cannot show
A single narrow window (late cellular blastoderm) in a species whose domains are small. Hi-C on whole embryos averages over cells, so cell-level differences could be hidden — though the mutants are largely fate-converted, which is the design's strength. Fate conversion is incomplete, as their own scRNA-seq shows. Absence of detected difference at 5 kb windows is not proof of absence at finer scales, and the comparison is of structure, not of any single enhancer's contact.

## Why it matters for this perspective
The authors' own framing is the useful one: tissue-specific conformation is **not necessary** for tissue-specific expression; conformation acts as a **scaffold that facilitates expression once enhancers become active**. That is a precise statement of the permissive model, and it is the null hypothesis the competence claim has to beat. Note that "scaffold that facilitates" is not the same as "irrelevant" — it is compatible with folding setting which genes *could* respond while something else decides which ones do.
