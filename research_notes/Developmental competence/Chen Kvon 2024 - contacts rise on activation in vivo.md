# Chen et al. 2024 — E–P interactions increase when developmental enhancers activate in vivo

**Citation.** Chen Z, Snetkova V, Bower G, et al. (Kvon EZ). "Increased enhancer–promoter interactions during developmental enhancer activation in mammals." *Nature Genetics* 56 (2024), 675–685. [DOI](https://doi.org/10.1038/s41588-024-01681-2) · [PubMed 38509385](https://pubmed.ncbi.nlm.nih.gov/38509385/) · PMC11203181
**Read.** Full text and complete figure legends via PubMed Central. Figure images were not retrievable.

## System
Mouse embryos at **E11.5**, ten tissues (forebrain, midbrain, hindbrain, neural tube, face, forelimb, hindlimb, heart, tail, trunk), two replicates each. Enhancer capture Hi-C baited on **935 VISTA enhancers with in vivo validated activity**, plus 176 promoters and **87 negative-control regions with no reproducible activity**. Backed by 3D-FISH super-resolution imaging and enhancer knockout mice.

## What was measured
- **24,657** significant interactions (17,988 enhancer-baited), ~80% within a TAD: 2,818 E–P, 5,612 E–E, 5,140 enhancer–CTCF. Median enhancer-to-target-promoter distance **~410 kb**.
- **61% of enhancers skip their neighbouring gene.** In forebrain, 52.4% of skipped genes had methylated, inaccessible promoters (80.8% mean CpG methylation at the TSS, 8-fold lower accessibility, 56-fold lower expression); the other half were accessible and expressed. Skipped promoters were **not** enriched for H3K27me3 or H3K9me3, so Polycomb and heterochromatin are not the main selectivity mechanism.
- **Activation and proximity go together.** Across 969 E–P pairs, interaction patterns correlated strongly with in vivo enhancer activity (logistic regression, P = 9.7 × 10⁻⁴⁶). Interaction frequency was higher in tissues where the enhancer is active: **1.6-fold forebrain, 1.62-fold limb, 1.62-fold face, 1.3-fold heart, 1.3-fold neural tube**; significant in 8 of 10 tissues. The same held *within* the brain.
- **Imaging agreed.** 3D-FISH showed shorter enhancer–promoter distances in active tissues at three loci (hs654–*Zic1/Zic4* P = 1.18 × 10⁻⁴; hs266–*mir9-2* P = 9.53 × 10⁻⁷; hs1431–*Snai2* P = 0.0106). Alleles closer than 250 nm: hs266–*mir9-2* **20% in forelimb → 32% in forebrain**; hs654 **20% → 28%**.
- **Prewiring is the minority.** Only **13.3%** of E–P interactions were tissue-invariant across all ten tissues. Over **85%** of invariant interactions had CTCF within 5 kb, versus under 50% of tissue-specific ones. Replacing the ZRS enhancer with *lacZ* left the invariant ZRS–*Shh* contact in place — these loops form **independently of enhancer activity**, consistent with CTCF building them.
- Enhancer deletions confirmed the contacts are functional: Δhs654 reduced *Zic4* by ~34% (P_adj_ < 9.5 × 10⁻³); deleting hs267/hs266/hs853 reduced the *mir9-2* precursor by ~64% (P_adj_ < 7.8 × 10⁻³²) with no change to the skipped *Tmem161b*.

## What it cannot show
Capture Hi-C on bulk embryonic tissue mixes cell types, which will blunt tissue-specific signal and may explain why fold changes are modest. The 1.3–1.6 fold increases are consistent averages, not switches. Direction of causality is not resolved: contacts could rise because the enhancer activated. E11.5 is one stage, after the specification window where Pollex found permissive topology.

## Why it matters for this perspective
This is the mammalian in vivo counterpart to Pollex, and it points the same way: **most enhancer–promoter contacts are not stored in advance; they appear as the enhancer turns on.** It also gives the honest number for prewiring in mammals — 13.3%, mostly CTCF-dependent and activity-independent. Any claim that the 3D genome stores competence is a claim about that minority, and about the gene-skipping specificity the study documents.
