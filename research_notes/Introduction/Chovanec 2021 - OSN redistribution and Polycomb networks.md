# Chovanec et al. 2021 — Enhancer contacts follow OCT4/SOX2/NANOG, and primed cells build a Polycomb network

**Citation.** Chovanec P, Collier AJ, Krueger C, Várnai C, Semprich CI, Schoenfelder S, Corcoran AE, Rugg-Gunn PJ. "Widespread reorganisation of pluripotent factor binding and gene regulatory interactions between human pluripotent states." *Nature Communications* 12 (2021), 2098. [DOI](https://doi.org/10.1038/s41467-021-22201-4) · [PubMed 33828098](https://pubmed.ncbi.nlm.nih.gov/33828098/) · PMC8026613.
**Read.** Full text and complete figure legends, via PubMed Central. Figure images not retrieved.

## System
Isogenic human naive (t2iL+PKCi) and primed (TeSR-E8) PSCs. Hi-C plus promoter capture Hi-C on **22,101 promoters**, with ChromHMM chromatin states, DNA methylation, RNA-seq, ChIP-seq for OCT4, SOX2 and NANOG, and 3D DNA FISH. The authors also built *Canvas*, a network representation in which each node is a HindIII fragment (~4 kb) and each edge a significant interaction.

## What was measured
- **75,091** significant cis-interactions in naive and **83,782** in primed; **39,360 shared** — just under half. So within Ji's preserved structural framework, slightly more than half the promoter contacts differ between states.
- TADs agree with Ji: **70% shared**. But boundary insulation is **15% stronger in primed** (0.80 → 0.92), so the framework is not quite as static as a shared/not-shared count suggests.
- Primed cells gain long-range structure. Sub-networks are consistently larger in primed; long-range (>1 Mb) contacts called independently by HiCCUPS number **889 in primed against 480 in naive**, with ~2.5-fold stronger aggregate enrichment.
- **What those new long-range contacts are.** The longest contacts in naive cells join active chromatin at both ends and mostly persist into primed. The longest in primed are **bivalent at both ends**, and only **37 of 1,000** were detectable in naive — they are built de novo. **98% of long-range cis-interactions involve a bivalently marked promoter.** 696 developmental genes, enriched for homeobox factors, sit in this network. 3D FISH confirmed *HOXD10/11* and *DLX1/2* are close in primed cells and not in naive.
- Most regions entering this network were **active or mixed** in naive and acquired H3K27me3 during the transition; only about a quarter already carried it.
- **The result the Introduction cites.** Only **one quarter of active enhancers are shared** between the two states. When OSN occupancy was **lost**, **74% (n = 4,294)** of that site's interactions were lost with it; when OSN was **gained**, **86% (n = 247)** of interactions were gained (P < 0.0001, χ²). Enhancer contact and pluripotency-factor binding move together.
- Super-enhancers are far more state-specific than ordinary enhancers: **85% of SE-target genes (n = 931) are cell-type-specific, only 15% shared**, against 49% of promoters sharing an ordinary enhancer contact.
- Naive-specific enhancers are decommissioned mostly by **DNA methylation** (~25% → ~90%), not by repressive histone marks. Only **75 enhancers** gained H3K27me3, and those stayed hypomethylated — among them *GATA3*, *TFAP2A*, *NEUROG1* and *TBX3*.
- TFAP2C is enriched >3-fold at naive OSN sites but **absent from the primed-specific OSN sites in naive cells**, so it does not pre-mark where OSN will go next.

## What it cannot show
Correlative throughout — no factor was degraded, so "contacts follow OSN" is an association, however tight the odds. Promoter capture sees only baited promoters, missing enhancer–enhancer contacts. Two endpoints, no time course, population average. One naive culture condition.

## Why it matters for this perspective
The Introduction's use of it is accurate and if anything understated: 74% and 86% are a much tighter coupling than "coincided with" conveys.

Its larger contribution is the other half of Ji's picture. Ji showed the structural framework is preserved; Chovanec shows that **more than half the promoter contacts inside it are not**, and that the new long-range ones in primed cells are overwhelmingly Polycomb-associated and built from scratch. That is the human counterpart of what Nocente later resolves in time, and it is the structural context the competence section's poised enhancers live in — when Nocente finds *DLX1* answering a poised enhancer while *DLX2* does not, these are the same *DLX* loci Chovanec found entering a bivalent long-range network on the way to primed.

The decommissioning result is also a quiet constraint on the competence argument: in human cells the default route to switching an enhancer off is DNA methylation, and the Polycomb route applies to a set of 75.
