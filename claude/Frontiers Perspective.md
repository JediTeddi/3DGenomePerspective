# Chromosome folding and developmental competence: what the measurements can resolve

**Word count (main body): 2,788. Figures: 1. Tables: 1.**

**Keywords:** developmental competence, pluripotency, enhancer–promoter communication, chromosome conformation, loop extrusion, live-cell imaging, formative pluripotency, 4D nucleome

## Abstract

Developmental competence, the capacity of a cell to respond to an inductive signal, is widely said to be encoded in the three-dimensional folding of the genome. We argue that this claim is not yet supported, and that the obstacle is methodological. Competence is defined by an experiment: a signal is applied and responders are counted. For folding to encode it, a structure must be present before the genes it governs become active, must predict the response better than the transcription factors and histone modifications already measured at the same locus, and must change the response when altered alone. Almost no published study meets all three conditions, and the evidence from population contact maps has converged instead on a permissive role: folding sets which elements can reach one another, and transcription factors choose among them. We show that this conclusion rests on measurements that cannot resolve the quantity in question. Three live-imaging studies of the same gene in the same cell type reach opposite answers about whether transcription tracks enhancer proximity, and the answer follows probe placement, spatial precision and sampling interval rather than the locus. The highest-resolution of them finds that the productive encounter occurs below a hundred nanometres, completes in under a minute, and is actively produced by cohesin-mediated loop extrusion rather than found by diffusion. We propose a three-part statement in place of the permissive one, and identify the experiment that would test it in the formative epiblast, where competence is decided and no such measurement exists.

## 1 Introduction

Over roughly two days after implantation, the mammalian epiblast acquires the capacity to form all three germ layers and the germ line. Transcription factor networks turn over, enhancer repertoires are largely replaced, and the genome refolds. The temptation to read the refolding as the instruction is strong, and the vocabulary of the field has followed it: structures are described as encoding, poising or priming the fates a cell may adopt.

That refolding does not begin there. Chromosome architecture is assembled through the cleavage divisions that precede it (Figure 1). A/B compartments are barely detectable at the 2-cell stage, weak domains appear by the 4-cell stage, and domain strength rises through the 8-cell stage as cohesin occupancy increases, while compartment segregation remains weak into the blastocyst (Ke et al., 2017; Chen et al., 2019; Hou et al., 2025; Yu et al., 2025). By the time competence is at issue in the epiblast, the question is not whether the genome is folded but what the existing architecture does.

Competence is not a structural property. It is a measured capacity, established by applying a signal and counting the cells that respond, and it is distinct from commitment, in that a competent cell has not chosen a fate but has acquired the ability to choose one. Wang et al. (2015) provide the clearest direct measurement. Human embryonic stem cells were taken to definitive endoderm and then to a gut tube stage, and signals for pancreas, lung and liver were applied at each step; gut tube cells responded and endoderm cells one step earlier did not. The molecular correlate was H3K4me1, which marks enhancers that are available but not yet active: 55% of the enhancers later active in liver carried the mark at the competent stage, before any of them drove transcription, and FOXA factors already occupied 34.8% of pancreas enhancers. No conformation data were collected. The account is complete without them, and any claim that folding encodes competence has to improve on it.

The strongest genome-wide case for the other reading comes from reprogramming. Stadhouders et al. (2018) converted mouse pre-B cells to pluripotent cells synchronously enough to resolve seven stages, and found that changes in compartment association, domain connectivity and insulation strength more often preceded transcriptional changes than followed them: of twenty compartment-switching clusters, nine changed before expression and one after, and of sixteen connectivity clusters, seven preceded and none lagged. The ordering is specific rather than incidental. Although the reprogramming factors are present throughout, *Oct4*, already in the A compartment, is activated with no detectable topological change; *Nanog* follows the weakening of a border separating it from its superenhancer; *Sox2* follows the formation of a new border that insulates the gene with its enhancer. Stages were sampled two days apart, however, so any ordering faster than that is recorded as simultaneous, and the authors name perturbation as the experiment still missing.

The 4D Nucleome project, which has supplied most of the relevant instruments, has been candid on this point. Its progress paper states that causal links between chromosome conformation and transcription "are still strongly disputed" and that unequivocal models are lacking (Dekker et al., 2023). The word competence appears nowhere in it.

## 2 What would count as encoding

Chromosome folding could stand in three relationships to competence. It could be instructive, the folded state itself carrying the information about which fates are available; permissive, setting which enhancer can reach which promoter and so bounding what the cell is able to do without specifying what it will do; or consequent, changing as a result of the response. Only the first is encoding.

Establishing it requires three things. The structure must be present before the genes it governs become active. It must predict the later response better than the transcription factors, histone modifications and accessibility already measured at the same locus. And changing it alone, before the signal arrives, must change the response.

The one system in which all three have been met is not a contact map. In *Drosophila* neuroblasts, early-born neuron identity requires the transcription factor Hunchback, and the *hb* gene later moves to the nuclear lamina, where genes are generally repressed; the relocation coincides with the end of the competence window (Kohwi et al., 2013). A 250 bp element in the *hb* intron is required for the move. Deleting it reduced the fraction of *hb* copies at the lamina from 53.8% to 35.5% and raised the number of neurons responding to continuous Hunchback from 5.2 to 12.7, with no change in the timing of *hb* transcription or in total neuron number, while inserting the element into a reporter raised its lamina association from 21.6% to 46.7% and silenced it (Lucas et al., 2021). Because *hb* is switched off several divisions before it relocates, position closes competence without being the mechanism that silences the gene. The result is causal; it concerns radial position rather than contact; and it has no mammalian equivalent.

In mammalian work the third condition fails. Two experiments alter a structural element and observe a changed developmental outcome, and neither isolates structure. Deleting a transcribed HERV-H retrotransposon removes a pluripotency-specific domain boundary and raises cardiomyocyte yield, but the element is simultaneously a boundary, an enhancer and a transcription unit, and the authors attribute the phenotype to a transcriptional change (Zhang et al., 2019). Conversely, deleting an 8.2 kb scaffolding element at *Zfp608* weakens almost every loop across 3 Mb while leaving expression essentially unchanged (Jerković et al., 2026). Architecture can be dismantled while output is preserved, and it can be dismantled while output changes for other reasons. No published experiment changes folding alone and reads out competence.

## 3 The permissive reading, and the measurements behind it

The evidence assembled from contact maps supports the permissive relationship rather than the instructive one. Across ten mouse embryonic tissues, contact strength rose with enhancer activity by less than 1.5-fold on average while expression rose about 11-fold, and replacing the *Shh* limb enhancer with bacterial sequence left the contact intact while expression was lost: the contact is a route, not an instruction (Chen et al., 2024). In fly embryos sorted while fates were being specified, 1,157 contacts were shared between muscle and nerve and only 245 differed, and new contacts began to track activity only as tissues matured (Pollex et al., 2024). Contacts shared between alternative fates are the signature of a permissive arrangement.

Perturbation during differentiation points the same way. Degrading CTCF throughout neural differentiation prevented only 283 of 5,913 new promoter contacts from forming, and the genes that depended on it were those in enhancer-sparse neighbourhoods with no alternative route (Kubo et al., 2021). Removing the capacity to deposit H3K4me1 cut new promoter contacts from 2,545 to 529, yet only 228 of 1,303 neural genes failed to be induced (Kubo et al., 2024). Degrading the cohesin loader NIPBL through the pluripotency transitions left the genome-wide response correlated with normal cells at R = 0.86 to 0.96, while *Otx2* and *Foxa2* reached only about 70% and 60% of normal levels (Ni et al., 2025). Acute depletion of CTCF or cohesin leaves most enhancer–promoter contacts and most nascent transcription intact (Hsieh et al., 2022). The picture is one of amplitude and fidelity rather than permission.

A direct test of prediction points the same way. Pulecio et al. (2026) used CRISPR activation in undifferentiated human embryonic stem cells to ask which non-promoter regions can switch on a silent lineage gene with no differentiation signal at all. Competence in this operational sense exists before differentiation, and every competent region lay in the same TAD as its target, against 38.1% of the non-competent regions tested; but only a subset had strong pre-existing contact with the gene, and what predicted competence was occupancy by OCT4 and NANOG together with QSER1 and TET1, while H3K27me3 or H3K4me1 alone predicted poorly. Domain membership constrains which regions can act. It does not identify them.

The closest approach to priming in an actual embryo carries the same limitation. Xiang et al. (2020) found 479 developmental genes carrying unusually strong bivalent marks in the day 6.5 mouse epiblast, against 18 to 137 in other tissues, and showed that these genes contact one another strongly at exactly that stage, weakly before implantation and not at all in fibroblasts. Removing the methyltransferase KMT2B eliminated the active mark with few immediate expression changes, and two days later 20 of 72 bivalent genes failed to activate properly in the head: the right shape for a competence phenotype, an early change with a late consequence. But the perturbation removed a histone modification, the contacts themselves only tended to decrease, and the authors describe the role of clustering as speculation.

Two features of these studies deserve attention. They are population measurements of contact frequency, and they are bulk measurements of transcription. Both properties matter for what follows.

## 4 One locus, three studies, two answers

Proximity ligation counts joins between DNA segments across millions of cells. A dot on the resulting map is a frequency, not a distance and not a structure, and the gap between the two has been measured: live imaging of both CTCF anchors of the 505 kb *Fbn2* domain finds the fully looped state present only 3 to 6.5% of the time, with a median lifetime of 10 to 30 minutes, at a loop in the strongest quartile on the map (Gabriele et al., 2022). Resolution compounds the problem. Region Capture Micro-C revealed nested microcompartments that conventional maps had not shown and that existing loop callers did not detect (Goel et al., 2023); the structures were there, the measurement was not.

The consequence is visible in a disagreement about a single locus (Table 1). Alexander et al. (2019) placed operator arrays either side of the 111 kb separating *Sox2* from its control region in mouse embryonic stem cells, imaged them live at 20-second intervals with simultaneous MS2 readout, and found no relation between transcription and proximity by any of five tests: flat bursting across distance bins, no difference between bursting and non-bursting frames, burst-aligned traces indistinguishable from shuffled controls, and no correlation between a cell's mean distance and its activity. Their 3D distance uncertainty was 40 to 50 nm.

Li et al. (2020) measured the same locus in the same cell type with a catalytically dead Cas9 probe spanning under a kilobase, at roughly 20 nm precision, measuring to the MS2-tagged transcription site itself, and found the control region frequently within 180 nm of it. Cheng et al. (2026), using arrays knocked in 2.7 to 5 kb from Micro-C-predicted contact points at 28 nm precision and sub-second sampling, found that enhancer and promoter approach to a median of 100 nm or less before a burst begins, remain close while RNA is produced, and separate as it ends, with a delay matching polymerase elongation time.

Read as a series rather than a controversy, what changes is the measurement. The productive separation reported by the last study sits inside the lowest distance bin of the first, which runs from zero to 150 nm, so a difference confined to it cannot appear as a difference between bins; and the approach completes in under a minute, which a 20-second frame interval samples about four times. A second failure mode compounds the first. In fixed cells, *Nanog* transcription fell 8.5-fold across the naive-to-primed transition with no significant change in median promoter–enhancer distance for any of its four enhancers, yet alleles bearing a nascent transcript sat about 50 nm closer than those without (Stumberger et al., 2025). The association was present throughout; averaging over alleles removed it.

## 5 Proximity that is made rather than found

The more consequential finding concerns mechanism. If enhancer and promoter found each other by diffusion, encounter frequency would be set by how fast the intervening chromatin explores space. Measured directly, relative motion in the off state is strongly sub-diffusive, with an anomalous exponent near 0.2 to 0.3: a thousandfold increase in time raises the relative mean-square displacement only fourfold, and reaching the average separation of 200 to 250 nm takes hundreds of seconds (Cheng et al., 2026).

Against that background, cohesin depletion produces a contradiction that settles the mechanism. Degrading RAD21 did not change the confinement radius but raised relative diffusivity, halving the relaxation time, so a random-search model predicts more encounters and more bursts. The measurement showed fewer: burst frequency fell about twofold at *Klf4* and 1.3-fold at *Sox2*, with amplitude and duration essentially unchanged. Approaches before a burst are abrupt and monotonic, completing in a median under one minute, while separations are gradual and random, and RAD21 depletion abolishes that asymmetry. Deleting 42 kb between *Klf4* and its enhancer shortened the distance and raised burst frequency. The enhancer, at these genes, is delivered rather than awaited.

This qualifies the earlier perturbation results rather than contradicting them. A method that measures contact frequency across a population three hours after depletion, with bulk nascent transcription as the readout, is not sensitive to a change in how often bursts initiate at the subset of genes where cohesin performs the delivery. The structure is largely maintained; the rate at which the functional encounter is produced within it is not.

## 6 Where this leaves the formative state

Competence in the epiblast is decided in the formative window, and that is where the evidence is thinnest. Almost every conformational measurement of the formative state has been made in epiblast-like cells, which carry aberrantly high DNA methylation at the hypomethylated domains of *Pax6*, *Foxf1* and *Foxa2*, one gene for each germ layer, and produce no beating cardiomyocytes even after twelve days; self-renewing formative lines match the E6.5 epiblast far better, sharing 89% of their super-bivalent genes with it, but no conformational data exist for them (Wang et al., 2021). Multiway hubs in which promoters of mesodermal and endodermal genes contact enhancers "long before they are expressed" are reported without evidence that the contacts cause the later transcription (Lando et al., 2024).

Meanwhile the two best causal experiments in this window measure chromatin accessibility rather than contacts. ESRRB is required and sufficient for the mouse formative programme, and committed cells stop responding to naive signals while the direct targets of JAK/STAT, WNT and FGF remain unchanged, placing the change in how a signal is interpreted rather than in the signalling machinery (Carbognin et al., 2023). Supplying OTX2 for one hour opens 446 directly bound regions in epiblast-like cells; at day 4 of germline differentiation the same pulse still opens them but leaves a further 4,221 somatic regions closed, defining a competence window by the cells' changing answer to an identical input (Barbieri and Chambers, 2026). These are the designs in which a folding requirement would be visible. Neither measured folding.

## 7 Discussion

The permissive statement — that folding sets which elements are within reach and transcription factors choose among them — should be replaced by a three-part one. Folding sets reach. Transcription factors determine which element within that reach is competent to act; at *Myc*, the naive and formative enhancers are distinguished by the factors they bind within a neighbourhood whose architecture does not change (Li-Bao et al., 2024). And the rate at which a competent element is delivered to the promoter is a third variable, cohesin-dependent, rate-limiting for burst initiation, and invisible to bulk contact maps.

How far the third term extends is open. The ordering of effect sizes across *Klf4*, *Tbx3* and *Sox2* suggests it is a property of individual loci rather than of the genome, and the authors describe cohesin as fine-tuning rather than determining output for most genes (Cheng et al., 2026). The claim here is not that delivery explains competence, but that the measurements which appeared to exclude it could not have detected it.

One experiment would test this. The methods are demonstrated: a probe within a kilobase of the element, tens of nanometres of precision, sub-second sampling, simultaneous transcription readout, and a degron or deletion to perturb delivery. Applied to a gene that switches enhancers across the pluripotency transition, they would answer the question directly. *Myc* is the obvious candidate, because its naive and formative enhancers have been dissected in vivo, they sit in a neighbourhood whose architecture does not change, and they are told apart by the factors they bind. If the existing contact is sufficient, the formative enhancer should approach the promoter no differently once its factors are present. If delivery is rate-limiting, the approach kinetics should change with the state while the contact map does not — which is precisely the pattern that population measurements are constructed not to see.

Until that is done, the defensible claim remains narrower than the field's vocabulary. Three-dimensional organisation gates competence at specific loci, most clearly through radial position (Kohwi et al., 2013; Lucas et al., 2021), and it governs the amplitude, fidelity and rate with which a primed enhancer is converted into an active gene. No study has shown that folding carries competence information beyond what transcription factors and chromatin modifications already specify.

## Figure 1

![](claude/Figure1.png){width=6in}

**FIGURE 1 |** Chromosome folding is built during the cleavage divisions, so by the time competence is at issue the architecture already exists. **Top:** preimplantation stages, with the inner cell mass shaded in the blastocyst. **Middle:** the chromatin fibre within one nucleus. This row is a schematic: the same simulated fibre path is drawn at every stage and only its compaction into contiguous domains is varied, so the panels differ in tightening and in nothing else. It is illustrative and is not a measured polymer trace. **Bottom:** what has been measured. A/B compartments are barely detectable at the 2-cell stage and the parental genomes remain spatially separate (Du et al., 2017; Chen et al., 2019); weak TADs are detectable by the 4-cell stage (Hou et al., 2025); domain strength rises through cleavage as cohesin occupancy increases (Ke et al., 2017; Yu et al., 2025); and compartment segregation is still weak before implantation (Xiang et al., 2020). The morula column is interpolated between measured stages. TADs and compartments therefore consolidate on different schedules, and neither finishes before the epiblast forms.

## Table 1

**One locus, three studies, two answers.** Live-cell measurements of enhancer–promoter proximity at *Sox2* and other loci in mouse embryonic stem cells.

| | Alexander et al. (2019) | Li et al. (2020) | Cheng et al. (2026) |
| --- | --- | --- | --- |
| Probe | operator arrays, kb from the elements | dCas9 over <1 kb | arrays 2.7–5 kb from Micro-C contact points |
| Distance precision | 40–50 nm (3D) | ≈20 nm | 28 nm (2D) |
| Sampling interval | 20 s | fixed snapshots | sub-second |
| Distance measured to | a second DNA tag | the transcription site | a second DNA tag, with MS2 |
| Alleles in long-OFF states | included | not applicable | excluded |
| Finding at *Sox2* | mean 339 nm; no link to bursting | enhancer clusters within 180 nm of the transcription site | burst frequency falls 1.3-fold without cohesin |

## Author Contributions

[To be completed by the authors.]

## Funding

[To be completed by the authors.]

## Conflict of Interest

The authors declare that the research was conducted in the absence of any commercial or financial relationships that could be construed as a potential conflict of interest.

## References

Alexander, J. M., Guan, J., Li, B., Maliskova, L., Song, M., Shen, Y., Huang, B., Lomvardas, S., and Weiner, O. D. (2019). Live-cell imaging reveals enhancer-dependent Sox2 transcription in the absence of enhancer proximity. *eLife* 8, e41769. doi: 10.7554/eLife.41769

Barbieri, E., and Chambers, I. (2026). OTX2 controls chromatin accessibility to direct somatic versus germline differentiation. *EMBO Reports* 27, 341–366. doi: 10.1038/s44319-025-00622-2

Carbognin, E., Carlini, V., Panariello, F., Chieregato, M., Guerzoni, E., Benvegnù, D., Perrera, V., Malucelli, C., Cesana, M., Grimaldi, A., Mutarelli, M., Carissimo, A., Tannenbaum, E., Kugler, H., Hackett, J. A., Cacchiarelli, D., and Martello, G. (2023). Esrrb guides naive pluripotent cells through the formative transcriptional program. *Nature Cell Biology* 25, 643–657. doi: 10.1038/s41556-023-01131-x

Chen, X., Ke, Y., Wu, K., Zhao, H., Sun, Y., Gao, L., Liu, Z., Zhang, J., Tao, W., Hou, Z., Liu, H., Liu, J., and Chen, Z. (2019). Key role for CTCF in establishing chromatin structure in human embryos. *Nature* 576, 306–310. doi: 10.1038/s41586-019-1812-0

Chen, Z., Snetkova, V., Bower, G., Jacinto, S., Clock, B., Dizehchi, A., Barozzi, I., Mannion, B. J., Alcaina-Caro, A., Lopez-Rios, J., Dickel, D. E., Visel, A., Pennacchio, L. A., and Kvon, E. Z. (2024). Increased enhancer–promoter interactions during developmental enhancer activation in mammals. *Nature Genetics* 56, 675–685. doi: 10.1038/s41588-024-01681-2

Cheng, L., De, C., Li, J., Korff, R., and Pertsinidis, A. (2026). Mechanisms of transcription control by distal enhancers from single-gene nanoscopy. *Cell* 189, 8059–8076.e19. doi: 10.1016/j.cell.2026.09.028

Dekker, J., Alber, F., Aufmkolk, S., Beliveau, B. J., Bruneau, B. G., Belmont, A. S., Bintu, L., Boettiger, A., Calandrelli, R., Disteche, C. M., Gilbert, D. M., Gregor, T., Hansen, A. S., Huang, B., Huangfu, D., Kalhor, R., Leslie, C. S., Li, W., Li, Y., Ma, J., Noble, W. S., Park, P. J., Phillips-Cremins, J. E., Pollard, K. S., Rafelski, S. M., Ren, B., Ruan, Y., Shav-Tal, Y., Shen, Y., Shendure, J., Shu, X., Strambio-De-Castillia, C., Vertii, A., Zhang, H., and Zhong, S. (2023). Spatial and temporal organization of the genome: current state and future aims of the 4D Nucleome Project. *Molecular Cell* 83, 2624–2640. doi: 10.1016/j.molcel.2023.06.018

Du, Z., Zheng, H., Huang, B., Ma, R., Wu, J., Zhang, X., He, J., Xiang, Y., Wang, Q., Li, Y., Ma, J., Zhang, X., Zhang, K., Wang, Y., Zhang, M., Gao, J., Dixon, J., Wang, X., Zeng, J., and Xie, W. (2017). Allelic reprogramming of 3D chromatin architecture during early mammalian development. *Nature* 547, 232–235. doi: 10.1038/nature23263

Gabriele, M., Brandão, H. B., Grosse-Holz, S., Jha, A., Dailey, G. M., Cattoglio, C., Hsieh, T. S., Mirny, L., Zechner, C., and Hansen, A. S. (2022). Dynamics of CTCF- and cohesin-mediated chromatin looping revealed by live-cell imaging. *Science* 376, 496–501. doi: 10.1126/science.abn6583

Goel, V. Y., Huseyin, M. K., and Hansen, A. S. (2023). Region Capture Micro-C reveals coalescence of enhancers and promoters into nested microcompartments. *Nature Genetics* 55, 1048–1056. doi: 10.1038/s41588-023-01391-1

Hou, C., Tian, G., Hu, S., Chen, B., Li, X., Xu, B., Cao, Y., Le, W., Hu, R., Chen, H., Zhang, Y., Fang, Q., Zhang, M., Wang, Z., Zhang, Z., Zhang, J., Wei, Z., Yao, G., Wang, Y., Yin, P., Guo, Y., Tong, G., Teng, X., Sun, Y., Cao, Y., and Wu, J. (2025). RNA polymerase I is essential for driving the formation of 3D genome in early embryonic development in mouse, but not in human. *Genome Medicine* 17, 57. doi: 10.1186/s13073-025-01476-y

Hsieh, T. S., Cattoglio, C., Slobodyanyuk, E., Hansen, A. S., Darzacq, X., and Tjian, R. (2022). Enhancer-promoter interactions and transcription are largely maintained upon acute loss of CTCF, cohesin, WAPL or YY1. *Nature Genetics* 54, 1919–1932. doi: 10.1038/s41588-022-01223-8

Jerković, I., Di Stefano, M., Reboul, H., Szalay, M. F., Normanno, D., Paldi, F., Papadopoulos, G. L., Szabo, Q., Bantignies, F., and Cavalli, G. (2026). A scaffolding element rewires local 3D chromatin architecture during differentiation. *Nature Communications* 17, 10820. doi: 10.1038/s41467-026-77603-z

Ke, Y., Xu, Y., Chen, X., Feng, S., Liu, Z., Sun, Y., Yao, X., Li, F., Zhu, W., Gao, L., Chen, H., Du, Z., Xie, W., Xu, X., Huang, X., and Liu, J. (2017). 3D Chromatin Structures of Mature Gametes and Structural Reprogramming during Mammalian Embryogenesis. *Cell* 170, 367–381.e20. doi: 10.1016/j.cell.2017.06.029

Kohwi, M., Lupton, J. R., Lai, S., Miller, M. R., and Doe, C. Q. (2013). Developmentally-regulated subnuclear genome reorganization restricts neural progenitor competence in Drosophila. *Cell* 152, 97–108. doi: 10.1016/j.cell.2012.11.049

Kubo, N., Chen, P. B., Hu, R., Ye, Z., Sasaki, H., and Ren, B. (2024). H3K4me1 Facilitates Promoter-Enhancer Interactions and Gene Activation during Embryonic Stem Cell Differentiation. *Molecular Cell* 84, 1742–1752.e5. doi: 10.1016/j.molcel.2024.02.030

Kubo, N., Ishii, H., Xiong, X., Bianco, S., Meitinger, F., Hu, R., Hocker, J. D., Conte, M., Gorkin, D., Yu, M., Li, B., Dixon, J. R., Hu, M., Nicodemi, M., Zhao, H., and Ren, B. (2021). Promoter-proximal CTCF-binding promotes long-range-enhancer dependent gene activation. *Nature Structural & Molecular Biology* 28, 152–161. doi: 10.1038/s41594-020-00539-5

Lando, D., Ma, X., Cao, Y., Jartseva, A., Stevens, T. J., Boucher, W., Reynolds, N., Montibus, B., Hall, D., Lackner, A., Ragheb, R., Leeb, M., Hendrich, B. D., and Laue, E. D. (2024). Enhancer-promoter interactions are reconfigured through the formation of long-range multiway hubs as mouse ES cells exit pluripotency. *Molecular Cell* 84, 1406–1421.e8. doi: 10.1016/j.molcel.2024.02.015

Li, J., Hsu, A., Hua, Y., Wang, G., Cheng, L., Ochiai, H., Yamamoto, T., and Pertsinidis, A. (2020). Single-gene imaging links genome topology, promoter-enhancer communication and transcription control. *Nature Structural & Molecular Biology* 27, 1032–1040. doi: 10.1038/s41594-020-0493-6

Li-Bao, L., Díaz-Díaz, C., Raiola, M., Sierra, R., Temiño, S., Moya, F. J., Rodriguez-Perales, S., Santos, E., Giovinazzo, G., Bleckwehl, T., Rada-Iglesias, Á., Spitz, F., and Torres, M. (2024). Regulation of Myc transcription by an enhancer cluster dedicated to pluripotency and early embryonic expression. *Nature Communications* 15, 3931. doi: 10.1038/s41467-024-48258-5

Lucas, T., Hafer, T. L., Zhang, H. G., Molotkova, N., and Kohwi, M. (2021). Discrete cis-acting element regulates developmentally timed gene-lamina relocation and neural progenitor competence in vivo. *Developmental Cell* 56, 2649–2663.e6. doi: 10.1016/j.devcel.2021.08.020

Ni, Z., Ma, X., Do, S. C., Cheng, L., Glenn, R. A., Vierbuchen, T., and Pertsinidis, A. (2025). NIPBL-mediated 3D genome folding translates enhancer priming into gene activation and safeguards lineage fidelity during embryonic transitions. *bioRxiv*, 2025.12.30.686824. doi: 10.64898/2025.12.30.686824

Pollex, T., Rabinowitz, A., Gambetta, M. C., Marco-Ferreres, R., Viales, R. R., Jankowski, A., Schaub, C., and Furlong, E. E. M. (2024). Enhancer–promoter interactions become more instructive in the transition from cell-fate specification to tissue differentiation. *Nature Genetics* 56, 686–696. doi: 10.1038/s41588-024-01678-x

Pulecio, J., Tayyebi, Z., Liu, D., Wong, W., Luo, R., Damodaran, J. R., Kaplan, S. J., Hu, N., Cho, H. S., Yan, J., Murphy, D., Rickert, R. W., Shukla, A., Zhong, A., Torre, D., Li, Q., González, F., Yang, D., Li, W., Zhou, T., Apostolou, E., Leslie, C. S., and Huangfu, D. (2026). Functional chromatin signatures premark future lineage-specific enhancers. *Cell Genomics* 6, 101189. doi: 10.1016/j.xgen.2026.101189

Stadhouders, R., Vidal, E., Serra, F., Di Stefano, B., Le Dily, F., Quilez, J., Gomez, A., Collombet, S., Berenguer, C., Cuartero, Y., Hecht, J., Filion, G. J., Beato, M., Marti-Renom, M. A., and Graf, T. (2018). Transcription factors orchestrate dynamic interplay between genome topology and gene regulation during cell reprogramming. *Nature Genetics* 50, 238–249. doi: 10.1038/s41588-017-0030-7

Stumberger, G., Hörl, D., Tsouraki, D., Steinek, C., Oudelaar, A. M., Leonhardt, H., and Harz, H. (2025). Nanoscale dynamics of enhancer-promoter interactions during exit from pluripotency. *Nucleic Acids Research* 53, gkaf1255. doi: 10.1093/nar/gkaf1255

Wang, A., Yue, F., Li, Y., Xie, R., Harper, T., Patel, N. A., Muth, K., Palmer, J., Qiu, Y., Wang, J., Lam, D. K., Raum, J. C., Stoffers, D. A., Ren, B., and Sander, M. (2015). Epigenetic priming of enhancers predicts developmental competence of hESC-derived endodermal lineage intermediates. *Cell Stem Cell* 16, 386–399. doi: 10.1016/j.stem.2015.02.013

Wang, X., Xiang, Y., Yu, Y., Wang, R., Zhang, Y., Xu, Q., Sun, H., Zhao, Z., Jiang, X., Wang, X., Lu, X., Qin, D., Quan, Y., Zhang, J., Shyh-Chang, N., Wang, H., Jing, N., Xie, W., and Li, L. (2021). Formative pluripotent stem cells show features of epiblast cells poised for gastrulation. *Cell Research* 31, 526–541. doi: 10.1038/s41422-021-00477-x

Xiang, Y., Zhang, Y., Xu, Q., Zhou, C., Liu, B., Du, Z., Zhang, K., Zhang, B., Wang, X., Gayen, S., Liu, L., Wang, Y., Li, Y., Wang, Q., Kalantry, S., Li, L., and Xie, W. (2020). Epigenomic analysis of gastrulation identifies a unique chromatin state for primed pluripotency. *Nature Genetics* 52, 95–105. doi: 10.1038/s41588-019-0545-1

Yu, G., Xu, K., Xia, W., Zhang, K., Xu, Q., Li, L., Lin, Z., Liu, L., Liu, B., Du, Z., Chen, X., Fan, Q., Lai, F., Wang, W., Wang, L., Kong, F., Wang, C., Dai, H., Wang, H., and Xie, W. (2025). Establishment of chromatin architecture interplays with embryo hypertranscription. *Nature* 646, 208–217. doi: 10.1038/s41586-025-09400-5

Zhang, Y., Li, T., Preissl, S., Amaral, M. L., Grinstein, J., Farah, E. N., Destici, E., Qiu, Y., Hu, R., Lee, A. Y., Chee, S., Ma, K., Ye, Z., Zhu, Q., Huang, H., Fang, R., Yu, L., Belmonte, J. C. I., Wu, J., Evans, S. M., Chi, N. C., and Ren, B. (2019). Transcriptionally active HERV-H retrotransposons demarcate topologically associating domains in human pluripotent stem cells. *Nature Genetics* 51, 1380–1388. doi: 10.1038/s41588-019-0479-7
