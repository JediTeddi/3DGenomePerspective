# Do enhancer contacts prepare genes to respond?

Each entry below covers one paper: what was measured, which figures carry the claim, and what the study cannot show. None of these studies names a 4D Nucleome (4DN) grant in its acknowledgements.

**Terms used here**

- **Enhancer:** a stretch of DNA that raises the activity of a gene, often from far away.
- **Promoter:** the DNA at the start of a gene, where transcription begins.
- **Primed enhancer:** one that already carries chromatin marks or is accessible, but is not yet driving its gene.
- **Preformed contact:** an enhancer and promoter that sit close together before the gene switches on.
- **Cohesin and NIPBL:** cohesin pulls DNA into loops, and NIPBL is the partner protein that helps it do so.

## Ni et al. 2025 (preprint) — enhancers open on time, but genes respond only partly without NIPBL

Ni Z, Ma X, Do SC et al. *NIPBL-mediated 3D genome folding translates enhancer priming into gene activation and safeguards lineage fidelity during embryonic transitions*. bioRxiv (2025), not peer reviewed. [Preprint](https://doi.org/10.64898/2025.12.30.686824) · PMC12776323

- **Read:** full text and all legends. Figs. 5 and 7 viewed as images.
- **System:** mouse ESCs taken from naive to formative (EpiLC) to primed (EpiSC) pluripotency, then to the three germ layers. NIPBL was destroyed within about four hours by a drug. Unlike loss of cohesin itself, this left cell division largely normal.
- **Measured:**
  - TAD boundaries were mostly stable between stages (74–76% unchanged), while 65–77% of loops were unique to one cell type (Fig. 1C,D).
  - Without NIPBL, 72% of loops weakened in ESCs, but the cells kept their naive identity for six days.
  - Cells still changed state. The genome-wide response matched normal cells closely, with R = 0.93–0.96 through pluripotency and 0.86 for endoderm (Fig. 5D–L).
  - Some key genes were under-activated. *Otx2* and *Foxa2* reached roughly 70% and 60% of normal in early endoderm, and endoderm cells fell from about 16% to 7% of the culture (Fig. 5O,P, read from the plots).
  - The enhancers of those two genes opened normally, but sat 55 and 110 nm farther from their promoters (Fig. 7G–J).
  - Long-term loss also switched on genes that should stay silent, including *Hox* genes (Fig. 8).
- **Figures that carry the claim:** Fig. 7 (access normal, distance greater) and Fig. 5D–L (response mostly intact).
- **Bearing on competence:** separates the two layers clearly. Chromatin opening marks which enhancers are ready, and folding helps turn that readiness into full gene activity.
- **Cannot show:** that folding stores competence. NIPBL was removed before and during the signal, so the test shows folding is needed while cells respond. NIPBL also binds other gene regulators, so effects may not all come from structure. It is a preprint, and the work was done in culture.

## Pollex et al. 2024 — contacts look alike while fates are chosen, then diverge

Pollex T, Rabinowitz A, Gambetta MC et al. *Enhancer–promoter interactions become more instructive in the transition from cell-fate specification to tissue differentiation*. Nature Genetics 56, 686–696 (2024). [Article](https://doi.org/10.1038/s41588-024-01678-x) · PMC11018526

- **Read:** full text and all legends. Fig. 2 viewed as an image.
- **System:** muscle and nerve cells sorted from fly embryos, first while their fate is being set (6–8 h) and again as they mature (10–12 h). Contacts were measured for 583 enhancers and promoters whose activity in the embryo was already known.
- **Measured:**
  - While fates were being set, 1,157 contacts were the same in muscle and nerve cells and only 245 differed (Fig. 2b).
  - At this stage, young muscle cells were closer in contacts to young nerve cells than to mature muscle (Fig. 2c).
  - As cells matured, contacts per element rose from a median of 1 to 7. New contacts then tracked which elements were active (Fig. 2d–f).
  - Changes in insulator proteins such as CTCF did not explain the changes in contacts (Fig. 4d).
- **Figures that carry the claim:** Fig. 2b (shared against different contacts) and Fig. 2f (contacts matched to activity).
- **Bearing on competence:** early contacts look *permissive*. They are in place before activity and shared between fates, so they could keep options open, but they do not say which fate a cell will take.
- **Cannot show:** cause. No contact was broken to test its effect, and the authors offer the link to plasticity as speculation.

## Chen et al. 2024 — in mouse tissues, most enhancer contacts follow activity

Chen Z, Snetkova V, Bower G et al. *Increased enhancer–promoter interactions during developmental enhancer activation in mammals*. Nature Genetics 56, 675–685 (2024). [Article](https://doi.org/10.1038/s41588-024-01681-2) · PMC11203181

- **Read:** full text and all legends of the accepted manuscript. No figure images were available.
- **System:** ten tissues from mouse embryos at day 11.5, with contacts measured for 935 enhancers already tested in living mice.
- **Measured:**
  - Only 13.3% of enhancer–promoter contacts were present in all ten tissues (Fig. 6d).
  - Contacts were stronger where the enhancer was active, but only modestly: under 1.5-fold on average, while gene activity rose about 11-fold.
  - More than 85% of the always-present contacts had CTCF bound nearby, against fewer than half of the tissue-specific ones (Fig. 6e).
  - Replacing the limb enhancer of *Shh* with bacterial DNA left the contact in place, but *Shh* was lost from the limb (Fig. 6f–h).
- **Figures that carry the claim:** Fig. 4 (contacts follow activity) and Fig. 6h (contact without enhancer).
- **Bearing on competence:** the *Shh* result shows that a contact alone does nothing without a working enhancer. A preformed contact can be a route, but not the instruction.
- **Cannot show:** what happens before activation. This is one time point, so it cannot say whether contacts come before or after a gene switches on.

## Paldi et al. 2026 — folding can hold a trace of a past signal

Paldi F, Szalay MF, Dufau S et al. *Transient histone deacetylase inhibition induces cellular memory of gene expression and 3D genome folding*. Nature Genetics 58, 404–417 (2026). [Article](https://doi.org/10.1038/s41588-025-02489-4) · PMC12900649

- **Read:** full text and all legends. Figs. 5, 6 and 7 viewed as images.
- **System:** mouse ESCs given a four-hour pulse of a drug (TSA) that raises histone acetylation, washed for 24 h, then pulsed and washed again.
- **Measured:**
  - After the first wash, histone marks were largely back to normal, and only 164 genes stayed altered (Fig. 4).
  - Folding recovered less fully. Loops strengthened by the drug fell most of the way back (score 2.13, then 3.57, then 2.53; Fig. 5d). Polycomb loops stayed close to their raised level (2.67, then 3.13, then 3.02; Fig. 6i).
  - After the second wash, 767 genes stayed altered (Fig. 6c).
  - Genes stuck in the "up" state already had stronger enhancer contacts before the drug (Fig. 6g).
  - Removing two PRC1 proteins that hold Polycomb loops together cut the number of stuck genes by more than half. Of 366 genes stuck "down", 321 no longer were (Fig. 7c,d).
- **Figures that carry the claim:** Fig. 6g,i (contacts linked to memory) and Fig. 7c,d (loop proteins removed).
- **Bearing on competence:** the closest evidence here that folding can *store* something in stem cells. Structure outlasted the signal and the histone marks, and disrupting it changed the later outcome.
- **Caution for reuse:** the second pulse itself had effects "comparable to the first". It was recovery that got worse, not the response that got stronger.
- **Cannot show:** developmental competence. The signal was a drug, not a cue from the embryo. Removing PRC1 proteins also mildly switches on their target genes, so loops were not the only thing changed.

## Xiang et al. 2020 — silent developmental genes cluster just as the epiblast becomes primed

Xiang Y, Zhang Y, Xu Q et al. *Epigenomic analysis of gastrulation identifies a unique chromatin state for primed pluripotency*. Nature Genetics 52, 95–105 (2020). [Article](https://doi.org/10.1038/s41588-019-0545-1) · PMC7362285

- **Read:** full text and all legends of the accepted manuscript. No figure images were available.
- **System:** cells taken directly from mouse embryos before, during and after the epiblast becomes able to form all three germ layers (day 6.5).
- **Measured:**
  - 479 developmental genes carried unusually strong active and repressive marks together ("super bivalent") in the day 6.5 epiblast, against 18–137 in other tissues (Fig. 3b).
  - These genes also contacted each other strongly at day 6.5. The contacts were weak or absent before implantation, weaker in cultured ESCs, and gone in fibroblasts (Fig. 6).
  - Enhancers for ectoderm, but not mesoderm, were already open in the epiblast (Fig. 2).
  - Without the enzyme KMT2B, the active mark was lost at day 6.5, but few genes changed then. Two days later, 20 of the 72 bivalent genes that normally switch on in the head failed to do so properly (Fig. 4e).
- **Figures that carry the claim:** Fig. 6 (clustering) and Fig. 4e (late failure after an early loss).
- **Bearing on competence:** the best match in a real embryo between a 3D feature and the competent stage. The KMT2B result also has the right shape for competence: an early change with a late effect.
- **Cannot show:** that clustering matters. Losing KMT2B removed the histone mark, while contacts only "tend to decrease" and varied between replicates (Extended Data Fig. 10a). The mark could explain the result on its own. The authors call the role of clustering speculation.

## Wang et al. 2015 — a direct competence test, explained by enhancer marks

Wang A, Yue F, Li Y et al. *Epigenetic priming of enhancers predicts developmental competence of hESC-derived endodermal lineage intermediates*. Cell Stem Cell 16, 386–399 (2015). [Article](https://doi.org/10.1016/j.stem.2015.02.013) · PMC4478079

- **Read:** full text and all legends of the accepted manuscript. No figure images were available.
- **System:** human ESCs guided through endoderm and gut tube stages towards pancreas and liver.
- **Measured:**
  - The same signals for pancreas, lung or liver worked on gut tube cells but not on the endoderm cells one step earlier (Fig. 4B–D). This is competence measured directly.
  - Enhancers for those organs gained the H3K4me1 mark at exactly that step, before they were active (Figs. 2F, 3A).
  - 55% of the enhancers later active in liver cells had been marked this way (Fig. 4F).
  - FOXA proteins already sat on 34.8% of pancreas enhancers at the gut tube stage. Reducing FOXA1 lowered pancreas genes but did not remove the mark (Fig. 5C,F).
- **Figures that carry the claim:** Fig. 4 (response by stage) and Fig. 2F (timing of the mark).
- **Bearing on competence:** the benchmark any 3D claim has to beat. Marks and transcription factors already predict competence here without any folding data.
- **Cannot show:** that folding is irrelevant, because it was not measured. The link between mark and competence is one of timing. No experiment removed the mark itself.

## Lando et al. 2024 — contacts form at genes that will matter later, but only correlation is shown

Lando D, Ma X, Cao Y, Jartseva A et al. *Enhancer-promoter interactions are reconfigured through the formation of long-range multiway hubs as mouse ES cells exit pluripotency*. Molecular Cell 84, 1406–1421.e8 (2024). [Article](https://doi.org/10.1016/j.molcel.2024.02.015) · PMC7616059

- **Read:** full text and all legends. Figs. 3, 6 and 7 viewed as images.
- **System:** mouse ESCs leaving naive pluripotency: naive, 24 h formative (sorted into Rex1-high and Rex1-low), and primed. Population Hi-C, single-nucleus Hi-C with calculated 3D structures, ChIP-seq and single-cell RNA-seq.
- **Measured:**
  - At 24 h the genome loosens: short contacts fall, contacts over 5 Mb rise, and the A and B compartments mix (Fig. 1B–D). By the primed state this has largely reverted.
  - Chromosomes intermingle more in the active compartment: about 63% more in Rex1-high and 81% more in Rex1-low cells than in naive cells (Fig. 2B).
  - "Multiway hubs" appear — one ~40 kb anchor touching typically five to eight distant sites at once — and are significantly more common at 24 h than in naive or primed cells (Fig. 3C). They sit where buried and intermingled chromatin meet (Fig. 3D).
  - In formative (Rex1-low) cells, promoters of pluripotency-exit genes contact newly emerging enhancers, while naive genes contact weakening ones (Fig. 6B).
  - Promoters of mesoderm and endoderm genes (group 2B) contact active enhancers in 24 h hubs "long before they are expressed" (Fig. 6C).
  - Knockouts pin the structural change to DNA methylation: *Dnmt3a/3b* double knockouts barely change at 24 h, while *Tet1* knockouts already look like the 24 h state in naive conditions. *Eed* knockouts partly copy *Tet1* (Fig. 7B,C).
- **Figures that carry the claim:** Fig. 6B,C (which promoters contact which enhancers) and Fig. 7B,C (what the change depends on).
- **Bearing on competence:** the closest published description of a "priming" structure in mammalian cells. Genes for fates these cells have not chosen gain enhancer contacts in a transient window as pluripotency is left behind.
- **Cannot show:** cause, and the authors say so in their limitations: "we do not yet have evidence to establish that it is these new enhancer-promoter interactions that lead to the increased transcription, and further investigation to establish causality will require the development of experimental tools". Hubs differ from cell to cell, and the ~25 kb resolution misses short-range enhancer–promoter contacts. No contact was broken and no response was measured.
- **Caution for reuse:** "prime" in this paper means the contacts appear before expression. It is not a test that the cells could respond, and no meso-endodermal differentiation was performed.

## Hsieh et al. 2022 — pull out the looping machinery and most contacts and genes carry on

Hsieh THS, Cattoglio C, Slobodyanyuk E, Hansen AS et al. *Enhancer–promoter interactions and transcription are largely maintained upon acute loss of CTCF, cohesin, WAPL or YY1*. Nature Genetics 54, 1919–1932 (2022). [Article](https://doi.org/10.1038/s41588-022-01223-8) · PMC9729117

- **Read:** full text and all legends. Figs. 3 and 4 viewed as images.
- **System:** mouse ESCs with degron tags on CTCF, RAD21 (cohesin), WAPL or YY1, each destroyed in three hours — short enough to see first effects rather than knock-on ones. Contacts by Micro-C at nucleosome resolution; transcription by nascent RNA sequencing; plus live single-molecule imaging.
- **Measured:**
  - Over 75,000 loops called, sorted into cohesin loops (~13,735), enhancer–promoter (~20,369), promoter–promoter (~7,433) and Polycomb contacts (~700).
  - Cohesin loops collapsed: 88.2% weakened after CTCF loss and 86.3% after cohesin loss, with the average loop signal falling from 13.4 to 1.5 and from 15.1 to 2.8 (Fig. 3f,g).
  - Transcription barely moved at three hours: about 51 nascent transcripts changed after CTCF loss, five after cohesin loss and two after WAPL loss (Fig. 3h).
  - Enhancer–promoter contacts held: 80.2% unchanged after CTCF loss and 77.3% after cohesin loss; promoter–promoter contacts 93.4% and 92.1% (Fig. 4d). Average enhancer–promoter intensity fell about 22% and 29%, promoter–promoter only 4% and 8%.
  - About 22.5% of enhancer–promoter and 33.2% of promoter–promoter loops cross a TAD boundary and are just as strong as equivalent loops inside one.
  - YY1, proposed as the protein that holds enhancer–promoter loops, changed about 1% of loops and 11 to 34 genes when removed.
  - Cohesin loss slowed transcription factors finding their sites: YY1's bound fraction fell from ~33% to ~22% and its search time rose from 28 s to 61 s; SOX2 and KLF4 bound fractions fell about 20%.
- **Figures that carry the claim:** Fig. 3f–i (loops gone, transcription unchanged), Fig. 4d,e (enhancer contacts persist), Fig. 7d,e (slower factor search).
- **Bearing on competence:** splits maintenance from establishment. Once a contact exists, the looping machinery is not what holds it, and a cell at steady state keeps working without it. The authors propose "time-buffering": architecture builds contacts, then something more durable keeps them. The transcription-factor search result points to how cohesin could matter for a *new* response rather than an ongoing one.
- **Cannot show:** establishment. Nothing differentiates here; three hours in a steady state is not a developmental transition. The authors' alternative reading is in the paper: CTCF and cohesin may simply matter at a small, specific set of genes.
- **Not 4DN:** funded by HHMI, CIRM, the Koret Foundation, NIGMS, NCI and NSF.

## Jerković et al. 2026 — one small element organises a 3 Mb region, and the gene does not need it

Jerković I, Di Stefano M, Reboul H, Szalay MF et al. *A scaffolding element rewires local 3D chromatin architecture during differentiation*. Nature Communications 17, 10820 (2026). [Article](https://doi.org/10.1038/s41467-026-77603-z) · PMC13669356

- **Read:** full text and all legends. Figs. 1 and 3 viewed as images.
- **System:** mouse ESCs differentiating to neural progenitors, focused on the 3 Mb region around *Zfp608*, with capture Hi-C, eleven engineered mutant cell lines, three-colour 3D imaging of single cells, and polymer modelling.
- **Measured:**
  - During differentiation the domain splits in two at the *Zfp608* promoter and a set of new loops appears, almost all without CTCF at their ends (Fig. 1a–f).
  - Deleting "element A", 8.2 kb of DNA 560 kb from the promoter, weakened not only its own loops but nearly every loop in the region, including loops it is not part of (Fig. 3f). Deleting element B weakened only B's own loops (Fig. 3g).
  - Imaging agreed. In normal progenitors the median distances were 394 nm (promoter–A), 620 nm (promoter–B) and 476 nm (A–B); without element A all three grew, to 439, 644 and 499 nm. Triplets with all three sites inside 400 nm fell from 11.4% of cells to 7.6% — fewer, but not abolished.
  - Deleting just the 22 bp CTCF motif inside element A removed CTCF and cohesin and all of the local insulation, but weakened the loops far less than deleting the whole element. So most of the scaffolding does not run through CTCF (Fig. 5e–h).
  - That 22 bp deletion also reduced chromatin accessibility at two other elements 344 and 413 kb away, which the authors read as accessibility depending on 3D contact.
  - Despite all this, *Zfp608* expression was essentially unchanged in the element A deletion. Only deleting three enhancers together cut it to about half (Fig. 3d,e).
- **Figures that carry the claim:** Fig. 3f,g (one element, whole-region effect), Fig. 4b,c (imaging), Fig. 5h (CTCF explains only part).
- **Bearing on competence:** shows that a locus has a dedicated element whose job is to hold a region together while it rewires, and that this is separable from the gene's output. Architecture can be dismantled while the gene still answers its cue, because other enhancers are redundant.
- **Cannot show:** competence. One locus, one lineage, no test of whether the cells could still take other fates. The authors note that element A may matter for the *timing* of expression in other cell types, which was not measured.
- **Not 4DN:** funded by the ERC, ANR, Fondation pour la Recherche Médicale, MSDAVENIR and INCa.

## Papers that could not be opened

These are named in the literature as central to the question, but no full text was reachable from this session, so nothing in the notes above or in the answer rests on them. They are listed so the gap is visible.

- Cruz-Molina S et al. *PRC2 facilitates the regulatory topology required for poised enhancer function during pluripotent stem cell differentiation*. Cell Stem Cell 20, 689–705 (2017). [Article](https://doi.org/10.1016/j.stem.2017.02.004) — the publisher's site is outside this session's network allowlist.
- Paliou C et al. *Preformed chromatin topology assists transcriptional robustness of Shh during limb development*. PNAS 116, 12390–12399 (2019). [Article](https://doi.org/10.1073/pnas.1900672116) — abstract only; the full text was not served by PMC and the publisher and preprint servers were unreachable. **Abstract only, not read:** it reports that deleting CTCF sites loses the preformed *Shh*–ZRS contact and halves *Shh* expression with no visible limb phenotype, and that the phenotype appears only when combined with a weakened enhancer.
- Stik G et al. *CTCF is dispensable for immune cell transdifferentiation but facilitates an acute inflammatory response*. Nature Genetics 52, 655–661 (2020). [Article](https://doi.org/10.1038/s41588-020-0643-0)
- Liu Z et al. *Linking genome structures to functions by simultaneous single-cell Hi-C and RNA-seq*. Science 380, 1070–1076 (2023). [Article](https://doi.org/10.1126/science.adg3797)
- Lee et al. 2026, on RAD21 depletion, cited in the introduction draft. [Article](https://doi.org/10.1038/s41588-026-02556-4) — a PDF exists on the author's machine but was not available here.
- Nocente MC et al. 2026, Cell Reports. [Article](https://doi.org/10.1016/j.celrep.2026.117402)
- Mahara S et al. 2024, Molecular Cell. [Article](https://doi.org/10.1016/j.molcel.2024.10.005)
