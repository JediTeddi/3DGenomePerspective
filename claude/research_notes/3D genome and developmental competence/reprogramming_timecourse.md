# Does topology lead or follow transcription? The reprogramming time course

## Stadhouders et al. 2018, Nature Genetics 50, 238–249

[doi:10.1038/s41588-017-0030-7](https://doi.org/10.1038/s41588-017-0030-7) · PMID 29335546 · PMC5810905 · read in full from PMC (figure **legends**, not figure images)

### System

Mouse bone-marrow pre-B cells reprogrammed to pluripotent stem cells. A transient C/EBPα pulse first converts B cells to "Bα cells", after which OSKM (Oct4, Sox2, Klf4, Myc) is induced. The point of the design is synchrony: nearly 100% of Bα cells convert within 4–8 days, where conventional OSKM reprogramming converts a few percent. That is what makes a population time course interpretable at all — in an unsynchronised system the average is dominated by cells that never convert.

Seven stages profiled: B, Bα, D2, D4, D6, D8, PSC. At each: in situ Hi-C, RNA-seq, H3K4me2 ChIPmentation, ATAC-seq, Ctcf ChIP-seq.

### Measurements

**Compartments.** 20% of the genome switches compartment at some point, 10% B-to-A and 10% A-to-B; 35% of switching regions switch more than once. The A/B proportion stays at 40/60 throughout, so this is redistribution, not a net shift. k-means on PC1 gives 20 switching clusters.

**Domains.** ~2,800–3,400 TAD borders per stage, >75% present at every stage. Of 3,100 borders, 431 stably gained and 124 stably lost (18%); mean TAD size falls 891 kb to 741 kb. Border gain or loss does *not* correlate with Ctcf binding — newly acquired borders are relatively Ctcf-depleted. Quantitative insulation change is far more common than border gain or loss: half of all borders shift I-score by >20%.

**Ordering, which is the paper's claim.** Of the 20 compartment-switching clusters, 9 change PC1 before expression, 1 after, 2 both, 8 concomitantly — and the 9 "preceding" clusters hold over half of all switching genes. Of 16 dynamic TAD-connectivity (D-score) clusters, 7 precede transcription and **0** lag. At the 88 most dynamic borders with an expression change, 49% (43/88) shift insulation before transcription, 15 concomitant, 15 lagging, 15 mixed. The asymmetry is the result: precedence is common, lag is rare.

**The three pluripotency genes (Fig. 6c), which is the cleanest part.** OSKM is present continuously, yet Oct4 activates D2, Nanog D4, Sox2 D6. The paper explains the order by what each locus needs:
- *Oct4* — gene and superenhancer already in the A compartment, border strength unaltered; activates immediately, with no detectable topological change.
- *Nanog* — a strong border separates it from Dppa3 and the −45 kb superenhancer in B cells. I-score drops at D2; cross-border contact rises at D2 by virtual 4C and conventional 4C-seq; the gene activates D4.
- *Sox2* — a new internal border and loops appear between Bα and D4, progressively skewing Sox2's contacts toward its downstream superenhancer; the whole 1.6 Mb region switches B-to-A; the gene activates D6.

**Transcription factors as the driver.** C/EBPα binding is enriched in A-to-B clusters (66% of its switches are A-to-B), Oct4 and Klf4 binding in B-to-A clusters (70% of OSKM's switches are B-to-A). Borders bound by Oct4 or Klf4 at D2 gain insulation faster than borders bound later. C/EBPα-bound borders accelerate only after OSKM, and Oct4 is enriched at borders C/EBPα bound first — read as priming.

### Figures carrying the claim

Fig. 2h (cluster-by-cluster preceding vs lagging), Fig. 3g and 3j (I-score kinetics at Nanog and Sox2, and the timing of Sox2 activation), Fig. 4d (D-score preceding), Fig. 5h (TF binding and insulation rate), Fig. 6b (summary scheme, arrow direction and thickness), Fig. 6c (the three activation scenarios). Figure legends were read; the figure images were not available.

### What it cannot show

- **Precedence is not instruction.** Every ordering claim is a timing correlation in a population. The authors say so directly in the Discussion: "Perturbation experiments aimed at demonstrating causality between specific topological changes and their effects on reprogramming represent a next frontier." No border is deleted, no loop is forced, no compartment is repositioned. Nothing here distinguishes a topological change that enables activation from one that is an early consequence of the same TF binding event.
- **The sampling interval sets the resolution of "precedes".** Stages are two days apart. "Topology precedes transcription" therefore means "precedes by at least two days"; any ordering faster than that is recorded as concomitant. The 8 concomitant compartment clusters and the 15 concomitant borders are consistent with topology leading, following, or neither, at any timescale under ~48 h. This is the same limitation, at a different scale, as the imaging comparison between 20 s and sub-second sampling.
- **Population-averaged Hi-C.** Even in a synchronous system, a cluster-level mean cannot say whether the order holds within a single cell, or whether two subpopulations with opposite orderings average to "precedes".
- **Forced reprogramming is not development.** C/EBPα and OSKM are overexpressed; the system was built for efficiency, not fidelity to a developmental transition. Whether the same ordering holds in the epiblast is untested here.
- **The TF-drives-topology claim rests on binding enrichment**, not on removing the factor and watching topology fail to change.

### Why it matters for the Perspective

This is the strongest genome-wide evidence for the instructive reading, and it should be presented as such rather than dismissed — the asymmetry (7 of 16 D-score clusters precede, 0 lag) is hard to get from topology being purely downstream of transcription. But the paper's own limitation is exactly the Perspective's thesis: what the measurement can resolve sets what the ordering can mean. At 48-hour sampling, "precedes" is a claim about days. The locus-level cases (Nanog, Sox2) are the strongest part, because there the mechanism is specific and named — a border weakens, a border forms — rather than a cluster average.
