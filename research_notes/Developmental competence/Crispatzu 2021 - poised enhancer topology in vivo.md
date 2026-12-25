# Crispatzu et al. 2021 — Poised enhancer chromatin, topology and function are conserved in vivo

**Citation.** Crispatzu G, Rehimi R, Pachano T, et al. (Rada-Iglesias A). "The chromatin, topological and regulatory properties of pluripotency-associated poised enhancers are conserved in vivo." *Nature Communications* 12 (2021), 4344. [DOI](https://doi.org/10.1038/s41467-021-24641-4) · [PubMed 34272393](https://pubmed.ncbi.nlm.nih.gov/34272393/) · PMC8285398
**Read.** Full text and complete figure legends via PubMed Central. Figure images were not retrievable.

## System
Poised enhancers (PEs) called in three in vitro pluripotent states (2i ESC, serum+LIF ESC, EpiLC) and then tested in vivo in the mouse E6.5 epiblast and chicken HH3 epiblast. H3K27me3 and H3K4me3 HiChIP in ESC, H3K27ac HiChIP in AntNPC and E10.5 brain, Hi-C in mutant epiblasts, and enhancer deletions in mouse and chicken embryos.

## What was measured
- **4,191** unique mouse PEs across the three states; **354** become active in AntNPC ("PoiAct").
- **PEs are a real in vivo feature.** In the E6.5 epiblast they show high accessibility and H3K27me3 with low H3K27ac — the same signature as in culture. **3,057** PEs were called directly in vivo; **39.7% (1,213)** overlapped the in vitro set and **41.1% (1,256)** became active in the E10.5 brain. Conversely **30.1% (1,260/4,191)** of in vitro PEs were recovered in vivo.
- PEs are more sequence-conserved than active enhancers (FC 1.86, P = 2.98 × 10⁻⁶) and than primed enhancers (FC 1.72), with conservation strongest in mammals and falling off in birds, reptiles, amphibians and fish.
- CGI overlap, PE versus active enhancer: **human 43.1% vs 9.9%**, **mouse 58.9% vs 10.9%**, **chicken 26.0% vs 9.9%** — the orphan CpG island association travels with the PE across species.
- **Topology, and which machinery builds it.** PE–bivalent promoter contacts are globally reduced on **PRC1** loss (*Ring1a*⁻/⁻ *Ring1b*^fl/fl^), with mid-range 300 kb–1 Mb loops down (FC −5.70, P = 0.026); **PRC2** (*Eed*⁻/⁻) contributes mainly at specific loci. Hi-C in *Kmt2b* (*Mll2*) knockout **E6.5 epiblast** showed PE–bivalent promoter contacts reduced in vivo too. In a **RAD21/SCC1 degron** (Fig. 4d), cohesin depletion *increased* long-range **inter-TAD** PcG–PcG contacts, as previously reported, but **reduced intra-TAD contacts between PEs and their bivalent target genes**; CTCF degradation reduced them too (Fig. 4f). The authors' own synthesis is that PE–gene contacts arise from **both** homotypic PcG/TrxG interactions **and** cohesin- and CTCF-dependent loop extrusion acting within the TAD. They note explicitly that PEs are not directly bound by cohesin or CTCF and that the contacts depend on them anyway.
- **Contacts persist through activation.** H3K27ac HiChIP in AntNPC and in E10.5 brain showed PE–target gene interactions maintained once the PE becomes active.
- **Function in vivo.** Deleting conserved PEs in mouse and chicken embryos impaired induction of major developmental genes.

## What it cannot show
HiChIP is protein-centric, so a loss of H3K27me3 HiChIP signal in a Polycomb mutant partly reports loss of the mark rather than loss of contact — the H3K4me3 HiChIP control mitigates but does not remove this. All contact data are population averages. In vivo enhancer deletions were done at a few conserved loci, not genome-wide. The epiblast ChIP-seq is acknowledged to be of limited quality given the cell numbers available, which likely explains the ~30–40% overlap figures.

## Why it matters for this perspective
Two things matter here. First, poised-enhancer topology is **not a culture artefact**: it exists in the E6.5 epiblast, exactly the state the perspective is about. Second — and this corrects a reading that is easy to fall into — this architecture is **Polycomb- and Trithorax-dependent *and* extrusion-dependent**. Cohesin and Polycomb perturbations are not addressing separate populations of contacts at these loci. The one clean separation the paper does draw is between **inter-TAD** PcG–PcG contacts, which cohesin opposes, and **intra-TAD** PE–gene contacts, which cohesin supports. Any claim in the perspective that poised-enhancer topology is built by a system independent of loop extrusion is contradicted by this paper's Fig. 4d and 4f.
