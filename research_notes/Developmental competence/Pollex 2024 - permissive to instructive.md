# Pollex et al. 2024 — E–P interactions become instructive only at terminal differentiation

**Citation.** Pollex T, Rabinowitz A, Gambetta MC, et al. "Enhancer–promoter interactions become more instructive in the transition from cell-fate specification to tissue differentiation." *Nature Genetics* 56 (2024), 686–696. [DOI](https://doi.org/10.1038/s41588-024-01678-x) · [PubMed 38467791](https://pubmed.ncbi.nlm.nih.gov/38467791/) · PMC11018526
**Read.** Full text, complete figure legends, **and the Figure 2 image itself** (the only figure image retrievable before PMC began serving a bot check).

## System
*Drosophila* embryos. ~600 hand-picked regulatory elements with **in vivo validated, tissue-specific activity** (303 enhancers, 276 promoters, 4 both, after QC: 583 baits) — chosen for going OFF→ON or ON→OFF, so activity is known independently of the contact data. Capture-C on FACS-sorted nuclei at >95% purity: whole embryo 2–3 h, then myogenic (Mef2⁺) and neurogenic (Elav⁺) cells at 6–8 h (specification) and 10–12 h (terminal differentiation). Matched H3K27ac, CTCF, BEAF-32, Su(Hw) ChIP-seq and DHS data.

## What was measured
- **24,012** high-confidence interactions (18,252 unique). Interactions per bait rose from a **median of 1 during specification to 7 during differentiation**.
- **4,348** differential interactions (2,858 unique) and **6,853** significantly invariant ones (3,164 unique).
- **At specification, topology is largely shared between fates.** Comparing myogenic and neurogenic cells at 6–8 h gave **1,157 invariant** interactions against only **245 differential** (76 up, 169 down) — despite each lineage already expressing its own markers (Mef2, Elav).
- **At differentiation, topology diverges.** Most differential interactions arise in the 6–8 h → 10–12 h transition: 68% (794/1,165) in muscle, 74% (892/1,204) in neurons, and the great majority are **gains** (78% in muscle, 91% in neurons), added on top of the pre-existing topology. Shared invariant interactions between the two tissues fell from 1,157 at 6–8 h to 557 at 10–12 h.
- **From the Figure 2 image.** Panel c's dendrogram makes the claim visually: myoblasts and neuronal cells at 6–8 h sit at branch distances of 46.9 from their common node, while their own 10–12 h counterparts are 97.7 (neurons) and 131.3 (muscle) away. **Two different fates at specification are more alike in E–P topology than either is to its own later self.** Panel f shows the coupling appearing late: interaction clusters at 10–12 h line up with in vivo activity, DHS and H3K27ac, whereas clusters 1 and 5, which have high interaction frequency at 6–8 h, are *not* enriched for enhancers active then. Panel a shows the global trend is real but small — OFF→ON and ON→OFF baits shift interaction frequency concordantly, with large n (18,955 and 21,080 fragments) and tiny medians.
- Differences between the two modes could **not** be explained by insulator (CTCF, BEAF-32, Su(Hw)) binding.

## What it cannot show
*Drosophila*, with a compact genome and short regulatory distances; mammalian loci span far more DNA. Capture-C measures ligation frequency in a population, not physical distance in a cell. Tissue purity rests on a nuclear marker, so "myogenic" cells at 6–8 h are a specified population, not a clone. The 2–3 h blastoderm time point behaves differently and the authors flag it separately. Correlation between proximity and activity at 10–12 h is still correlation.

## Why it matters for this perspective
This is the strongest single counterweight to "folding encodes competence". If the same topology serves two different fates at the moment the fates are being chosen, topology is permissive at that stage and cannot be what distinguishes them. The study also reframes the question usefully: the mode of regulation may change with developmental stage, so a perspective should ask *when* folding is instructive rather than whether it is.
