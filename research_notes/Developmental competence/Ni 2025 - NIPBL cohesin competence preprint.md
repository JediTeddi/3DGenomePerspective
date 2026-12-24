# Ni et al. 2025 (preprint) — NIPBL-mediated folding translates enhancer priming into activation

**Citation.** Ni Z, Ma X, Do SC, Cheng L, Glenn RA, Vierbuchen T, Pertsinidis A. "NIPBL-mediated 3D genome folding translates enhancer priming into gene activation and safeguards lineage fidelity during embryonic transitions." *bioRxiv* (2025). [DOI](https://doi.org/10.64898/2025.12.30.686824) · [PubMed 41509465](https://pubmed.ncbi.nlm.nih.gov/41509465/) · PMC12776323
**Status.** ⚠️ **Preprint — not peer reviewed.** Cite as such.
**Read.** Full text and complete figure legends via PubMed Central. Figure images were not retrievable.

## System
Mouse naive ESC → EpiLC → EpiSC → germ layers (neuroectoderm, mesoderm, definitive endoderm). The central tool is a **NIPBL dTAG degron**, chosen to separate cohesin's architectural role from its cell-cycle role: a RAD21 degron produced lagging chromosomes, whereas **96%** of NIPBL-depleted cells segregated normally. Combined with Hi-C, scMultiome, MS2/MCP live transcription imaging, LacO/TetO live locus tracking and OligoPAINT super-resolution FISH.

## What was measured
- NIPBL depletion is maximal by 4 h. Hi-C: compartmentalization **strengthened**; intra-TAD contacts and loops **weakened** — **6,054 of 8,451 loops (72%)** reduced, 52 (0.6%) increased.
- Across cell types, **76%** of TAD boundaries were unchanged ESC→EpiSC and **74%** EpiSC→DE, but **65–77% of loops were cell-type-unique** — boundaries are shared, loops are not.
- **Pluripotency maintenance.** ESC colonies persisted; *Klf4* and *Tbx3* fell, *Sox2* was unchanged; reversible on dTAG washout. Live imaging separated the kinetic parameters: NIPBL loss reduced **burst probability** of *Klf4* by **>4-fold** and *Tbx3* by **>2-fold**, with *Sox2* only mildly affected, while burst **amplitude and duration** shifted only ~10–15%. Virtual 4C and live distance tracking matched: *Klf4* and *Tbx3* enhancer–promoter contacts weakened and *Klf4* E–P distance increased, while *Sox2*–SCR did not. After mitosis, *Sox2* reactivation burst probability fell ~3-fold, with the effect fading once the gene was fully reactivated.
- **Lineage activation.** At *Pou3f1* (EpiLC), a distal enhancer ~200 kb upstream is required for activation. OligoPAINT median E–P distance: **395 nm (ESC) → 301 nm (24 h EpiLC) → 281 nm (48 h EpiLC)**. NIPBL depletion added **+117 nm at 48 h but not at 24 h**, matching exactly when *Pou3f1* became NIPBL-sensitive.
- **Endoderm is the most sensitive lineage.** DE gave the lowest correlation with control (R = 0.86, vs 0.93 mesoderm, 0.95 neuroectoderm). SOX17⁺/GATA6⁺ cells were markedly reduced; instead cells arrested in an abnormal primitive-streak-like state, FOXA2⁺/LHX1⁺ but failing to upregulate *Otx2* and *Cer1*. OligoPAINT in those cells: median E–P distance increased by **+55 nm at *Otx2*** and **+110 nm at *Foxa2***.
- **The decisive control.** scMultiome showed that chromatin **accessibility of those distal enhancers and their promoters was not changed** by NIPBL depletion. Priming was intact; what failed was the folding that brings primed elements together.
- A second, separable role: preventing ectopic de-repression of lineage-inappropriate genes.

## What it cannot show
A preprint without peer review. NIPBL has cohesin-independent functions, including at promoters, so "cohesin-mediated" is an interpretation rather than a demonstration. Acute degron depletion is not the physiological condition. Distances are medians over populations of alleles, and 55–117 nm shifts, while significant, are modest relative to the spread. In vitro differentiation.

## Why it matters for this perspective
This is the closest thing in the literature to the experiment the competence question demands: a perturbation that **leaves enhancer priming intact and removes only the folding**, then asks whether the gene can still be induced. The answer here is that it cannot, at a defined subset of genes. The per-gene heterogeneity (*Klf4* yes, *Sox2* no) and the stage-specificity at *Pou3f1* (48 h but not 24 h) are the honest form of the claim: folding is required at **some** genes at **some** stages, not as a general rule. Burst probability rather than amplitude is the affected parameter, which is a concrete, testable signature.
