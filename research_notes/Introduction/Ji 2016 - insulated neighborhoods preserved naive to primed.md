# Ji et al. 2016 — Differential pluripotency gene expression inside a preserved CTCF framework

**Citation.** Ji X, Dadon DB, Powell BE, Fan ZP, Borges-Rivera D, Shachar S, Weintraub AS, Hnisz D, Pegoraro G, Lee TI, Misteli T, Jaenisch R, Young RA. "3D chromosome regulatory landscape of human pluripotent cells." *Cell Stem Cell* 18 (2016), 262–275. [DOI](https://doi.org/10.1016/j.stem.2015.11.007) · [PubMed 26686465](https://pubmed.ncbi.nlm.nih.gov/26686465/) · PMC4848748.
**Read.** Full text and complete figure legends, via PubMed Central. Figure images not retrieved.

## System
Isogenic human naive and primed embryonic stem cells — the primed line is the parent from which the naive cells were derived, so genotype is controlled. Cohesin (SMC1) ChIA-PET at ~4 kb resolution, plus ChIP-seq for H3K27ac, MED1, OCT4, CTCF and H3K27me3, RNA-seq, 3D DNA FISH and CRISPR deletion of CTCF anchors.

## What was measured
- Naive: ~88 million unique paired-end tags giving **35,286** high-confidence intra-chromosomal interactions. Primed: ~125 million tags, **46,257** interactions. Saturation analysis puts the data at ~50% complete, so these are lower bounds.
- **12,987** CTCF–CTCF loops in naive cells, covering 37% of the genome and 33% of protein-coding genes; 4 kb to >800 kb, median 200 kb and one protein-coding gene per loop. **80% of the naive loops are also present in primed cells.**
- Cohesin occupies three classes of site: ~29% enhancer and promoter, ~57% CTCF without enhancer or promoter, and — in primed cells specifically — a substantial Polycomb-associated fraction absent from naive.
- The loops behave as insulated neighbourhoods: interactions starting inside a CTCF–CTCF loop almost invariably end inside it, and CRISPR deletion of the anchors at *PRDM14* and *LEFTY1* barely touched the super-enhancer-driven genes themselves but **substantially upregulated genes immediately outside the loop**. 3D FISH confirmed that deleting either anchor separates boundaries that were otherwise close.
- **The result the Introduction cites.** *KLF4* carries a super-enhancer only in naive cells and is expressed **fivefold** higher there; *OTX2* carries one only in primed cells and is expressed **tenfold** higher there. Both sit inside CTCF–CTCF structures shared between the two states (Fig. 5D–E).
- The genome-wide version of the same point: of 24,755 active enhancers, 16% are ≥2-fold stronger in naive and 26% ≥2-fold stronger in primed, yet only **125 naive-specific and 28 primed-specific CTCF–CTCF loops** exist, and **none of them contains a gene with a known role in pluripotency**.

## What it cannot show
ChIA-PET detects only cohesin-associated contacts, so anything held together another way is invisible — which matters, because Goel and Hsieh later argue that most enhancer–promoter contacts are not cohesin-dependent. The data are ~50% saturated. Population average, two states only, no time course and no perturbation of folding itself: the CRISPR deletions test the consequence of removing a boundary, not whether the preserved loops are doing anything during the transition.

## Why it matters for this perspective
This is the paper that sets up the review's central puzzle, and the Introduction cites it correctly. The structural framework is held constant while the regulatory content inside it changes — fivefold and tenfold swings in expression with the loops unchanged. The 125-versus-28 figure is the stronger form of the claim and is worth having: the loops that *do* differ between states are not the ones that matter for pluripotency.

It also establishes the baseline that everything later in the review is measured against. When Chovanec finds widespread rewiring, and Nocente finds contacts appearing and disappearing in five temporal classes, those are changes **within** the framework Ji showed to be preserved.
