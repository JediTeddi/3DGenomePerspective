# Chromosome folding and developmental competence: what the measurements can resolve

**Word count (main body): 2,311. Figures: 1. Tables: 1.**

**Keywords:** developmental competence, pluripotency, enhancer–promoter communication, chromosome conformation, loop extrusion, live-cell imaging, formative pluripotency, 4D nucleome

## Abstract

Developmental competence, the capacity of a cell to respond to an inductive signal, is widely said to be encoded in the three-dimensional folding of the genome. We argue that this claim is not yet supported, and that the obstacle is methodological. Competence is defined by an experiment: a signal is applied and responders are counted. For folding to encode it, a structure must be present before the genes it governs become active, must predict the response better than the transcription factors and histone modifications already measured at the same locus, and must change the response when altered alone. Almost no published study meets all three conditions, and the evidence from population contact maps has converged instead on a permissive role: folding sets which elements can reach one another, and transcription factors choose among them. We show that this conclusion rests on measurements that cannot resolve the quantity in question. Three live-imaging studies of the same gene in the same cell type differ in how closely transcription tracks enhancer proximity. They also differ in probe placement, spatial precision and sampling interval. With sub-second sampling, investigators observed enhancers and promoters approach within about a hundred nanometres in under a minute and found that cohesin-mediated loop extrusion promotes these encounters. We propose that the frequency of enhancer encounters can influence how often transcription begins and suggest how to test this idea in the formative epiblast.

## 1 Introduction

In mice, a single blastomere from a 2-cell embryo (Figure 1) can give rise to both the embryo and the extraembryonic tissues needed for development to term (Maemura et al., 2021). This capacity, known as totipotency, coincides with weakly defined chromatin domains at the 2-cell stage (Ke et al., 2017).

The transcription factor SALL4 helps organise chromatin before fertilisation. Mouse oocytes lacking *Sall4* fail to form the characteristic ring of condensed chromatin around the nucleolus (Xu et al., 2017). During mouse fibroblast reprogramming, SALL4 recruits the NuRD chromatin remodelling complex to reduce accessibility at somatic genes (Wang et al., 2023).

In culture, mouse totipotent blastomere-like cells have more *Sall4* RNA than embryonic stem cells, even though the *Sall4* locus makes fewer contacts with active chromatin (Fu et al., 2026). Whether SALL4 itself shapes chromosome folding in totipotent mouse blastomeres remains an open question.

## 2 What would count as encoding

The *Sall4* example raises a broader question. Can chromosome contacts predict developmental competence, the ability of a cell to respond to a signal? Folding could relate to competence in three ways. It could be instructive, the folded state itself carrying the information about which fates are available; permissive, setting which enhancer can reach which promoter and so bounding what the cell is able to do without specifying what it will do; or consequent, changing as a result of the response. Only the first is encoding.

Establishing it requires three things. The structure must be present before the genes it governs become active. It must predict the later response better than the transcription factors, histone modifications and accessibility already measured at the same locus. And changing it alone, before the signal arrives, must change the response.

The strongest evidence concerns position within the nucleus. In *Drosophila* neuroblasts, early-born neuron identity requires the transcription factor Hunchback, and the *hb* gene later moves to the nuclear lamina, where genes are generally repressed; the relocation coincides with the end of the competence window (Kohwi et al., 2013). A 250 bp element in the *hb* intron is required for the move. Deleting it reduced the fraction of *hb* copies at the lamina from 53.8% to 35.5% and raised the number of neurons responding to continuous Hunchback from 5.2 to 12.7, with no change in the timing of *hb* transcription or in total neuron number, while inserting the element into a reporter raised its lamina association from 21.6% to 46.7% and silenced it (Lucas et al., 2021). Because *hb* is switched off several divisions before it relocates, position closes competence without being the mechanism that silences the gene. The result is causal; it concerns radial position rather than contact; and it has no mammalian equivalent.

Two mammalian studies illustrate the difficulty of isolating the contribution of folding. Deleting a transcribed HERV-H retrotransposon removes a pluripotency-specific domain boundary and raises cardiomyocyte yield, but the element is simultaneously a boundary, an enhancer and a transcription unit, and the authors attribute the phenotype to a transcriptional change (Zhang et al., 2019). Conversely, deleting an 8.2 kb scaffolding element at *Zfp608* weakens almost every loop across 3 Mb while leaving expression essentially unchanged (Jerković et al., 2026). Neither experiment isolates the effect of folding on the response to an inductive signal.

## 3 The permissive reading, and the measurements behind it

The evidence assembled from contact maps supports the permissive relationship rather than the instructive one. Across ten mouse embryonic tissues, contact strength rose with enhancer activity by less than 1.5-fold on average while expression rose about 11-fold, and replacing the *Shh* limb enhancer with bacterial sequence left the contact intact while expression was lost: the contact is a route, not an instruction (Chen et al., 2024). In fly embryos sorted while fates were being specified, 1,157 contacts were shared between muscle and nerve and only 245 differed, and new contacts began to track activity only as tissues matured (Pollex et al., 2024). Contacts shared between alternative fates are the signature of a permissive arrangement.

Perturbation during differentiation points the same way. Degrading CTCF throughout neural differentiation prevented only 283 of 5,913 new promoter contacts from forming, and the genes that depended on it were those in enhancer-sparse neighbourhoods with no alternative route (Kubo et al., 2021). Disrupting the catalytic activity of KMT2C and KMT2D cut new promoter contacts from 2,545 to 529, yet only 228 of 1,303 neural genes failed to be induced (Kubo et al., 2024). In a preprint, depletion of the cohesin loader NIPBL during pluripotency transitions left the genome-wide response correlated with normal cells at R = 0.86 to 0.96, while *Otx2* and *Foxa2* reached only about 70% and 60% of normal levels (Ni et al., 2025). Acute depletion of CTCF or cohesin leaves most enhancer–promoter contacts and most nascent transcription intact (Hsieh et al., 2022). The picture is one of amplitude and fidelity rather than permission.

A study of enhancer function used CRISPR activation in undifferentiated human embryonic stem cells to ask which non-promoter regions can switch on a silent lineage gene in the absence of a differentiation signal (Pulecio et al., 2026). Competence in this operational sense exists before differentiation, and every competent region lay in the same topologically associating domain (TAD) as its target, against 38.1% of the non-competent regions tested; but only a subset had strong pre-existing contact with the gene, and what predicted competence was occupancy by OCT4 and NANOG together with QSER1 and TET1, while H3K27me3 or H3K4me1 alone predicted poorly. Domain membership constrains which regions can act. It does not identify them.

The closest approach to priming in an actual embryo carries the same limitation. In the embryonic day 6.5 mouse epiblast, 479 developmental genes carried unusually strong bivalent marks, compared with 18 to 137 in other tissues. These genes contacted one another strongly at that stage, weakly before implantation and rarely in fibroblasts (Xiang et al., 2020). Removing the methyltransferase KMT2B eliminated the active mark with few immediate expression changes, and two days later 20 of 72 bivalent genes failed to activate properly in the head: the right shape for a competence phenotype, an early change with a late consequence. But the perturbation removed a histone modification, the contacts themselves only tended to decrease, and the authors describe the role of clustering as speculation.

Population averages can obscure short encounters between enhancers and promoters on individual alleles.

## 4 One locus, three studies, two answers

Proximity ligation counts joins between DNA segments across millions of cells. A dot on the resulting map is a frequency, not a distance and not a structure, and the gap between the two has been measured: live imaging of both CTCF anchors of the 505 kb *Fbn2* domain finds the fully looped state present only 3 to 6.5% of the time, with a median lifetime of 10 to 30 minutes, at a loop in the strongest quartile on the map (Gabriele et al., 2022). Resolution compounds the problem. Region Capture Micro-C revealed nested microcompartments that conventional maps had not shown and that existing loop callers did not detect (Goel et al., 2023); the structures were there, the measurement was not.

The consequence is visible in a disagreement about a single locus (Table 1). In one study, researchers placed operator arrays on either side of the 111 kb separating *Sox2* from its control region in mouse embryonic stem cells, imaged them live at 20-second intervals with simultaneous MS2 readout, and found no relation between transcription and proximity across five tests. Burst frequency was similar across distance bins, and burst-aligned traces resembled shuffled controls. The uncertainty in 3D distance was 40 to 50 nm (Alexander et al., 2019).

A second study used a catalytically inactive Cas9 probe spanning less than a kilobase and measured distances to the MS2-tagged transcription site with roughly 20 nm precision. The control region frequently lay within 180 nm of the active site (Li et al., 2020). A third study placed arrays 2.7 to 5 kb from contact points predicted by Micro-C and imaged them with 28 nm precision at sub-second intervals. Enhancer and promoter approached to a median separation of 100 nm or less before a burst, remained close during RNA production and separated as the burst ended, with a delay consistent with polymerase elongation time (Cheng et al., 2026).

The three studies differ in what they can resolve. The first grouped all distances below 150 nm together and sampled only a few frames during an approach lasting less than a minute. The second required an active transcription site as a reference point. Averaging over alleles can also obscure a relationship. In fixed cells, *Nanog* transcription fell 8.5-fold across the naïve-to-primed transition with no significant change in median promoter–enhancer distance for any of its four enhancers, yet alleles bearing a nascent transcript sat about 50 nm closer than those without (Stumberger et al., 2025). The association was present throughout; averaging over alleles removed it.

## 5 Proximity that is made rather than found

The more consequential finding concerns mechanism. If enhancer and promoter found each other by diffusion, encounter frequency would be set by how fast the intervening chromatin explores space. Measured directly, relative motion in the off state is strongly sub-diffusive, with an anomalous exponent near 0.2 to 0.3: a thousandfold increase in time raises the relative mean-square displacement only fourfold, and reaching the average separation of 200 to 250 nm takes hundreds of seconds (Cheng et al., 2026).

Cohesin depletion provides a test of the diffusion model. Degrading RAD21 did not change the confinement radius but raised relative diffusivity, halving the relaxation time, so a random-search model predicts more encounters and more bursts. The measurement showed fewer: burst frequency fell about twofold at *Klf4* and 1.3-fold at *Sox2*, with amplitude and duration essentially unchanged. Approaches before a burst are abrupt and monotonic, completing in a median under one minute, while separations are gradual and random, and RAD21 depletion abolishes that asymmetry. Deleting 42 kb between *Klf4* and its enhancer shortened the distance and raised burst frequency. These observations support a role for cohesin in bringing enhancers and promoters together at these genes (Cheng et al., 2026).

This qualifies the earlier perturbation results rather than contradicting them. A method that measures contact frequency across a population three hours after depletion, with bulk nascent transcription as the readout, is not sensitive to a change in how often bursts initiate at the subset of genes where cohesin performs the delivery. The structure is largely maintained; the rate at which the functional encounter is produced within it is not.

## 6 Where this leaves the formative state

Competence in the epiblast is decided in the formative window, and that is where the evidence is thinnest. Almost every conformational measurement of the formative state has been made in epiblast-like cells, which carry aberrantly high DNA methylation at the hypomethylated domains of *Pax6*, *Foxf1* and *Foxa2*, one gene for each germ layer, and produce no beating cardiomyocytes even after twelve days; self-renewing formative lines match the E6.5 epiblast far better, sharing 89% of their super-bivalent genes with it, but no conformational data exist for them (Wang et al., 2021). Multiway hubs in which promoters of mesodermal and endodermal genes contact enhancers "long before they are expressed" are reported without evidence that the contacts cause the later transcription (Lando et al., 2024).

Meanwhile the two best causal experiments in this window measure chromatin accessibility rather than contacts. ESRRB is required and sufficient for the mouse formative programme, and committed cells stop responding to naïve signals while the direct targets of JAK/STAT, WNT and FGF remain unchanged, placing the change in how a signal is interpreted rather than in the signalling machinery (Carbognin et al., 2023). Supplying OTX2 for one hour opens 446 directly bound regions in epiblast-like cells; at day 4 of germline differentiation the same pulse still opens them but leaves a further 4,221 somatic regions closed, defining a competence window by the cells' changing answer to an identical input (Barbieri and Chambers, 2026). These are the designs in which a folding requirement would be visible. Neither measured folding.

## 7 Discussion

We propose that chromosome folding constrains which enhancers a promoter can reach. Within that range, transcription factors help determine which enhancers are active. The naïve and formative enhancers of *Myc*, for example, bind distinct combinations of transcription factors within the same regulatory neighbourhood (Li-Bao et al., 2024). A third variable is how often an active enhancer approaches its promoter. At some loci, cohesin influences this rate and thereby the frequency of transcriptional bursts (Cheng et al., 2026).

How far the third term extends is open. The ordering of effect sizes across *Klf4*, *Tbx3* and *Sox2* suggests it is a property of individual loci rather than of the genome, and the authors describe cohesin as fine-tuning rather than determining output for most genes (Cheng et al., 2026). Population contact maps alone cannot resolve how often a productive encounter occurs in an individual cell.

One experiment would test this. The methods are demonstrated: a probe within a kilobase of the element, tens of nanometres of precision, sub-second sampling, simultaneous transcription readout, and a degron or deletion to perturb delivery. Applied to a gene that switches enhancers across the pluripotency transition, they would answer the question directly. The two *Myc* enhancers provide a test case because their contributions to epiblast expression change across implantation (Li-Bao et al., 2024). If an existing contact suffices, the formative enhancer could take over transcriptional control without a change in encounter frequency. If encounters limit burst initiation, changing their frequency should alter the fraction of cells that increase *Myc* transcription in response to the same signal. A population contact map could look similar in both cases.

Until that is done, the defensible claim remains narrower than the field's vocabulary. Three-dimensional organisation gates competence at specific loci, most clearly through radial position (Kohwi et al., 2013; Lucas et al., 2021), and it governs the amplitude, fidelity and rate with which a primed enhancer is converted into an active gene. No study has shown that folding carries competence information beyond what transcription factors and chromatin modifications already specify.

## Figure 1

![Embryos at the 2-cell, 4-cell, 8-cell, morula and blastocyst stages, with schematic chromatin fibres and a summary of contact-map observations.](Figure1.png)

**FIGURE 1 | Chromosome folding from the 2-cell stage to the blastocyst.** The top row shows the embryo, with the inner cell mass in blue. The middle row illustrates chromatin compaction schematically, with the morula stage interpolated. In the bottom row, the observations on weak compartments at 2 cells and weak domains at 4 cells come from human embryos (Chen et al., 2019; Hou et al., 2025). In mice, cohesin binding increases and domains strengthen during cleavage (Du et al., 2017; Ke et al., 2017; Yu et al., 2025). The schematic depicts genome-wide trends and does not trace the *Sall4* locus.

## Table 1

**One locus, three studies, two answers.** Live-cell measurements of enhancer–promoter proximity at *Sox2* and other loci in mouse embryonic stem cells.

| Measurement | Alexander et al. (2019) | Li et al. (2020) | Cheng et al. (2026) |
| --- | --- | --- | --- |
| Probe | operator arrays, kb from the elements | dCas9 over <1 kb | arrays 2.7–5 kb from Micro-C contact points |
| Distance precision | 40–50 nm (3D) | ≈20 nm | 28 nm (2D) |
| Sampling interval | 20 s | live-cell snapshots at active sites | sub-second |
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

Alexander, J. M., Guan, J., Li, B., Maliskova, L., Song, M., Shen, Y., et al. (2019). Live-cell imaging reveals enhancer-dependent *Sox2* transcription in the absence of enhancer proximity. *eLife* 8, e41769. doi: [10.7554/eLife.41769](https://doi.org/10.7554/eLife.41769)

Barbieri, E., and Chambers, I. (2026). OTX2 controls chromatin accessibility to direct somatic versus germline differentiation. *EMBO Rep.* 27, 341–366. doi: [10.1038/s44319-025-00622-2](https://doi.org/10.1038/s44319-025-00622-2)

Carbognin, E., Carlini, V., Panariello, F., Chieregato, M., Guerzoni, E., Benvegnù, D., et al. (2023). Esrrb guides naive pluripotent cells through the formative transcriptional programme. *Nat. Cell Biol.* 25, 643–657. doi: [10.1038/s41556-023-01131-x](https://doi.org/10.1038/s41556-023-01131-x)

Chen, X., Ke, Y., Wu, K., Zhao, H., Sun, Y., Gao, L., et al. (2019). Key role for CTCF in establishing chromatin structure in human embryos. *Nature* 576, 306–310. doi: [10.1038/s41586-019-1812-0](https://doi.org/10.1038/s41586-019-1812-0)

Chen, Z., Snetkova, V., Bower, G., Jacinto, S., Clock, B., Dizehchi, A., et al. (2024). Increased enhancer-promoter interactions during developmental enhancer activation in mammals. *Nat. Genet.* 56, 675–685. doi: [10.1038/s41588-024-01681-2](https://doi.org/10.1038/s41588-024-01681-2)

Cheng, L., De, C., Li, J., Korff, R., and Pertsinidis, A. (2026). Mechanisms of transcription control by distal enhancers from single-gene nanoscopy. *Cell* 189, 8059–8076.e19. doi: [10.1016/j.cell.2026.09.028](https://doi.org/10.1016/j.cell.2026.09.028)

Du, Z., Zheng, H., Huang, B., Ma, R., Wu, J., Zhang, X., et al. (2017). Allelic reprogramming of 3D chromatin architecture during early mammalian development. *Nature* 547, 232–235. doi: [10.1038/nature23263](https://doi.org/10.1038/nature23263)

Fu, Y., Ma, W., Han, J., Zhang, W., Zhang, S., Chen, Y., et al. (2026). Topologically associating domains define the 3D genome architecture of mouse totipotent-like stem cells. *J. Biol. Chem.* 302, 111236. doi: [10.1016/j.jbc.2026.111236](https://doi.org/10.1016/j.jbc.2026.111236)

Gabriele, M., Brandão, H. B., Grosse-Holz, S., Jha, A., Dailey, G. M., Cattoglio, C., et al. (2022). Dynamics of CTCF- and cohesin-mediated chromatin looping revealed by live-cell imaging. *Science* 376, 496–501. doi: [10.1126/science.abn6583](https://doi.org/10.1126/science.abn6583)

Goel, V. Y., Huseyin, M. K., and Hansen, A. S. (2023). Region Capture Micro-C reveals coalescence of enhancers and promoters into nested microcompartments. *Nat. Genet.* 55, 1048–1056. doi: [10.1038/s41588-023-01391-1](https://doi.org/10.1038/s41588-023-01391-1)

Hou, C., Tian, G. G., Hu, S., Chen, B., Li, X., Xu, B., et al. (2025). RNA polymerase I is essential for driving the formation of 3D genome in early embryonic development in mouse, but not in human. *Genome Med.* 17, 57. doi: [10.1186/s13073-025-01476-y](https://doi.org/10.1186/s13073-025-01476-y)

Hsieh, T. S., Cattoglio, C., Slobodyanyuk, E., Hansen, A. S., Darzacq, X., and Tjian, R. (2022). Enhancer-promoter interactions and transcription are largely maintained upon acute loss of CTCF, cohesin, WAPL or YY1. *Nat. Genet.* 54, 1919–1932. doi: [10.1038/s41588-022-01223-8](https://doi.org/10.1038/s41588-022-01223-8)

Jerković, I., Di Stefano, M., Reboul, H., Szalay, M. F., Normanno, D., Paldi, F., et al. (2026). A scaffolding element rewires local 3D chromatin architecture during differentiation. *Nat. Commun.* 17, 10820. doi: [10.1038/s41467-026-77603-z](https://doi.org/10.1038/s41467-026-77603-z)

Ke, Y., Xu, Y., Chen, X., Feng, S., Liu, Z., Sun, Y., et al. (2017). 3D Chromatin Structures of Mature Gametes and Structural Reprogramming during Mammalian Embryogenesis. *Cell* 170, 367–381.e20. doi: [10.1016/j.cell.2017.06.029](https://doi.org/10.1016/j.cell.2017.06.029)

Kohwi, M., Lupton, J. R., Lai, S. L., Miller, M. R., and Doe, C. Q. (2013). Developmentally regulated subnuclear genome reorganization restricts neural progenitor competence in Drosophila. *Cell* 152, 97–108. doi: [10.1016/j.cell.2012.11.049](https://doi.org/10.1016/j.cell.2012.11.049)

Kubo, N., Ishii, H., Xiong, X., Bianco, S., Meitinger, F., Hu, R., et al. (2021). Promoter-proximal CTCF binding promotes distal enhancer-dependent gene activation. *Nat. Struct. Mol. Biol.* 28, 152–161. doi: [10.1038/s41594-020-00539-5](https://doi.org/10.1038/s41594-020-00539-5)

Kubo, N., Chen, P. B., Hu, R., Ye, Z., Sasaki, H., and Ren, B. (2024). H3K4me1 facilitates promoter-enhancer interactions and gene activation during embryonic stem cell differentiation. *Mol. Cell* 84, 1742–1752.e5. doi: [10.1016/j.molcel.2024.02.030](https://doi.org/10.1016/j.molcel.2024.02.030)

Lando, D., Ma, X., Cao, Y., Jartseva, A., Stevens, T. J., Boucher, W., et al. (2024). Enhancer-promoter interactions are reconfigured through the formation of long-range multiway hubs as mouse ES cells exit pluripotency. *Mol. Cell* 84, 1406–1421.e8. doi: [10.1016/j.molcel.2024.02.015](https://doi.org/10.1016/j.molcel.2024.02.015)

Li, J., Hsu, A., Hua, Y., Wang, G., Cheng, L., Ochiai, H., et al. (2020). Single-gene imaging links genome topology, promoter-enhancer communication and transcription control. *Nat. Struct. Mol. Biol.* 27, 1032–1040. doi: [10.1038/s41594-020-0493-6](https://doi.org/10.1038/s41594-020-0493-6)

Li-Bao, L., Díaz-Díaz, C., Raiola, M., Sierra, R., Temiño, S., Moya, F. J., et al. (2024). Regulation of Myc transcription by an enhancer cluster dedicated to pluripotency and early embryonic expression. *Nat. Commun.* 15, 3931. doi: [10.1038/s41467-024-48258-5](https://doi.org/10.1038/s41467-024-48258-5)

Lucas, T., Hafer, T. L., Zhang, H. G., Molotkova, N., and Kohwi, M. (2021). Discrete cis-acting element regulates developmentally timed gene-lamina relocation and neural progenitor competence in vivo. *Dev. Cell* 56, 2649–2663.e6. doi: [10.1016/j.devcel.2021.08.020](https://doi.org/10.1016/j.devcel.2021.08.020)

Maemura, M., Taketsuru, H., Nakajima, Y., Shao, R., Kakihara, A., Nogami, J., et al. (2021). Totipotency of mouse zygotes extends to single blastomeres of embryos at the four-cell stage. *Sci. Rep.* 11, 11167. doi: [10.1038/s41598-021-90653-1](https://doi.org/10.1038/s41598-021-90653-1)

Ni, Z., Ma, X., Do, S. C., Cheng, L., Glenn, R. A., Vierbuchen, T., et al. (2025). NIPBL-mediated 3D genome folding translates enhancer priming into gene activation and safeguards lineage fidelity during embryonic transitions. *bioRxiv* [Preprint]. doi: [10.64898/2025.12.30.686824](https://doi.org/10.64898/2025.12.30.686824)

Pollex, T., Rabinowitz, A., Gambetta, M. C., Marco-Ferreres, R., Viales, R. R., Jankowski, A., et al. (2024). Enhancer-promoter interactions become more instructive in the transition from cell-fate specification to tissue differentiation. *Nat. Genet.* 56, 686–696. doi: [10.1038/s41588-024-01678-x](https://doi.org/10.1038/s41588-024-01678-x)

Pulecio, J., Tayyebi, Z., Liu, D., Wong, W., Luo, R., Damodaran, J. R., et al. (2026). Functional chromatin signatures premark future lineage-specific enhancers. *Cell Genom.* 6, 101189. doi: [10.1016/j.xgen.2026.101189](https://doi.org/10.1016/j.xgen.2026.101189)

Stumberger, G., Hörl, D., Tsouraki, D., Steinek, C., Oudelaar, A. M., Leonhardt, H., et al. (2025). Nanoscale dynamics of enhancer-promoter interactions during exit from pluripotency. *Nucleic Acids Res.* 53, gkaf1255. doi: [10.1093/nar/gkaf1255](https://doi.org/10.1093/nar/gkaf1255)

Wang, X., Xiang, Y., Yu, Y., Wang, R., Zhang, Y., Xu, Q., et al. (2021). Formative pluripotent stem cells show features of epiblast cells poised for gastrulation. *Cell Res.* 31, 526–541. doi: [10.1038/s41422-021-00477-x](https://doi.org/10.1038/s41422-021-00477-x)

Wang, B., Li, C., Ming, J., Wu, L., Fang, S., Huang, Y., et al. (2023). The NuRD complex cooperates with SALL4 to orchestrate reprogramming. *Nat. Commun.* 14, 2846. doi: [10.1038/s41467-023-38543-0](https://doi.org/10.1038/s41467-023-38543-0)

Xiang, Y., Zhang, Y., Xu, Q., Zhou, C., Liu, B., Du, Z., et al. (2020). Epigenomic analysis of gastrulation identifies a unique chromatin state for primed pluripotency. *Nat. Genet.* 52, 95–105. doi: [10.1038/s41588-019-0545-1](https://doi.org/10.1038/s41588-019-0545-1)

Xu, K., Chen, X., Yang, H., Xu, Y., He, Y., Wang, C., et al. (2017). Maternal Sall4 Is Indispensable for Epigenetic Maturation of Mouse Oocytes. *J. Biol. Chem.* 292, 1798–1807. doi: [10.1074/jbc.M116.767061](https://doi.org/10.1074/jbc.M116.767061)

Yu, G., Xu, K., Xia, W., Zhang, K., Xu, Q., Li, L., et al. (2025). Establishment of chromatin architecture interplays with embryo hypertranscription. *Nature* 646, 208–217. doi: [10.1038/s41586-025-09400-5](https://doi.org/10.1038/s41586-025-09400-5)

Zhang, Y., Li, T., Preissl, S., Amaral, M. L., Grinstein, J. D., Farah, E. N., et al. (2019). Transcriptionally active HERV-H retrotransposons demarcate topologically associating domains in human pluripotent stem cells. *Nat. Genet.* 51, 1380–1388. doi: [10.1038/s41588-019-0479-7](https://doi.org/10.1038/s41588-019-0479-7)
