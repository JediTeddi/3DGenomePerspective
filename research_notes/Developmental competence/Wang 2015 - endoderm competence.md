# Wang et al. 2015 — Epigenetic priming of enhancers predicts developmental competence

**Citation.** Wang A, Yue F, Li Y, et al. "Epigenetic priming of enhancers predicts developmental competence of hESC-derived endodermal lineage intermediates." *Cell Stem Cell* 16 (2015), 386–399. [DOI](https://doi.org/10.1016/j.stem.2015.02.013) · [PubMed 25842977](https://pubmed.ncbi.nlm.nih.gov/25842977/) · PMC4478079
**Read.** Full text and complete figure legends via PubMed Central. Figure images were not retrievable.

## System
Human ESCs (CyT49) differentiated stepwise with >90% purity at each stage: hESC → definitive endoderm (DE) → primitive gut tube (GT) → posterior foregut (FG) → pancreatic endoderm (PE). ChIP-seq for H3K4me1 and H3K27ac at all five stages, GRO-seq for nascent transcription, FOXA1/FOXA2 and PDX1 ChIP-seq, shRNA knockdowns.

## What was measured
- **119,795** enhancers across the five stages. H3K4me1 alone = poised; H3K4me1 + H3K27ac = active. GRO-seq confirmed the split: active enhancers produced significantly more eRNA and their target genes had higher nascent and steady-state RNA (Fig. 1D–F).
- K-means clustering gave three categories (Fig. 2A): stage-restricted active, **poised but never active (66% of all enhancers)**, and constitutively active.
- Pancreatic enhancers accumulated H3K4me1 **before** H3K27ac, with the largest H3K4me1 gain at the **DE→GT transition** (Fig. 2E,F) — before any pancreas-inductive signal.
- Poised clusters P3/P4, which gain H3K4me1 at DE→GT, were significantly enriched among enhancers later active in endoderm-derived tissues (islet, liver, lung, pancreas, small bowel; Fig. 3F,G). Clusters P1/P2, poised earlier, were not.
- **The competence experiment (Fig. 4A–D).** DE and GT cells were given pancreas-inductive (RA, cyclopamine, noggin; 2 days), lung-inductive (CHIR, FGF, KGF, BMP, RA; 3 days) or liver-inductive (BMP, FGF; 3 days) cues. Only GT cells responded, inducing PDX1/PROX1/SOX9, SOX2/NKX2.1, and AAT/transferrin/AFP respectively. DE cells did not.
- **55%** of enhancers specific to GT-derived hepatic cells came from poised clusters P3/P4 (Fig. 4F).
- FOXA1/FOXA2 occupied **34.8%** (1,943/5,581) of pancreatic enhancers at the GT stage before activation, against 2.8% expected by chance (Fig. 5C). PDX1 bound **44.7%** after induction (Fig. 5D). FOXA1 knockdown reduced pancreatic markers but did **not** reduce H3K4me1 (Fig. 5F); PDX1 knockdown reduced H3K27ac at PDX1-bound enhancers (Fig. 5G,H).
- **25.5%** (3,427/13,422) of enhancers active in human cadaveric islets were already poised at the PE stage (Fig. 6A).

## What it cannot show
No chromosome conformation was measured anywhere in this study. The link between the poised state and competence is a correspondence in timing plus a functional response assay, not a perturbation of the poised state itself. Competence was read as population-level marker induction, not clonally. The FOXA1 knockdown achieved only ~2-fold mRNA reduction, and FOXA2 could compensate. The authors note explicitly that promoter bivalency cannot explain the timing, because developmental promoters are already bivalent in pluripotent cells.

## Why it matters for this perspective
This is the reference account of developmental competence, and it explains competence **without invoking 3D genome organization at all**. Any claim that folding encodes competence has to add predictive value on top of enhancer chromatin state. It also supplies the right experimental design: equally silent lineages, a defined inductive cue, and a measured response.
