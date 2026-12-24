# How well do the cultured states stand in for the epiblast?

Each entry below covers one paper: what was measured, which figures carry the claim, and what the study cannot show. These notes support the section on what human and mouse stem cell models reveal about the developing epiblast.

**Terms used here**

- **Epiblast:** the part of the embryo that will make the body. Before implantation it is a small group of cells inside the blastocyst; after implantation it grows and becomes the tissue that gastrulates.
- **Formative pluripotency:** the middle state, between naive and primed, in which cells become able to make all three germ layers and the germ line. In the mouse this is roughly embryonic day 5.5 to 6.5.
- **EpiLC:** epiblast-like cell, the usual culture stand-in for the formative state, made by treating naive cells with FGF and activin for one to two days. It is a transient population, not a self-renewing line.
- **FS cell / fPSC:** formative stem cell, a self-renewing line meant to hold the formative state rather than pass through it.
- **PGCLC:** primordial germ cell-like cell, the culture counterpart of the cells that will become eggs or sperm.
- **ATAC-seq and CUT&RUN:** ways of reading which DNA is open, and where a named protein sits.
- **Competence, as used here:** a cell's capacity to respond. Each of these papers measures it the right way — apply a signal or a factor, then count what responds.

## Wang et al. 2021 — a formative line matches the E6.5 epiblast, and the usual stand-in does not

Wang X, Xiang Y, Yu Y, Wang R et al. *Formative pluripotent stem cells show features of epiblast cells poised for gastrulation*. Cell Research 31, 526–541 (2021). [Article](https://doi.org/10.1038/s41422-021-00477-x) · PMC8089102

- **Read:** full text and all legends. Figures read from legends only.
- **System:** self-renewing formative stem cells (fPSCs) made from mouse ESCs by inhibiting Wnt, and also derived directly from E5.5 and E6.5 epiblasts and from iPSCs. Compared against naive ESCs, EpiLCs, EpiSCs and three other intermediate lines, and against embryo data, by RNA-seq, single-cell RNA-seq, ChIP-seq for H3K4me3 and H3K27me3, whole-genome bisulfite sequencing and differentiation assays.
- **Measured:**
  - Transcriptional deconvolution places fPSCs and FS-AXR closest to the epiblast at about E6.0–6.5, two other intermediate lines at about E5.5–6.0, naive ESCs at the E4.5 inner cell mass and EpiSCs at about E7.0 (Fig. 4a and Supplementary Fig. S4c). **The cultured "formative" lines do not all sit at the same developmental point.**
  - 4,765 genes separate fPSCs, ESCs and EpiSCs; 535 are higher in fPSCs, including *Otx2*, *Dnmt3b*, *Fgf5*, *Zic2/5*, *Utf1* and *Grhl2* (Fig. 4b,c).
  - On histone marks, unsupervised clustering puts fPSCs closest to the E6.5 epiblast among all the lines tested. **89% of the 329 super-bivalent genes in fPSCs are also super-bivalent in the E6.5 epiblast**; *Hoxa*, *Gata4* and *Pax2* are super-bivalent only in fPSCs and the embryo (Fig. 5c,d and Supplementary Fig. S6d).
  - H3K27me3 is described as "relatively low in EpiLCs" compared with fPSCs and the embryo (Fig. 5a).
  - **EpiLCs carry aberrantly high DNA methylation at the hypomethylated domains of *Pax6*, *Foxf1* and *Foxa2***, three germ-layer genes, which the authors read as a bias in later fate choice; EpiSCs show the same at the *Oct4* domain (Fig. 5h).
  - Differentiation matches that reading. fPSCs reach 94% Sox1-GFP-positive at day 2 against 73% for EpiLCs, 88% Foxa2-positive endoderm at day 5, and about 90% beating cardiomyocyte colonies — while **EpiLCs produced no beating cardiomyocytes even after twelve days** (Fig. 6a,e and Supplementary Fig. S8e).
  - Chimaerism fails for formative cells. fPSCs entered the inner cell mass of 18.7% of injected blastocysts against 100% for ESCs, reached the egg cylinder in 4.5% against 92%, and gave **no chimaeric pups among 181 born from 387 injected blastocysts**, against 18% for ESCs (Fig. 7b,c).
- **Figures that carry the claim:** Fig. 5c,d (super-bivalency shared with the embryo), Fig. 5h (EpiLC methylation defect), Fig. 6a,e (what each line can make).
- **Bearing on the section:** the single most useful fidelity check available. It shows that a formative line can be matched to a specific embryonic day on chromatin as well as transcription, and that **EpiLCs — the population used in almost every 3D genome study of the formative state — are epigenetically off at exactly the developmental genes those studies care about, and cannot make mesoderm.**
- **Caution for reuse:** the comparison lines (RSCs, FTW-ESCs, FS-AXR) come from published datasets rather than side-by-side experiments. The DNA methylation correlation with the E6.5 epiblast is R = 0.62, a moderate figure the paper does not dwell on. No chromosome conformation was measured in any of these cells.
- **Cannot show:** that the EpiLC methylation difference causes the differentiation failure; the two are observed together. The chimaerism result is also consistent with formative cells simply being out of register with a blastocyst host rather than deficient.

## Carbognin et al. 2023 — the factor that drives the mouse formative programme is absent from human naive cells

Carbognin E, Carlini V, Panariello F, Chieregato M et al. *Esrrb guides naive pluripotent cells through the formative transcriptional program*. Nature Cell Biology 25, 643–657 (2023). [Article](https://doi.org/10.1038/s41556-023-01131-x) · PMC7614557

- **Read:** full text and all legends. Figures read from legends only; no figure images were in the open-access package.
- **System:** mouse ESCs released from 2i and LIF and followed every 12 hours through the reversible phase into commitment. RNA-seq time course, ATAC-seq, ESRRB ChIP-seq, knockdown, three CRISPR knockout clones, a doxycycline-inducible *Esrrb* transgene and conversion to formative stem cells.
- **Measured:**
  - Cells keep full self-renewal capacity for 48 hours after signal withdrawal and have all committed by 84 hours; from 2i without LIF the same sequence runs about 24 hours earlier (Fig. 1b).
  - Six gene signatures emerge, with the two formative ones peaking at 24–36 and 60 hours. Mapped onto embryo data, the naive signatures match E4.5, the formative signatures E5.5 and the committed signatures E6.5 (Fig. 1d).
  - **Committed cells no longer respond to 2i and LIF, yet the direct targets of JAK/STAT, WNT and FGF are not significantly changed** (Extended Data Fig. 2c). The authors conclude that "commitment is associated with a change in the interpretation of external signals" — competence lost without the signalling machinery changing.
  - Accessible regions turn over in a set order: SOX, TCF3, ESRRB and KLF motifs in 2i and LIF; ESRRB, KLF, NFYA/B with SMAD3 and ETS through the reversible phase; ZIC3 and OTX2 appearing at 48 hours; TEAD, SOX, JUN/FOS, ZIC3 and OTX2 after commitment (Fig. 2b).
  - *Esrrb* mRNA falls about 90% by 48 hours while the protein persists; the protein is undetectable at 96 hours, and its intronic enhancer loses H3K27ac and H3K4me3 and gains H3K27me3 (Fig. 2f and Extended Data Fig. 4a,b).
  - **ESRRB is both sufficient and required for the formative programme.** Forced expression keeps cells able to form naive colonies at 96 hours and induces 57 formative genes; knockout lowers 148 formative genes and 84 naive genes while raising 278 committed genes; acute removal during the window impairs induction of 128 formative genes including *Otx2*, *Utf1*, *Dnmt3a* and *Dnmt3b* (Figs. 3c–e, 5d,e and 6e,f).
  - Knockout cells cannot be stabilised as formative stem cells: they collapse after passage 3, lose OTX2 by passage 2, and turn on *Nes*, *Hand1*, *Foxa2* and *Cdkn1c* instead, with no difference in apoptosis or cell stress (Fig. 6g,h).
  - ESRRB is detectable only in the first 48 hours of formative stem cell derivation and not in established lines, so its role is in entering the state rather than holding it.
- **Figures that carry the claim:** Fig. 6e,f (acute removal, formative genes fail), Fig. 6g,h (no formative line without it), Extended Data Fig. 2c (signalling intact, response changed).
- **Bearing on the section:** two things. First, it is a clean competence result in the formative window: the cells stop responding while the receptors and pathway targets stay put, so the change is in how the signal is read. Second, and decisively for the species question, **ESRRB is not expressed in human naive cells or in the human epiblast**, so the factor that is required and sufficient here has no counterpart in the human models the review also relies on.
- **Caution for reuse:** the timing is specific to the medium — 2i without LIF runs a day faster than 2i with LIF — so any "24 h formative" figure quoted from another paper is a statement about that paper's medium, not about a developmental stage.
- **Cannot show:** anything about conformation. No contacts were measured. The embryo mapping is transcriptional, by signature enrichment, not a direct comparison with embryo cells.

## Barbieri and Chambers 2026 — a competence window measured directly, in the formative state

Barbieri E, Chambers I. *OTX2 controls chromatin accessibility to direct somatic versus germline differentiation*. EMBO Reports 27, 341–366 (2026); published online 8 December 2025. [Article](https://doi.org/10.1038/s44319-025-00622-2) · PMC12852747

- **Read:** full text and all legends. Fig. 6 viewed as an image.
- **System:** mouse ESCs taken to EpiLCs at 44 hours and then to either primordial germ cell-like cells or somatic cells. CUT&RUN for OTX2 and ATAC-seq in wild-type and *Otx2*-null cells, plus an OTX2–ERT2 fusion that enters the nucleus within 20 minutes of tamoxifen, allowing the factor to be supplied at chosen times.
- **Measured:**
  - 7,136 OTX2-bound regions: 4,443 EpiLC-specific, 1,429 ESC-specific, 1,264 common, mostly distal. The EpiLC-specific sites carry ZIC motifs, the ESC-specific and common sites SOX and KLF motifs (Figs. 1B,C and EV1D).
  - Losing OTX2 does not change accessibility globally — wild-type and null cells cluster together — but 1,246 regions are less open in null EpiLCs and 3,028 more open (Fig. 2B,F). The 3,028 are naive regions that have failed to close, and OTX2 binds almost none of them, so that part is indirect (Fig. EV3B,C).
  - OTX2 binds 36% (446 of 1,246) of the regions it keeps open in EpiLCs, against under 10% in ESCs; 91% of those 446 are distal (Fig. 3B–D).
  - Supplying OTX2 for **one hour** raises accessibility at those 446, and six hours raises it further; *Fgf5* enhancer E2 opens from baseline and *Fgf5* mRNA returns to wild-type levels (p = 0.4976 against wild type) (Fig. 4B–F).
  - Most OTX2-bound sites, 5,261 of them, do not respond to OTX2 at all and carry OCT–SOX motifs, so their accessibility rests on OCT4 and SOX2 instead (Figs. EV4A–C).
  - Holding OTX2 on through germline differentiation opens 4,221 additional somatic regions, enriched for OTX2 motifs (p = 1 × 10⁻²⁹²) and associated with nervous system development (Fig. 6A–D).
  - **The window closes.** At day 4 in germline medium, a one- or six-hour pulse of OTX2 still opens the 1,246 EpiLC regions, but the 4,221 additional regions no longer respond and stay closed (Fig. 6E,F). Accessibility at the 1,246 also needs OTX2 continuously: withdrawing it after day 2 closes them again by day 4 (Fig. 5E,F).
- **Figures that carry the claim:** Fig. 6F (the same factor, the same dose, a different answer by stage), Fig. 4B–D (one hour is enough), Fig. 5E,F (accessibility needs the factor maintained).
- **Bearing on the section:** the best causal competence experiment in the formative state, and it is about accessibility rather than folding. A single factor is supplied at different times and the cells' answer changes; the window shuts between day 2 and day 4 of germline differentiation. If folding gated competence here, this is the design that would show it — and no conformation was measured.
- **Caution for reuse:** the comparison that stands for germline against somatic is between genotypes and media (null cells with cytokines against wild-type cells without), because the surface markers that distinguish the two do not appear until day 4. The paper says so plainly, but the 22,499 and 24,864 differentially accessible regions quoted from that comparison carry the confound.
- **Cannot show:** that OTX2 acts alone. The 800 weaker regions appear to need OTX2 together with ZIC factors, and the authors do not separate them.
- **Not 4DN:** MRC MR/T003162/1 and a Marie Skłodowska-Curie fellowship.

## Pastor et al. 2018 — the same gene, different enhancers in human and mouse

Pastor WA, Liu W, Chen D, Ho J et al. *TFAP2C regulates transcription in human naive pluripotency by opening enhancers*. Nature Cell Biology 20, 553–564 (2018). [Article](https://doi.org/10.1038/s41556-018-0089-0) · PMC5926822

- **Read:** full text and all legends. Figures read from legends only; no figure images were in the open-access package.
- **System:** human ESCs in a naive condition (five inhibitors with LIF, activin and FGF2) and a primed condition, with ATAC-seq, published ChIP-seq, DNA methylation, CRISPR deletion and luciferase assays. Crucially, also **ATAC-seq on eight pooled pre-implantation human blastocysts**.
- **Measured:**
  - Naive-specific open regions are strongly enriched for the AP2 motif and for KLF; primed-specific regions for ZIC (Fig. 1F,G).
  - The embryo check works, with a caveat the authors state. Naive-specific peaks are markedly more open in the blastocyst than primed peaks, and AP2 and KLF motifs are enriched in both blastocyst and naive cells. But the day-6 blastocyst is mostly trophoblast, so it shows less signal near *NANOG* and more near *GATA3* than naive cells do (Fig. 2A–G).
  - Naive-specific peaks are hypomethylated in two different naive culture conditions, 5iLAF and t2iLGö, and lose methylation between the oocyte and blastocyst more than surrounding sequence does (Supplementary Fig. 2B–D).
  - **The *OCT4* locus is wired differently in the two species.** In mouse, a proximal enhancer drives the post-implantation epiblast and a distal enhancer the inner cell mass and germ cells. In the human blastocyst neither is open; two elements downstream of the start site are. One of them, conserved across placental mammals, is open and TFAP2C-bound in naive human cells and **is not open in naive mouse cells**. Mutating its AP2 or KLF site removes its reporter activity, and deleting it leaves *OCT4* and self-renewal normal in the primed state but causes loss of *OCT4* and differentiation on reversion to naive (Fig. 8A–F).
  - The species difference extends to the factor. *Tfap2c*-null mice reach the blastocyst, null mouse ESCs can be derived and pass tetraploid complementation, and *Tfap2a*/*Tfap2c* double mutants still form an epiblast; in mouse the factor is a trophoblast gene, while human inner cell mass and pre-implantation epiblast keep high TFAP2C.
- **Figures that carry the claim:** Fig. 2A–C (naive peaks open in the embryo), Fig. 8A–F (a human-specific *OCT4* enhancer).
- **Bearing on the section:** the concrete form of the species problem. It is not that human and mouse pluripotency differ in degree; the same master gene is driven by different elements, and a factor dispensable in one species is required in the other. Any statement about which enhancer a promoter chooses is species-specific by default.
- **Caution for reuse:** the embryo ATAC-seq pools eight whole blastocysts, so it is a mixture dominated by trophoblast rather than a measurement of the epiblast. It validates that the elements exist in vivo; it does not show they are open in epiblast cells specifically.
- **Cannot show:** that the intronic enhancer is used in the embryo. The deletion was tested in cultured cells reverting to naive, not in an embryo.
