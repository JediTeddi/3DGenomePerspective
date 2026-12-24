# Pachano et al. 2021 — Orphan CpG islands make distal enhancers responsive and set which promoter answers

**Citation.** Pachano T, Sánchez-Gaya V, Ealo T, et al. (Rada-Iglesias A). "Orphan CpG islands amplify poised enhancer regulatory activity and determine target gene responsiveness." *Nature Genetics* 53 (2021), 1036–1049. [DOI](https://doi.org/10.1038/s41588-021-00888-x) · [PubMed 34183853](https://pubmed.ncbi.nlm.nih.gov/34183853/) · PMC7611182
**Read.** Full text and complete figure legends via PubMed Central. Figure images were not retrievable.

## System
Mouse ESC differentiated to anterior neural progenitor cells (AntNPC). The objects of study are **poised enhancers (PE)** — H3K4me1⁺, p300⁺, accessible, H3K27ac⁻, Polycomb-bound — and the **orphan CpG islands (oCGI)** next to them. The design is a **modular knock-in**: insert a PE's parts separately into a defined TAD at a chosen distance from a chosen silent promoter, then differentiate and measure induction.

## What was measured
- **60–80%** of PEs lie within 3 kb of a biochemically defined CGI (CAP-CGI / non-methylated island).
- **Loss of function at the endogenous locus.** Deleting the oCGI of PE *Sox1*(+35 kb) had no effect in ESC but reduced *Sox1* in AntNPC **>2-fold**; 4C-seq showed the deletion reduced PE–*Sox1* contacts.
- **Gain of function.** Inserting TFBS, oCGI, or TFBS+oCGI ~100 kb from the silent, CGI-rich *Gata6* promoter: in AntNPC, **TFBS+CGI induced *Gata6* ~50-fold**, **TFBS alone ~7-fold**, and **CGI alone not at all**. Reproduced in the *Foxa2* TAD and with a second enhancer, PE *Wnt8b*(+21 kb).
- **An artificial CGI worked too**, so it is CpG-richness itself, not conserved TF motifs within the oCGI.
- **It changes how many cells respond.** Immunofluorescence: GATA6 was induced in ~**50%** of AntNPCs with TFBS+CGI and ~**60%** with TFBS+artificial CGI, while TFBS alone gave weak, heterogeneous expression and CGI alone none. No premature induction — *Gata6* stayed off until day 4, matching endogenous *Sox1* timing.
- **The mechanism is not local activation.** H3K27ac and p300 at the insert were comparable with TFBS alone and with TFBS+CGI. What the oCGI added was **>20-fold higher eRNA**, strong RNAP2 and Mediator recruitment, **Polycomb** (H3K27me3, H2AK119ub, SUZ12, CBX7, PHC1, RING1B), and, by 4C-seq, **PE–*Gata6* contacts that formed only with TFBS+CGI**.
- **The target promoter decides.** The same constructs inserted 100 kb from *Gria1* (CpG-poor, methylated, no Polycomb) induced nothing — no eRNA, no RNAP2/MED1, no contacts. Adding a single promoter CGI to *Gria1* was **not sufficient**. But inserting the PE **380 bp** upstream of the *Gria1* TSS **did** induce it: the promoter can respond, just not at a distance. In the *Sox7*/*Rp1l1* TAD, an insert 24 kb from both TSSs strongly induced *Sox7* (CGI cluster) and not *Rp1l1* (no CGI).

## What it cannot show
Ectopic insertions at a handful of chosen sites in one differentiation system; genome-wide generality is inferred, not measured. Contacts are 4C-seq population averages, so "contact formed" and "Polycomb recruited" are confounded — the study cannot separate the tether from the chromatin state that builds it. The fraction-of-cells readout is immunofluorescence in a heterogeneous culture. Whether the same logic holds in vivo is addressed by a companion study, not here.

## Why it matters for this perspective
This is the strongest **causal** evidence that a genetically encoded feature determines **which silent promoter can respond to a distal element**, and that it operates through contact formation rather than through local enhancer activation. It converts the competence question from a correlation into a design: swap promoter CpG content, hold enhancer activity constant, and the response changes. Two specifics are directly usable as predictions — the oCGI raises the **fraction of responding cells** rather than the timing, and the effect is **distance-dependent** (nothing at 100 kb, full response at 380 bp). Both are what a model in which folding sets availability rather than instruction would predict.
