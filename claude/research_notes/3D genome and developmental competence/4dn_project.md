# What the 4D Nucleome project contributes to the competence question

Each entry below covers one paper: what was measured, which figures carry the claim, and what the study cannot show. "4DN link" records why the paper counts as 4D Nucleome (4DN) output, usually the grant number in its acknowledgements.

## Dekker et al. 2026 — the 4DN flagship map of two human cell types

Dekker J, Oksuz BA, Zhang Y et al. *An integrated view of the structure and function of the human 4D nucleome*. Nature 649, 759–776 (online December 2025). [Article](https://doi.org/10.1038/s41586-025-09890-3) · PMID 41407856 · PMC12804090

- **Read:** full text and all legends. Figs. 3, 4 and 6 viewed as images; other figures from legends only.
- **4DN link:** the consortium's own Phase 1 integration paper.
- **System:** H1 human embryonic stem cells (hESCs) and HFFc6 immortalized fibroblasts, both at steady state, plus single-cell Hi-C from 188 WTC-11 iPSCs. Assays include Hi-C, Micro-C, SPRITE, GAM, ChIA-PET, H3K4me3 PLAC-seq, TSA-seq, DamID and Repli-seq.
- **Measured:**
  - 141,365 loops in H1 and 146,140 in HFFc6, pooled across assays.
  - H1 loops fall into six clusters. One is dominated by poised promoters, and its anchors are specifically enriched for the Polycomb proteins EZH2 and RNF2 (Fig. 3b,c; Extended Data Fig. 4).
  - Compartments are weaker in H1 than in HFFc6 with every method.
  - Of genes expressed more than 9 log2-fold lower in HFFc6, 74% lie significantly farther from nuclear speckles there.
  - Some genes silent in H1, such as *THBS1* and *CAV1*, have two preferred positions. A smaller group of alleles sits in surroundings like those of active genes (Fig. 4e). The authors offer two readings: more cell-to-cell variability, or a subpopulation in a different epigenetic state.
  - 80.3% of enhancer contacts made by housekeeping promoters are specific to one of the two cell types (Fig. 6e).
- **Figures that carry the claim:** Fig. 3b,c (poised-promoter loops), Fig. 4e (two positions for silent genes), Fig. 6e (enhancer contacts change with cell type).
- **Bearing on competence:** suggestive. Pluripotent cells hold a distinct Polycomb-linked class of loops at poised promoters, and some silent genes already sample active surroundings.
- **Cannot show:** competence. There is no differentiation series and no test in which structure is changed and a later response is read out. The authors leave open whether enhancer contacts are "a cause or consequence of strong promoter activity" and "cannot rule out these are non-functional interactions".
- **Cautions for reuse:**
  - The two-position result comes from modelled structures at 200 kb resolution, not from direct imaging.
  - The loop counts printed on the six clusters of Fig. 3b add up to 114,365, not the stated 141,365. The methods do not explain the gap, so do not calculate percentages from them.

## Pulecio et al. 2026 — stem cells already hold activatable future enhancers

Pulecio J, Tayyebi Z, Liu D et al. *Functional chromatin signatures premark future lineage-specific enhancers*. Cell Genomics 6, 101189 (2026). [Article](https://doi.org/10.1016/j.xgen.2026.101189) · PMC13174265

- **Read:** full text and all legends. Fig. 2 viewed as an image.
- **4DN link:** NIH grant U01DK128852, a 4DN award.
- **System:** undifferentiated hESCs. An activating CRISPR system (CRISPRa) was aimed at non-promoter regions to ask which ones can switch on a silent lineage gene without any differentiation signal.
- **Measured:**
  - 42 "competent chromatin regions" (CCRs) for five lineage genes (*PDX1*, *GATA6*, *EOMES*, *SOX17*, *MIXL1*). About 62% overlap enhancers needed later in differentiated cells.
  - All CCRs lie in the same TAD as their gene. Only 38.1% of tested non-CCRs do, and 58.7% lie outside (Fig. 2D). *MIXL1* needed a wider TAD-calling window before it fitted this pattern.
  - 4C-seq showed that only a subset of CCRs has strong pre-existing contact with its gene (Fig. 2E). Distant CCRs tended to have more contact.
  - A larger screen found 131 CCR–gene pairs, 90% of them carrying OCT4 and NANOG with or without QSER1 and TET1. H3K27me3 or H3K4me1 alone predicted CCRs poorly.
  - Losing QSER1 and TET1 raised DNA methylation at CCRs and weakened their activation. Endoderm formation fell slightly at 48 h and recovered by 72 h.
- **Figures that carry the claim:** Fig. 2D,E (3D constraint), Fig. 4D,E (which signature predicts CCRs), Fig. 6C,D (loss of the DNA demethylation factors).
- **Bearing on competence:** the most direct 4DN-funded test. Competence is present before differentiation. TADs set which gene a region can reach, while transcription factors and DNA methylation state mark which regions are competent.
- **Cannot show:** that 3D structure creates competence. No TAD boundary or loop was altered. "Competent" here means responsive to a strong artificial activator, which is not the same as responding to a natural developmental signal. TADs were compared in only four or five loci in the first screen, and the larger screen tested only regions already chosen inside the gene's TAD.

## Luo et al. 2023 — a shared loop scaffold predicts which enhancers can act

Luo R, Yan J, Oh JW et al. *Dynamic network-guided CRISPRi screen identifies CTCF-loop-constrained nonlinear enhancer gene regulatory activity during cell state transitions*. Nature Genetics 55, 1336–1346 (2023). [Article](https://doi.org/10.1038/s41588-023-01450-7) · PMC11012226

- **Read:** full text, all legends, and the loop-calculation methods. Figure images were not available (author manuscript), so figure claims rest on legends and text.
- **4DN link:** NIH grant U01DK128852, a 4DN award.
- **System:** hESCs differentiating to definitive endoderm. CRISPR interference silenced 394 candidate enhancers around 10 key transcription-factor genes while cells were in transition.
- **Measured:**
  - 29 enhancer hits, 41% of them more than 100 kb from their gene.
  - Silencing single enhancers cut endoderm entry at 36 h. Most effects had faded by 72 h. For *GATA6*, sensitivity was limited to a narrow window (Fig. 5e,f).
  - Sharing a CTCF loop with the promoter predicted hits better (AUPRC 0.818) than Hi-C contact frequency in endoderm (0.692), Hi-C contact frequency in stem cells (0.598) or linear distance (0.604) (Fig. 7c).
  - Adding accessibility and H3K27ac raised this to 0.898. Adding transcription-factor binding raised it to 0.925.
- **Figures that carry the claim:** Fig. 7c,d (prediction), Fig. 5e,f (time window).
- **Bearing on competence:** 3D structure adds real predictive information about a later response, beyond accessibility and histone marks. It does so as a boundary on which enhancers can reach a gene.
- **Cannot show:** that the loops hold stem-cell-specific competence. The methods state that loop scores were averaged over H1 hESC, HUVEC and GM12878 cells, and that different datasets gave "very similar" results. A scaffold common to unrelated cell types cannot by itself explain why only some cells are competent. CTCF loops were not perturbed.

## Bertero et al. 2019 — compartments change as heart genes switch on

Bertero A, Fields PA, Ramani V et al. *Dynamics of genome reorganization during human cardiogenesis reveal an RBM20-dependent splicing factory*. Nature Communications 10, 1538 (2019). [Article](https://doi.org/10.1038/s41467-019-09483-5) · PMC6449405

- **Read:** full text and all legends. Figs. 1, 2 and 7 viewed as images.
- **4DN link:** the acknowledgements state that the work is part of the NIH 4D Nucleome consortium (U54 DK107979).
- **System:** RUES2 hESCs sampled as stem cells, mesoderm, cardiac progenitors and cardiomyocytes, plus human fetal heart. Hi-C, RNA-seq and ATAC-seq.
- **Measured:**
  - 19% of the genome changed A/B compartment. Of the switching regions, 49% went B to A, 33% went A to B, and the rest were transient (Fig. 1f,g).
  - Genes peaking in cardiomyocytes were enriched in B-to-A regions, including large structural genes such as *ACTN2* and *TTN* (Fig. 2c–e).
  - *TTN* moved from the nuclear edge to the interior as it switched on (Fig. 6g).
  - *TTN* contacts with genes on other chromosomes needed active transcription. Blocking transcription, or deleting the *TTN* promoter, pushed the genes apart (Figs. 7e and 10b).
- **Figures that carry the claim:** Fig. 2c,e (timing of compartment and expression), Fig. 7c–e (dependence on transcription).
- **Bearing on competence:** mixed. Cardiac genes start in the inactive B compartment, so that position does not stop them from being activated later. The inter-chromosomal contacts are a consequence of transcription, not a preparation for it.
- **Cannot show:** which comes first. Sampling was at four stages with 500 kb compartment bins, and the authors describe the compartment and expression changes as "coincident". No compartment was altered to test later response.

## Grant et al. 2026 — a heart transcription factor's dose shapes 3D structure

Grant ZL, Kuang S, Zhang S et al. *Dose-dependent sensitivity of human 3D chromatin to a heart disease-linked transcription factor*. Science 393, eadv5434 (2026). [Article](https://doi.org/10.1126/science.adv5434) · PMC13452302

- **Read:** full text and all legends. Figure images were not available (author manuscript).
- **4DN link:** the funding statement names the NIH 4D Nucleome Project (U01 HL157989; UM1 HG011585).
- **System:** WTC-11 iPSCs differentiating to atrial and ventricular cardiomyocytes, at 5 kb Hi-C resolution. Cells carried two, one or no working copies of *TBX5*. A degradable TBX5 tested acute loss.
- **Measured:**
  - Across atrial differentiation, 68.3% of the genome never switched compartment. Only 36.6% of TADs and 13.5% of loops were shared by all stages.
  - Rising expression "sometimes preceded" the compartment change at large heart genes (Fig. 1A,D). The authors infer that transcriptional regulation may drive the switch.
  - Losing one copy of *TBX5* changed compartments, TADs and loops. Losing both changed them more. *RYR2* and *ACTN2* stayed in the B compartment without TBX5 (Fig. 2C).
  - 52% of lost loops were associated with lost cohesin (RAD21) binding (Fig. 5F).
  - Removing TBX5 for 24 h from finished cardiomyocytes changed fewer compartments and TAD boundaries than long-term loss did, but it altered 31.7% of loops. Many contacts looked preserved on the maps, with some measurably weaker.
- **Figures that carry the claim:** Fig. 1C,D (order of expression and compartment change), Fig. 2 (dose series), Fig. 5 (cohesin).
- **Bearing on competence:** supports a chain in which a lineage transcription factor sets up structure early. It places structure downstream of transcription factors, not as an independent instruction.
- **Cannot show:** whether structure is needed for heart-cell competence. The same mutation changes gene regulation and 3D structure together, and cells without TBX5 rarely became cardiomyocytes (about 10%), so some differences reflect cell mixture. The authors say it is unknown at which stage the contacts are established.

## Dekker et al. 2017 and 2023 — what the project set out to test

Dekker J, Belmont AS, Guttman M et al. *The 4D nucleome project*. Nature 549, 219–226 (2017). [Article](https://doi.org/10.1038/nature23884) · PMC5617335

Dekker J, Alber F, Aufmkolk S et al. *Spatial and temporal organization of the genome: current state and future aims of the 4D nucleome project*. Molecular Cell 83, 2624–2640 (2023). [Article](https://doi.org/10.1016/j.molcel.2023.06.018) · PMC10528254

- **Read:** full text and legends of both. Figures are schematics and were not viewed as images.
- **4DN link:** the project's own strategy (2017) and progress (2023) papers. These are plans and overviews, not experiments.
- **What they say that bears on competence:**
  - The 2017 plan names the right test. It says causality could be identified "if certain functional characteristics at earlier time points are predictive of later chromosomal states, or vice versa", followed by experimental tests.
  - The 2017 plan also lists perturbations: deleting boundaries, building loops and tethering loci to nuclear compartments.
  - Phase 1 focused on technology and benchmarking in a few common cell lines, and had released 1,922 experimental datasets. Phase 2 moved to differentiation, with heart and brain as the shared model systems, plus a mouse embryo atlas.
  - The 2023 paper states that causal links between chromosome conformation and transcription "are still strongly disputed". It adds that "unequivocal models" for how 3D structures govern gene expression "are lacking".
- **Bearing on competence:** the project supplies the tools, maps and experimental plan, and says openly that the causal question is unsettled.
- **Cannot show:** any result on competence. The word "competence" does not appear in either paper, or in the 2026 flagship paper (text search).

## Kubo et al. 2024 — most new enhancer contacts can fail while most genes still switch on

Kubo N, Chen PB, Hu R et al. *H3K4me1 facilitates promoter-enhancer interactions and gene activation during embryonic stem cell differentiation*. Molecular Cell 84, 1742–1752 (2024). [Article](https://doi.org/10.1016/j.molcel.2024.02.030) · PMC11069443

- **Read:** full text and all legends. Figure images were not available (author manuscript).
- **4DN link:** NIH grant U54 DK107977, listed among the 4DN awards in the 2026 flagship paper.
- **System:** mouse ESCs differentiating to neural progenitors for five days. Mutant cells carry KMT2C and KMT2D enzymes that can no longer add the enhancer mark H3K4me1. Contacts were mapped by H3K4me3 PLAC-seq.
- **Measured:**
  - 3,373 candidate enhancers gained H3K4me1 during differentiation, and about 90% of those gains failed in mutant cells.
  - Normal cells formed 2,545 new promoter contacts. Mutant cells formed 529 (Fig. 2A).
  - Even so, only 228 of 1,303 neural-induced genes (about 17.5%) failed to switch on fully. Differentiation was delayed, not blocked (Fig. 3A–C).
  - More than 60% of genes touching the affected enhancers were still induced. Those genes tended to have other, unaffected enhancers in contact.
  - Of the enhancers already marked in stem cells, 14,778 were in a poised state that later became active.
- **Figures that carry the claim:** Fig. 2A,C (contacts lost), Fig. 3C,F (genes still induced).
- **Bearing on competence:** counts against new enhancer contacts being strictly required for most genes to respond. The pre-marked enhancers in stem cells point to chromatin marks as the earlier layer.
- **Cannot show:** the effect of contact loss alone, because the mutation removes a histone mark as well. The mutation was long-term, contacts under 10 kb were not measured, and one lineage was tested.

## Jones et al. 2026 — a contact atlas of glial progenitors in human cortex

Jones IR, Wang L, Kosicki M et al. *3D epigenome of glial cell types in developing human cortex*. Nature 658, 795–804 (2026). [Article](https://doi.org/10.1038/s41586-026-10987-6) · PMC13668669

- **Read:** full text and all legends. Figures read from legends only.
- **4DN link:** NIH grant U01DA052713, a 4DN award.
- **System:** ventricular and outer radial glia (the cortex's stem cells), oligodendrocyte precursors and microglia, sorted from mid-gestation human cortex. RNA-seq, ATAC-seq, DNA methylation and H3K4me3 PLAC-seq at 2 kb.
- **Measured:**
  - 135,123 to 144,089 significant promoter contacts per cell type. About 80% joined a promoter to a distal region.
  - Only 21.5–26.4% of those distal regions contained a candidate regulatory element. The rest showed little or no enhancer-like activity (Fig. 2b; Extended Data Fig. 3l).
  - Differences in element-containing contacts correlated moderately with differences in expression between oligodendrocyte precursors and microglia (r = 0.45, Fig. 2d).
- **Figures that carry the claim:** Fig. 2a–d.
- **Bearing on competence:** weak and correlational. It maps contacts in real human progenitors, which is useful raw material for a competence study.
- **Cannot show:** whether contacts in progenitors predict which fates they can adopt. The study sampled each cell type once and pooled cells, and it focused on disease variants.

## Kubo et al. 2021 — CTCF removed *while* stem cells differentiate

Kubo N, Ishii H, Xiong X, Bianco S et al. *Promoter-proximal CTCF-binding promotes long-range-enhancer dependent gene activation*. Nature Structural & Molecular Biology 28, 152–161 (2021). [Article](https://doi.org/10.1038/s41594-020-00539-5) · PMC7913465

- **Read:** full text and all legends. Figs. 1, 2, Extended Data Figs. 6 and 7 viewed as images.
- **4DN link:** NIH 1U54DK107977 (Ren) and 1U54DK107965, both on the 4D Nucleome programme grant list printed in the 2026 flagship paper.
- **System:** mouse ESCs differentiating to neural progenitors over six days. CTCF was destroyed on demand (auxin degron) and then washed out. Contacts were read by in situ Hi-C and by H3K4me3 PLAC-seq, which looks only at contacts anchored on promoters.
- **Measured:**
  - Without CTCF, cells kept ESC-like round colonies and were late to grow axons. Washing the drug out restored normal NPC shape (Fig. 1b).
  - Expression barely moved. 186 genes (1.4%) fell in ESCs and 353 (2.7%) in NPCs, against 12,540 and 12,362 unchanged (Fig. 1d).
  - Differentiation itself built 5,913 new promoter contacts at 4,573 genes and removed 1,594 at 1,294 genes (Fig. 2a).
  - Losing CTCF cut only 394 of those contacts in ESCs and 806 in NPCs. Only 283 of the 5,913 new contacts failed to form without CTCF (Fig. 2b,c).
  - The contacts that did need CTCF were anchored by CTCF sites at the promoter itself: 81% in ESCs, 64% in NPCs (Fig. 2d).
  - At *Vcan*, deleting a 118 bp CTCF motif at the promoter lowered expression. Tethering CTCF back with dCas9 restored both the 350 kb promoter–promoter contact and the expression, and the rescue also needed the distal partner promoter (Fig. 3a–f).
  - The CTCF-dependent genes sat in enhancer-poor neighbourhoods (two or fewer enhancers within 200 kb) and used long contacts. Genes with seven or more nearby enhancers were barely affected even with CTCF at their promoter (Fig. 4b,c).
  - H3K27ac, H3K4me1 and H3K4me3 did not change measurably when CTCF was lost, in either state (Extended Data Fig. 6a–d, "NS").
- **Figures that carry the claim:** Fig. 2c (few new contacts actually need CTCF), Fig. 3b,f (tethering rescue), Fig. 4c (enhancer-poor genes are the sensitive ones).
- **Bearing on competence:** the closest 4DN experiment to the right test, because a structural protein is removed *while* the cell responds to a cue. The answer is a narrow one. Most genes respond without CTCF; a few hundred, mostly those with no spare enhancer nearby, need a CTCF-anchored long-range contact to be activated. The rescue experiment makes that causal at one gene.
- **Cannot show:** that structure held the competence beforehand. CTCF was absent throughout, so the experiment tests whether structure is needed *during* the response, not whether it marks which genes may respond. The authors note that some genes may be affected indirectly by the abnormal differentiation. CTCF does other things besides looping, and the PLAC-seq antibody biases what kind of contact is seen.

## Zhang et al. 2019 — deleting a stem-cell boundary element changes how readily cells become heart cells

Zhang Y, Li T, Preissl S, Amaral ML et al. *Transcriptionally active HERV-H retrotransposons demarcate topologically associating domains in human pluripotent stem cells*. Nature Genetics 51, 1380–1388 (2019). [Article](https://doi.org/10.1038/s41588-019-0479-7) · PMC6722002

- **Read:** full text and all legends. Figs. 1 and 3 viewed as images.
- **4DN link:** NIH U54 DK107977 (Ren), on the 4DN programme grant list.
- **System:** H9 hESCs differentiating to ventricular cardiomyocytes, sampled at six stages (days 0, 2, 5, 7, 15, 80), with in situ Hi-C, CTCF and H3K27ac ChIP-seq and RNA-seq. Then genome editing: deletion, silencing and re-insertion of HERV-H, an ancient virus sequence present only in primates.
- **Measured:**
  - 81.6% of the genome kept its compartment through differentiation; of the 18.4% that switched, 73% switched only once.
  - The 50 most transcribed HERV-H copies sit at stem-cell TAD boundaries, and those boundaries disappear by day 2 as the elements fall silent (Fig. 2c,d).
  - Deleting a HERV-H merged the two TADs it separated and lowered expression of genes in the TAD on its 5′ side (Fig. 3a).
  - Silencing the element's promoter (CRISPRi on the 5′ LTR7) cut its transcription by over 70% and weakened the boundary. The DNA alone is not enough; it has to be transcribed (Fig. 4b,c).
  - Re-inserting an 8 kb copy at random created new insulation at 16 of 43 insertion sites, and in 15 of those the insulation was on the inserted chromosome only (Fig. 5b–d).
  - Under deliberately poor differentiation conditions, wild-type cells rose from about 20% to about 53% heart-muscle cells between days 7 and 15, while two deletion clones started near 48–57% and reached about 78–82% (Fig. 3c).
- **Figures that carry the claim:** Fig. 3a (boundary lost on deletion), Fig. 4c (boundary needs transcription), Fig. 5 (insertion makes a new boundary), Fig. 3c (differentiation changes).
- **Bearing on competence:** the strongest causal result I found in the 4DN-funded set. A boundary that exists only in stem cells can be removed or created at will, the local structure follows, and the cells' readiness to become heart cells changes with it.
- **Cannot show:** that the boundary itself carries the readiness. The same element is simultaneously a boundary, an enhancer and a transcription unit; deleting it also changed 353 and 144 genes in the two clones, including *HBL1*, a long non-coding RNA already known to hold back cardiomyocyte differentiation. The authors attribute the differentiation change to that transcriptional change, not to the lost boundary. No experiment separates the two. The word "competence" does not appear in the paper.

## Winick-Ng et al. 2021 — a title that says "encoded", and a study that cannot test it

Winick-Ng W, Kukalev A, Harabula I, Zea-Redondo L et al. *Cell-type specialization is encoded by specific chromatin topologies*. Nature 599, 684–691 (2021). [Article](https://doi.org/10.1038/s41586-021-04081-2) · PMC8612935

- **Read:** full text and all legends. Fig. 3 viewed as an image.
- **4DN link:** the acknowledgements name "National Institutes of Health Common Fund 4D Nucleome Program grants U54DK107977 and 1UM1HG011585".
- **System:** immunoGAM, a ligation-free method that reads contacts from thin nuclear slices, applied to about 1,000 cells each of three mouse brain cell types — oligodendroglia, hippocampal pyramidal neurons and midbrain dopaminergic neurons — compared with published mouse ES cell data.
- **Measured:**
  - About 2,300 TADs with a median length near 1 Mb. Compared two at a time, 78–89% of boundaries matched, as in earlier work; compared four ways, only 14% were shared by all cell types and 8% by all three brain types, and a third were unique to one.
  - Long genes (over 300 kb) "melt": 120–180 of 479 lost contact density, and the melting genes were more transcribed and more accessible.
  - *Rbfox1* imaged by cryo-FISH occupied 0.44 ± 0.17 µm² in ES cells and 0.59 ± 0.31 µm² in neurons, and moved away from the nucleolus into the nuclear interior (Fig. 3f–g).
  - Compartments: 12% of the genome moved B to A from ES cells to brain cells, 7% moved A to B. Silent sensory receptor gene clusters were pushed into the inactive B compartment and formed contacts spanning tens of megabases.
- **Figures that carry the claim:** Fig. 2b (boundaries differ between cell types), Fig. 3 (melting and relocation), Fig. 5c (long-range repressive contacts).
- **Bearing on competence:** worth naming precisely because the title is the closest thing in the 4DN corpus to the hypothesis. "Encoded" here means that the folding of a mature cell matches what that cell does. Every cell type was sampled once, in its finished state. Nothing was changed, nothing was followed over time, and no cell was asked to respond to anything.
- **Cannot show:** order or cause. The paper's own summary sentences are "tightly related to gene regulation mechanisms" and "intimately linked" — relationships, not instructions. Oligodendroglia had one biological replicate, and boundary calls agreed between neuron replicates only 59–65% of the time. The word "competence" does not appear.
- **Caution for reuse:** cite the title as a claim about cell-type specialization, not about developmental competence, and do not let the word "encoded" carry an argument the data do not make.

## Gabriele et al. 2022 — a CTCF loop exists only a few per cent of the time

Gabriele M, Brandão HB, Grosse-Holz S, Jha A et al. *Dynamics of CTCF and cohesin mediated chromatin looping revealed by live-cell imaging*. Science 376, 496–501 (2022). [Article](https://doi.org/10.1126/science.abn6583) · PMC9069445

- **Read:** full text and all legends. Figures read from legends only; no figure images were in the open-access package.
- **4DN link:** NIH UM1HG011536, on the 4DN programme grant list.
- **System:** mouse ESCs with both CTCF anchors of the 505 kb *Fbn2* TAD labelled with different fluorescent tags, watched live at 20-second intervals for over two hours, with degron lines for cohesin (RAD21), CTCF and the cohesin unloader WAPL.
- **Measured:**
  - The two anchors are fully looped only about 3–6.5% of the time.
  - When a loop forms it lasts a median of about 10–30 minutes. Over a 12-hour cell cycle it happens once or twice, for 20–45 minutes in total.
  - About 92% of the time the TAD is partly reeled in by one to three cohesins without both CTCF sites joined.
  - Removing WAPL raised the looped fraction to about 10%; removing cohesin or CTCF dropped it to about 2%.
  - The authors note that *Fbn2* is among the strongest quarter of loops on the contact map, so most loops of that size are weaker still.
- **Figures that carry the claim:** Fig. 3E,F (how often, how long), Fig. 4D (the anatomy of one TAD).
- **Bearing on competence:** a physical limit on what "encode" can mean. A contact map is an average over millions of cells. In any one cell, the loop that the map shows as a sharp dot is a brief, occasional event. Whatever a cell carries forward has to live in something more durable than the loop itself — the binding sites, the marks, the proteins — or in a statistical bias rather than a structure.
- **Cannot show:** anything about differentiation. One loop, one cell type, no cue, no response; the authors say this plainly.
