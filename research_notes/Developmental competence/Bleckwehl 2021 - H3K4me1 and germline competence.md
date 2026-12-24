# Bleckwehl et al. 2021 — H3K4me1 persistence at incompletely decommissioned enhancers safeguards germline competence

**Citation.** Bleckwehl T, Crispatzu G, Schaaf K, et al. (Rada-Iglesias A). "Enhancer-associated H3K4 methylation safeguards in vitro germline competence." *Nature Communications* 12 (2021), 5771. [DOI](https://doi.org/10.1038/s41467-021-26065-6) · [PubMed 34599190](https://pubmed.ncbi.nlm.nih.gov/34599190/) · PMC8486853
**Read.** Full text and complete figure legends via PubMed Central. Figure images were not retrievable.

## System
Mouse ESC → EpiLC (formative, **germline competent**) → PGCLC, with EpiSC (primed, **not competent**) as the matched negative state. This is the ideal competence comparison: two pluripotent states in which the germline program is equally silent, yet only one can be induced. scRNA-seq, ChIP-seq (H3K4me1/2, H3K27ac), ATAC-seq, WGBS, CRISPR enhancer deletions, and MLL3/4 catalytically inactive cells.

## What was measured
- scRNA-seq of 2,782 cells across the protocol. Day-2 EpiLC are **transcriptionally homogeneous** with the lowest transcriptional noise of any stage (P < 2.2 × 10⁻¹⁶) — no residual naive subpopulation, no precocious germline induction. Competence is therefore **not** explained by a rare pre-primed subpopulation.
- **389 PGCLC genes** defined by scRNA-seq; **415 PGCLC enhancers** linked by ESC capture Hi-C to **216** of them. CRISPR deletion of individual enhancers (*Esrrb*, *Klf5*, *Lrrc31/34*, three at *Prdm14*) reduced target expression and PGCLC yield, validating the set.
- Many PGCLC enhancers are active in ESC, lose H3K27ac in EpiLC, and reactivate in PGCLC. In **competent EpiLC** they **partly retain H3K4me1**, stay accessible and remain responsive to transcriptional activators; in **non-competent EpiSC** they are further decommissioned (H3K4me1 lost, CpG methylation gained).
- **The causal test.** MLL3/4 catalytically inactive cells (dCD, dCT) lose H3K4me1 globally, with only mild H3K27ac reduction and **essentially unchanged gene expression** in ESC, EpiLC and EpiSC — yet PGCLC differentiation was significantly impaired. scRNA-seq of day-4 embryoid bodies: the PGCLC cluster held **162 WT cells (11.4% of all WT cells) versus 8 dCD cells (0.5%)**. Among *Prdm1*/*Dppa3*⁺/*Klf4*⁻ cells, **91% of WT** sat in the PGCLC cluster while **61% of dCD** sat in clusters with no defined identity.
- MLL4-only catalytic mutants (4CT) showed no defect, consistent with MLL3/MLL4 redundancy. Deleting *Otx2* extends competence, but **dCD *Otx2*⁻/⁻ cells were still impaired**, placing H3K4me1 downstream.
- The authors' own conclusion is deliberately modest: H3K4me1 **facilitates rather than is essential for** enhancer reactivation and robust induction.

## What it cannot show
An in vitro PGCLC system. The catalytic mutants may have effects beyond H3K4me1 loss, and the defect could in part arise in ESC or in the surrounding extraembryonic-like cells, which the authors acknowledge. Gene expression changes in the mutant are moderate even where differentiation fails. 3D contacts were not measured here; the link from H3K4me1 to long-range contacts is cited from other work.

## Why it matters for this perspective
This is the control case the competence argument most needs. Two states, the same silent transcriptome, different competence — and the difference is explained by **enhancer histone state**, with no folding term required. Any claim that chromosome folding stores competence has to show it adds predictive value over H3K4me1 retention at exactly this kind of comparison. The study also supplies a competence readout that is quantitative and cellular (11.4% versus 0.5%) rather than a population average.
