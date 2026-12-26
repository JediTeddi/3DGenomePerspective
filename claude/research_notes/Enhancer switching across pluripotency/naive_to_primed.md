# What changes and what stays put between naive and primed pluripotency

Each entry below covers one paper: what was measured, which figures carry the claim, and what the study cannot show. These notes support the section "When existing contacts suffice and when new ones are required".

**Terms used here**

- **Naive and primed:** two states of cultured pluripotent stem cells. Naive cells resemble the pre-implantation embryo, primed cells the post-implantation epiblast, which is closer to gastrulation.
- **Isogenic:** the two cell populations have the same genome, so differences cannot come from genetic background.
- **ChIA-PET, Hi-C, promoter capture Hi-C (PCHi-C):** ways of reading which pieces of DNA touch. ChIA-PET reads only contacts held by a named protein; PCHi-C reads contacts anchored on promoters and so sees them in much greater depth.
- **Super-enhancer:** an unusually large, densely marked cluster of enhancers, usually next to a gene important for the cell's identity.
- **Insulated neighbourhood:** a loop closed by two CTCF sites, inside which enhancers act and outside which they mostly do not.
- **Bivalent:** carrying the active mark H3K4me3 and the repressive mark H3K27me3 at the same time, typical of developmental genes held ready but off.

## Ji et al. 2016 — the CTCF scaffold is shared; the enhancers on it are not

Ji X, Dadon DB, Powell BE, Fan ZP et al. *3D chromosome regulatory landscape of human pluripotent cells*. Cell Stem Cell 18, 262–275 (2016). [Article](https://doi.org/10.1016/j.stem.2015.11.007) · PMC4848748

- **Read:** full text and all legends. Figures read from legends only; no figure images were in the open-access package.
- **System:** isogenic naive and primed human ESCs. Cohesin (SMC1) ChIA-PET at about 4 kb resolution, with ChIP-seq for CTCF, H3K27ac, MED1, OCT4 and H3K27me3, RNA-seq, 3D DNA FISH and CRISPR deletions.
- **Measured:**
  - Cohesin sits in three kinds of place: about 29% at enhancers and promoters and about 57% at CTCF sites in naive cells, with a substantial Polycomb-associated fraction appearing in primed cells (Fig. 1B).
  - 35,286 high-confidence contacts in naive cells from about 88 million read pairs, and 46,257 in primed cells from about 125 million (Table S3).
  - 12,987 CTCF–CTCF loops in naive cells, covering 37% of the genome and 33% of protein-coding genes; 4 kb to over 800 kb, median 200 kb and one protein-coding gene each.
  - **80% of the naive CTCF–CTCF loops are also present in primed cells** (Fig. 2A). Only 125 loops were naive-specific and 28 primed-specific, and none of those contained a known pluripotency gene.
  - Enhancer–promoter contacts almost always stay inside a CTCF–CTCF loop (Figs. 3B, S3A).
  - 3D FISH: the two borders of a loop-spanned TAD are closer than an equally distant control locus (p < 10⁻²⁸, over 1,500 probe spots), and deleting the CTCF site at either end pushes them apart (p < 10⁻¹³) (Fig. 2D,E).
  - Deleting the CTCF anchors around *PRDM14* and *LEFTY1* barely changed those genes but substantially raised genes just outside the loop (Fig. 3C,D).
  - *KLF4* has a super-enhancer only in naive cells and is expressed fivefold higher there; *OTX2* has one only in primed cells and is expressed tenfold higher there. Both sit in the same loop structure in both states (Fig. 5D,E).
- **Figures that carry the claim:** Fig. 2A (loops preserved), Fig. 5D,E (expression changes inside unchanged loops), Fig. 3C,D (what the loop is for).
- **Bearing on the section:** the clearest statement of the "shared scaffold" position. A change of enhancer and a tenfold change in expression happen without the loop structure changing.
- **Cannot show:** contacts that cohesin does not hold. ChIA-PET reads only cohesin-associated contacts, and the authors estimate the dataset is about 50% saturated, so loops are undercounted and the shared fraction is an estimate from an incomplete set. No time course: two end states only.
- **Not 4DN:** NIH HG002668 and HD045022, the Simons Foundation and an Austrian FWF fellowship.

## Chovanec et al. 2021 — inside that scaffold, most of the wiring is rebuilt

Chovanec P, Collier AJ, Krueger C, Várnai C et al. *Widespread reorganisation of pluripotent factor binding and gene regulatory interactions between human pluripotent states*. Nature Communications 12, 2098 (2021). [Article](https://doi.org/10.1038/s41467-021-22201-4) · PMC8026613

- **Read:** full text and all legends. Figs. 2 and 4 viewed as images.
- **System:** isogenic naive and primed human PSCs. Hi-C plus promoter capture Hi-C over 22,101 promoters, ChIP-seq for histones and for OCT4, SOX2 and NANOG, DNA methylation, RNA-seq and 3D DNA FISH. About 130,000 annotated interactions.
- **Measured:**
  - 75,091 significant promoter contacts in naive cells and 83,782 in primed cells, of which **39,360 are shared — just under half** (Supplementary Fig. 1b).
  - 70% of TADs are shared, as in earlier work, but boundaries insulate 15% more strongly in primed cells (0.80 against 0.92).
  - Long contacts over 1 Mb are far commoner in primed cells: 889 against 480 by HiCCUPS, with aggregate peak enrichment rising from 1.32 to 3.19 (Fig. 2d,f).
  - The longest contacts in primed cells join bivalent regions at both ends. Of the top 1,000, 655 were bivalent in primed cells against 208 in naive, and only 37 of the contacts were detectable in naive cells, so they form anew (Fig. 3a).
  - 98% of long-range contacts in the whole dataset involve a bivalent promoter. The network they build spans 696 developmental genes, including *SHH*, *EN2*, *MNX1*, *HOX*, *DLX* and *GATA* families (Fig. 3c,d).
  - 3D FISH confirmed that *HOXD10/11* and *DLX1/2* are close in primed cells and no closer than a control locus in naive cells (Supplementary Fig. 7d).
  - Super-enhancers: 182 naive-specific, 62 primed-specific, about 600–700 shared. Of the genes they contact, **only 15% (170 of 1,101) are contacted in both states**; 641 only in naive, 290 only in primed (Fig. 4a,b).
  - Ordinary enhancers are more stable: 3,023 of 6,171 target genes (49%) are contacted in both states (Fig. 4e).
  - **Only a quarter of active enhancers are shared between the two states.**
  - Where OCT4, SOX2 and NANOG binding was lost, 74% of the contacts at that site were lost too (n = 4,294); where it was gained, 86% were gained (n = 247; p < 0.0001) (Fig. 6d).
  - Naive enhancers are switched off mainly by DNA methylation, which rises from about 25% to about 90%. Only 75 of them gain H3K27me3 instead, among them *GATA3*, *TFAP2A*, *NEUROG1* and *TBX3* (Fig. 5a–c).
  - TFAP2C, a naive factor, is enriched more than threefold at naive OSN sites but is absent from the sites OSN will occupy in primed cells, so it does not pre-mark them (Fig. 6g).
- **Figures that carry the claim:** Fig. 4b (super-enhancer targets differ), Fig. 6d (factor binding and contact change together), Fig. 3a,c (the new Polycomb network).
- **Bearing on the section:** the counterweight to Ji. The CTCF scaffold is largely kept, and almost everything hung on it is replaced. The two findings are compatible and together define the question: structure at one scale is stable while wiring at another is rebuilt.
- **Caution for reuse:** the text says "nearly all of the sub-networks that changed ... were larger in primed PSCs", but Fig. 2a labels the two quadrants 45.1% and 44.9%, so similar numbers of sub-networks shifted each way and it is the size of the change, not the count, that favours primed cells. Cite it as a claim about magnitude.
- **Cannot show:** cause or order. Two end states, no intermediate, no perturbation. Bulk data cannot say whether the contacts coexist in one cell. The authors note that active marks and factor binding do not guarantee that a region can drive expression.
- **Not 4DN:** BBSRC, MRC and an ERC Advanced Grant.

## Battle et al. 2019 — naive cells carry a much larger enhancer repertoire, dismantled in two steps

Battle SL, Doni Jayavelu N, Azad RN, Hesson J et al. *Enhancer chromatin and 3D genome architecture changes from naive to primed human embryonic stem cell states*. Stem Cell Reports 12, 1129–1144 (2019). [Article](https://doi.org/10.1016/j.stemcr.2019.04.004) · PMC6524944

- **Read:** full text and all legends. Figures read from legends only.
- **System:** the naive-derived Elf1 line in 2iL/I/F, the same line transitioning out of naive in activin and FGF, and primed H1 cells. RNA-seq, ChIP-seq for five histone marks, reduced-representation bisulfite sequencing and in situ DNase Hi-C at 40 kb.
- **Measured:**
  - H3K4me1, the mark of an available enhancer, covers over 9% of the naive genome: three times the primed figure and 1.7 times the transitioning one. Domains run beyond 50 kb (Fig. 1D).
  - Naive cells have over 47,000 state-specific enhancers against about 17,000 transitioning and about 14,000 primed. 55% of primed enhancers and 64% of transitioning ones are already marked in naive cells (Figs. 2A,B, S5A,B).
  - **77% of naive enhancers are decommissioned by the primed state, and in two steps**: H3K27ac is lost first, then H3K4me1 (Fig. 3A,B).
  - Most enhancers in every state carry H3K4me1 alone, that is, are poised rather than active: 67% naive, 84% transitioning, 73% primed (Fig. 2E).
  - Broad enhancers of 5 kb or more are about twenty times commoner in naive cells: 7,412 against 371, averaging 8.1 kb against 6.1 kb (Fig. S5G,H).
  - The naive repertoire is not random. 25–30% of the H3K4me1 genome is DNase-hypersensitive in ENCODE cells, fetal tissues contribute the largest overlap, and over 92% of the bases it covers are used as enhancers in at least one of 127 Roadmap cell types (Figs. 2C,D, S5C,D).
  - Bivalent promoters rise from 1,097 in naive to 2,674 in primed cells. Of the primed ones, about 60% are already bivalent in transitioning cells, and those were active in 42%, bivalent in 32% and poised in 20% of cases in naive cells (Fig. 1G).
  - TADs: 6,119 naive against 5,822 primed, mean size 420 kb against 444 kb, with 2,024 identical at 40 kb resolution and an average overlap of 319 kb. 427 of the extra naive TADs are primed TADs split in two (Figs. 5C, S7D,E).
  - Where boundaries do differ, the difference tracks chromatin: naive H3K4me1 and H3K27ac are enriched at differential boundaries (p < 5 × 10⁻⁵) and primed H3K27me3 likewise (p < 1 × 10⁻⁴) (Fig. 6A). At *HOXA* a naive domain runs across the cluster, which is active there, while a broad H3K27me3 boundary spans it in primed cells (Fig. 6B).
  - Compartments barely move: 23 regions A to B and 124 B to A (Fig. 6D).
- **Figures that carry the claim:** Fig. 2A,B (the size of the naive repertoire), Fig. 3A,B (two-step decommissioning), Fig. 6A,B (boundaries follow chromatin).
- **Bearing on the section:** reverses the usual direction of priming. Rather than acquiring marks for later use, naive cells start with a very large marked repertoire and lose most of it; what survives is what the primed state will use. It also gives the one clear case in which a boundary difference and a chromatin difference coincide.
- **Caution for reuse:** the naive and primed data come from different cell lines (Elf1 and H1), unlike the isogenic comparisons of Ji and Chovanec, so line differences cannot be excluded. The transitioning state is a culture condition, not a staged formative population.
- **Not 4DN:** the Tietze Foundation, NIH R01AR065952 and R01DK103667, and the US–Israel Binational Science Foundation.

## Stumberger et al. 2025 — expression falls 8.5-fold and the enhancer does not move

Stumberger G, Hörl D, Tsouraki D, Steinek C et al. *Nanoscale dynamics of enhancer–promoter interactions during exit from pluripotency*. Nucleic Acids Research 53, gkaf1255 (2025). [Article](https://doi.org/10.1093/nar/gkaf1255) · PMC12684394

- **Read:** full text and all legends. Figures read from legends only.
- **System:** mouse ESCs taken from naive to primed. Oligo DNA FISH and NOVA FISH with STED super-resolution microscopy, Tri-C for three-way contacts, and intron RNA FISH followed by DNA FISH to find which alleles had just transcribed. Five genes: *Nanog*, *Dppa3*, *Dnmt3a*, *Sox2*, *Prdm14*, each with at least three enhancers.
- **Measured:**
  - *Nanog* transcription falls about 8.5-fold, from 11% to 1.3% of *Gapdh*, with **no significant change in the median promoter–enhancer distance** for any of its four enhancers (Fig. 1B,E; n = 837–1,718 alleles per probe pair, three replicates).
  - The largest changes are at *Sox2*: the control region and a putative enhancer 1,280 kb away each move about 110 nm further from the promoter (Supplementary Fig. S7A).
  - *Dnmt3a* moves significantly further from its enhancer while being switched on, the opposite of the expected direction.
  - Tri-C finds a weak enrichment of three-way contacts at *Nanog* in naive cells, between the promoter and the −45 and −5 enhancers and between −45, −5 and +60, which is lost in primed cells (Fig. 2C).
  - By STED at a 200 nm threshold in naive cells, a promoter–enhancer pair is in contact on 55% of alleles, a three-way contact on 25% and a four-way contact on only 3% (Fig. 2F,G; n = 240 naive, 291 primed).
  - Separating alleles by whether they had just transcribed changes the picture. Where the nascent *Nanog* transcript sits within 0.25 µm of the promoter, the median enhancer–promoter distance is about 50 nm shorter than at 0.5 µm and about 90 nm shorter than at 1 µm (p < 0.05) (Fig. 3E). The same holds for *Dppa3*.
- **Figures that carry the claim:** Fig. 1E (no population change), Fig. 3E (change visible only on active alleles), Fig. 2F,G (multiway contacts are rare).
- **Bearing on the section:** explains why population averages can miss the thing being argued about. A gene can change expression by nearly an order of magnitude with no measurable change in average distance, while the alleles that are actually transcribing sit closer. It also puts a number on how rare multi-enhancer hubs are in single cells.
- **Caution for reuse:** fixed cells give one moment per allele, and the measurement detects the transcript rather than the initiating event, so the conformation seen is not necessarily the one at onset. The authors note their multiway frequencies are much higher than a recent preprint reports for the same locus, and cannot say which is right.
- **Not 4DN:** Deutsche Forschungsgemeinschaft.

## Li-Bao et al. 2024 — two enhancers hand one gene over, inside a sub-TAD that never changes

Li-Bao L, Díaz-Díaz C, Raiola M, Sierra R et al. *Regulation of Myc transcription by an enhancer cluster dedicated to pluripotency and early embryonic expression*. Nature Communications 15, 4000 (2024). [Article](https://doi.org/10.1038/s41467-024-48258-5) · PMC11087473

- **Read:** full text and all legends. Fig. 4 viewed as an image.
- **System:** mouse embryos and ESCs. Engineered chromosome rearrangements, a 231 kb BAC transgene carrying a fluorescent knock-in, 4C, CRISPR deletions of enhancers and of single transcription-factor motifs, published PLAC-seq and ChIP data, and co-culture competition assays. Three culture states: naive (SR + LIF + 2i), mixed (SR + LIF) and formative, two days in N2B27 with FGF and activin.
- **Measured:**
  - *Myc* sits in a 3 Mb gene desert at the junction of two TADs. Rearrangements removing most of that desert leave MYC normal in the E6.5 epiblast, so the information is local (Fig. 1b–h).
  - The active marks concentrate in a sub-TAD of about 210 kb carrying H3K27ac, H3K4me1, p300, FOXD3 and OCT4, NANOG and SOX2 (Fig. 1i). The authors name it the Early Embryonic Expression region.
  - A BAC covering it reproduces *Myc* expression in the blastocyst, in the E5.5–6.5 epiblast and in neuromesodermal progenitors, but not in differentiated tissues at E9.5 (Fig. 2b–g). 4C shows the transgene's contacts stop at the BAC's edges while the endogenous locus reaches beyond (Supplementary Fig. 3).
  - Within the region, **two enhancers divide the work between states**. Deleting enhancer 2, 6 kb, lowers MYC in naive conditions (p = 0.0371) and in mixed conditions (p = 0.0039) but not in formative conditions. Deleting enhancer 7-3, 3 kb, lowers MYC strongly in formative conditions (p < 0.0001) and in mixed conditions (p = 0.0004) but not in naive. They are renamed the naive and formative pluripotency enhancers (Fig. 4e–f; n = 353–3,416 cells per condition).
  - The same holds in the embryo and only in the epiblast. Deleting the naive enhancer lowers MYC in E3.5 epiblast cells but not trophectoderm, and leaves post-implantation embryos normal. Deleting the formative enhancer leaves E3.5 normal, lowers MYC sharply in the post-implantation epiblast but not the extraembryonic tissues, and is normal again by E9.5 (Fig. 5).
  - PLAC-seq shows the *Myc* promoter already contacting H3K27ac and Pol II regions densely across this sub-TAD, both enhancers among them, and sparsely beyond (Fig. 6a,b).
  - The two enhancers are told apart by which factors they bind, not by the core network. OCT4, SOX2, NANOG and BRD4 bind both; the naive enhancer additionally binds ESRRB, FOXD3, KLF4/5 and PRDM14, the formative one OTX2, ZIC3 and UTF1 (Fig. 6b,c). Deleting the ESRRB, KLF4/5 or FOXD3 motifs lowers *Myc* in naive conditions without abolishing the enhancer (Fig. 6e).
  - Deleting the sub-cluster that contains the formative enhancer costs about 34% of MYC in mixed conditions and about 37% on average, up to 59%, in formative conditions, and those cells are steadily outcompeted in co-culture over five days with increased non-autonomous cell death, while growing normally alone (Fig. 7e,h–j).
  - A third sub-cluster, containing the *Pvt1* promoter, limits rather than raises *Myc*: deleting it increases expression.
  - These enhancers are the least conserved group in the locus, below *Myc*'s own introns (Supplementary Fig. 11c).
- **Figures that carry the claim:** Fig. 4e–f (complementary enhancer use in culture), Fig. 5 (the same in vivo, stage- and tissue-specific), Fig. 6b,c (different factors on each).
- **Bearing on the section:** the cleanest example of enhancer succession. One promoter, one unchanged sub-TAD, two enhancers used in turn as the cell moves from naive to formative, and the handover is specified by stage-specific factors rather than by any change in folding. The authors read the sub-TAD as a permissive niche within which interactions are already available. It also shows the consequence is quantitative: a third less MYC is enough to lose a competition but not to stop the cells.
- **Caution for reuse:** the PLAC-seq and ChIP data are a meta-analysis of published datasets, not new measurements, and no conformation capture was done on the deletion lines, so the paper does not show directly that contacts are unchanged when an enhancer is removed. Homozygous deletions of two of the four sub-clusters could not be recovered, for unexplained reasons.
- **Not 4DN:** Spanish Agencia Estatal de Investigación PGC2018-096486-B-I00 and CEX2020-001041-S, EU Horizon 2020, and Comunidad de Madrid.

## Goel et al. 2023 — the contacts that join enhancers to promoters are not made by loop extrusion

Goel VY, Huseyin MK, Hansen AS. *Region Capture Micro-C reveals coalescence of enhancers and promoters into nested microcompartments*. Nature Genetics 55, 1048–1056 (2023). [Article](https://doi.org/10.1038/s41588-023-01391-1) · PMC10424778

- **Read:** full text and all legends. Figures read from legends only; no figure images were in the open-access package.
- **System:** mouse ESCs. Region Capture Micro-C, which adds tiling capture of five regions of 425 kb to 1,900 kb to the Micro-C protocol. Perturbations: RAD21 degradation by auxin for three hours, and triptolide for 45 minutes and four hours to stop transcription initiation.
- **Measured:**
  - Depth equivalent to about 317 billion unique genome-wide contacts at the *Klf1* region, roughly a hundredfold beyond the deepest published Micro-C, for modest sequencing; about 200 million unique contacts over 1 kb in the captured regions against 9–13 million for Tiled Micro-Capture-C (Fig. 1b, Extended Data Fig. 2c).
  - At *Sox2*, the single broad loop to the control region resolves into several separate focal contacts with sub-elements marked by Mediator and open chromatin (Fig. 2a).
  - In the two gene-dense regions, 132 anchors form 1,091 focal contacts, nested like a checkerboard: a mean of about 17 contacts per anchor over a mean length of about 240 kb, with one anchor forming 52 (Fig. 3a–d). The authors call these microcompartments.
  - The anchors are regulatory elements: about 46% promoters and about 21% enhancers, and those form far more contacts than CTCF and cohesin anchors, 24 and 18 against 5.5. **74% of the contacts are promoter–promoter or enhancer–promoter, and only 4% join anchors that carry CTCF and cohesin alone** (Fig. 3e–g).
  - Removing cohesin, 97% depletion in three hours, destroys the CTCF and cohesin loops and leaves the microcompartments largely intact, with individual promoter–promoter contacts strengthening or weakening (Fig. 4a–e).
  - Stopping transcription likewise leaves most of them intact, although some weaken and some strengthen, and some change direction between 45 minutes and four hours (Fig. 5a,c–e).
  - The authors propose microphase separation: active elements are preferentially sticky for one another and co-segregate into small punctate A compartments (Fig. 5f).
- **Figures that carry the claim:** Fig. 3e–g (what the anchors are), Fig. 4c (cohesin removed, contacts stay), Fig. 5e (transcription stopped, contacts stay).
- **Bearing on the section:** supplies the mechanism that makes the shared-scaffold result intelligible. If enhancer–promoter contacts arise because active elements stick to one another rather than because a loop is extruded between them, an enhancer that becomes active joins a neighbourhood that already exists, and no new structure has to be built. It also shows why a measurement at Hi-C depth can report a contact as unchanged when its fine structure has been rearranged.
- **Caution for reuse:** microcompartments were seen only in the two very gene-dense regions, and existing loop and compartment callers did not detect them, so the 132 anchors were identified by eye. The authors found no perturbation that disrupts them, did not show what they do for expression, and did not follow them through differentiation. Their result disagrees with preprints reporting that enhancer–promoter contacts weaken globally when Pol II is removed; they attribute the difference to depth, and cannot settle it.
- **4DN:** UM1HG011536, with NIH DP2GM140938 and R33CA257878 and NSF 2036037.
