# Engineering cell state through chromosome folding: where proximity is the limiting step

**Word count (main body): 2,608. Figures: 1. Tables: 1.**

**Keywords:** genome engineering, chromosome conformation, enhancer–promoter communication, forced chromatin looping, cohesin, cell-state control, loop extrusion, synthetic biology

## Abstract

Chromosome folding brings distant regulatory elements together, and a decade of tool development has made that folding addressable. A looping factor can be tethered to a chosen promoter; a locus can be docked onto the nuclear periphery or a nuclear body on a chemical or optical cue; cohesin can be removed within minutes; and small molecules that shift genome-wide looping have been recovered from imaging screens. For anyone building a regulator of cell state, the question is therefore no longer whether the three-dimensional genome can be manipulated, but when manipulating it will do anything at all. The published effect sizes answer that question in a way that is rarely stated plainly. Eliminating every loop domain in a human cell line changes transcription more than twofold at 0.5% of expressed genes. Tethering a dimerisation domain to one silenced promoter raises its product from about a quarter to about 85% of that locus's output. The same class of intervention at an ordinary locus produces a modest change. We argue that this spread is a property of the target rather than of the tool: forced proximity is a strong actuator where access to a limiting enhancer is the rate-limiting step and a weak one elsewhere, which is why the globin locus has supplied the field's only therapeutic-scale result. Repression by sequestration carries no such precondition and generalises better. We set out what should be measured at a candidate locus before building, and why assays in routine use cannot yet supply it.

## 1 Introduction

Cell-state engineering has so far been written almost entirely in the language of trans-acting factors: supply the right transcription factors, repressors or epigenetic writers and the cell follows. Chromosome folding offers a different point of entry. Regulatory elements act at a distance, the genome is folded so that some of them are reachable and others are not, and that folding is now manipulable with a toolkit that did not exist fifteen years ago.

The demonstrations are real and, in one case, close to clinical. Yet the field has not settled an engineering question that precedes every application: given a gene one wishes to control, will changing its spatial context change its output? The published answers span more than two orders of magnitude, and the spread is not explained by how good the tools are.

Our argument is that the spread is a property of the target. Forced proximity acts on a locus where access to a limiting enhancer is the rate-limiting step. Where it is not — which is most of the genome — the same intervention does little, whatever its technical quality. This is a design constraint rather than a discouragement, because the precondition can in principle be tested before anything is built.

## 2 Four ways to move the genome

Four classes of actuator are now established, and they differ along axes that matter more for engineering than for mechanism: whether they can be aimed at a chosen locus, whether they can be switched off again, and what they have been shown to do to transcription (Table 1).

Targeted tethering recruits a protein whose only function is to make two places stick together. Deng et al. (2014) fused the self-association domain of Ldb1 — the dimerisation module alone, with no activator and no nuclease — to a zinc finger directed at a developmentally silenced globin promoter. In mouse erythroid progenitors this raised the embryonic βh1 transcript roughly 800-fold, to over 30% of total β-globin output; a zinc finger without the dimerisation domain achieved about a sixth of that, so most of the effect is the tethering rather than the binding. Targeted repositioning moves a locus instead of connecting two: CRISPR-GO docks a chosen locus onto the nuclear periphery, Cajal bodies or PML bodies, chemically inducibly and — uniquely among these tools — reversibly (Wang et al., 2018). Degrons remove an architectural protein wholesale, within minutes and reversibly, but genome-wide (Rao et al., 2017; Nora et al., 2017). Small molecules were the last to arrive: a high-throughput Oligopaint screen of the human druggable genome identified over 300 factors influencing interphase folding, validated 43, and showed that inhibiting the kinase GSK3A increases long-range looping genome-wide in a cohesin-dependent manner (Park et al., 2023).

The first two can be aimed; the last two cannot. That distinction turns out to matter less than the one that follows.

## 3 The effect sizes do not track the tools

Removing every loop domain in the genome is close to the maximal structural intervention available, and its transcriptional consequence is small (Figure 1A). Degrading RAD21 in HCT116 cells eliminates all loop domains while leaving compartment domains and histone marks intact. Measured by nascent transcription at six hours, chosen early so that effects are direct, 87% of 12,222 expressed genes changed by less than 30%; 64 genes, or 0.5%, changed twofold; two genes changed fivefold. Of 14,853 genes that were off, 1% switched on, so loop domains are not what holds most genes silent (Rao et al., 2017). Acute depletion of CTCF or cohesin likewise leaves most enhancer–promoter contacts and most nascent transcription intact (Hsieh et al., 2022). The pattern is not confined to a cancer line: degrading the cohesin loader NIPBL through the pluripotency transitions left the genome-wide transcriptional response correlated with untreated cells at R = 0.86 to 0.96, with the damage concentrated at particular genes — *Otx2* and *Foxa2* reached only about 70% and 60% of normal levels (Ni et al., 2025). Global architectural actuators behave as instruments of diagnosis rather than of direction: they reveal which genes are architecture-dependent without offering a way to act on one of them.

Against this, the single most effective intervention in the field is a tether at one promoter (Figure 1B). In primary adult human erythroblasts, recruiting the Ldb1 self-association domain to the fetal γ-globin promoters raised γ-globin from about 25% to about 85% of combined γ and β output — a 2.5-fold absolute rise with a matching fall in β — and did so in nearly all cells rather than in the small subset that normally carries fetal haemoglobin (Deng et al., 2014). The clinical stake is what makes this more than a curiosity. Sickle cell disease and β-thalassemia are milder in people who retain fetal haemoglobin, and the quantity that determines whether a red cell sickles is not the population mean but whether that individual cell carries enough. Fetal haemoglobin is normally heterocellular, concentrated in a small subset; the tether produced it in nearly all cells. Three controls make this a structural result rather than a local one. The construct contains no activation domain. Its effect is abolished in mice lacking the locus control region, so it requires the distal enhancer. And chromosome conformation capture shows the enhancer's contact transferred from the adult to the fetal promoters.

The intervening case is the one that should give an engineer pause. Light-activated dynamic looping implements the same idea with better control, using CRY2 and a dCas9–CIBN fusion to form a loop under blue light, reversibly and on short timescales. Applied to redirect a stretch enhancer from *Klf4* to the *Zfp462* promoter, it produced a loop and, with it, a modest though significant increase in *Zfp462* expression (Kim et al., 2019). The tool is better than the zinc-finger tether. The effect is two orders of magnitude smaller.

## 4 Competition is the precondition

What the globin locus has, and most loci do not, is a single dominant enhancer for which promoters compete (Figure 1C). The locus control region contacts one set of globin promoters at a time, and which set it contacts is the developmental switch. Redirecting it is therefore a zero-sum operation: the reciprocal fall in β-globin as γ-globin rises is not a side effect but the signature of the mechanism, and the same reciprocity appears in the mouse experiments, where activating the embryonic gene reduces the adult one.

Where no such competition exists, forced proximity adds a contact to a gene that already has sufficient access, and little follows. This reading is consistent with the genome-wide result: if most genes are not competing for a limiting enhancer, removing all loop domains should not change most genes, which is what is observed. It also predicts the intermediate outcome of the LADL experiment, where an enhancer was moved to a promoter that was not in declared competition for it.

Two further results sit comfortably here. Deleting an 8.2 kb scaffolding element at *Zfp608* weakens nearly every loop across 3 Mb while leaving expression essentially unchanged (Jerković et al., 2026): architecture can be dismantled without consequence when nothing at the locus is access-limited. Conversely, a CRISPRi screen found enhancer–gene relationships to be nonlinear and constrained by CTCF loops, with the strongest dependencies where alternative routes were absent (Luo et al., 2023) — the same condition, stated from the other direction. Where CTCF was degraded through neural differentiation, the genes that failed were those in enhancer-sparse neighbourhoods with no alternative route (Kubo et al., 2021).

The precondition is therefore not exotic, and it is in principle checkable: does the target share a dominant enhancer with a rival promoter, and does perturbing the rival change the target?

## 5 Deciding before building

If the precondition is the design variable, it has to be assessable in advance. Three questions are answerable with assays already in use.

*Is the target's output limited by access to one element?* CRISPR interference tiled across a neighbourhood establishes which elements a gene depends on and whether that dependence is concentrated or spread. Where it was mapped systematically, enhancer–gene relationships proved nonlinear and constrained by CTCF loops, with the strongest dependencies where alternatives were absent (Luo et al., 2023).

*Is there a rival?* Competition has a signature that does not require a conformation assay at all. If silencing a neighbouring promoter raises the target, the two share something limiting; the reciprocal movement of γ- and β-globin is that signature in its clearest form.

*Would the element do anything once delivered?* This is where proximity engineering most often fails quietly, because contact is not sufficient. Across ten mouse embryonic tissues, contact strength rose by less than 1.5-fold on average while expression rose about 11-fold, and replacing the *Shh* limb enhancer with bacterial sequence left the contact intact while expression was lost (Chen et al., 2024). Delivering an inert sequence to a promoter accomplishes nothing, however well the loop forms.

A direct test of what predicts success is instructive here. Pulecio et al. (2026) used CRISPR activation to ask which non-promoter regions can switch on a silent lineage gene in undifferentiated human embryonic stem cells. Every region that worked lay in the same topological domain as its target, against 38.1% of the regions that did not; but only a subset had strong pre-existing contact, and what predicted success was occupancy by OCT4 and NANOG together with QSER1 and TET1, rather than contact or histone marks alone. Domain membership filters the candidate list. It does not rank it. An engineering programme that selects targets from contact maps is using the filter as though it were the predictor.

## 6 Turning genes off is the easier problem

The asymmetry between activation and repression deserves more attention than it receives. Activating a gene by proximity requires that proximity be limiting. Silencing one by moving it into a repressive compartment does not: it requires only that the compartment be repressive.

CRISPR-GO repositioning to the nuclear periphery reduces reporter expression, and association with Cajal bodies represses endogenous genes over distances of 30 to 600 kb (Wang et al., 2018). The effect is regional rather than gene-specific, which limits precision but not reliability. Nature uses the same strategy: in *Drosophila* neuroblasts a 250 bp element in the *hb* intron drives the gene to the nuclear lamina, and deleting it cut lamina association from 53.8% to 35.5% and extended the window during which neurons responded to Hunchback from 5.2 to 12.7 cells, with no change in the timing of *hb* transcription (Kohwi et al., 2013; Lucas et al., 2021). Radial position closed a developmental window without being the mechanism that silenced the gene.

Engineering repression by relocation therefore has both a demonstrated synthetic implementation and a validated natural precedent. Engineering activation by proximity has one spectacular case and a precondition that is usually absent.

## 7 The variable the assays miss

A third consideration cuts across both. Contact maps report how often two loci are ligated together across millions of cells, which is neither a distance nor a mechanism. Live imaging of both anchors of the 505 kb *Fbn2* domain — a loop in the strongest quartile on the map — finds the fully looped state present only 3 to 6.5% of the time, with a median lifetime of 10 to 30 minutes (Gabriele et al., 2022). Region Capture Micro-C revealed nested microcompartments that conventional maps had not resolved and that standard loop callers did not detect (Goel et al., 2023).

What this conceals is a rate. If enhancer and promoter found each other by diffusion, cohesin loss should increase encounters, because degrading RAD21 raises relative diffusivity and halves the relaxation time. Burst frequency instead falls, about twofold at *Klf4* and 1.3-fold at *Sox2*, with amplitude and duration unchanged; approaches before a burst are abrupt and monotonic, separations are gradual, and RAD21 depletion abolishes that asymmetry (Cheng et al., 2026). The enhancer is delivered rather than awaited.

This has a direct consequence for device design that has not been tested. If the native mechanism is repeated transient delivery rather than a maintained bridge, then a permanent tether is not a faithful imitation of it. Even a strong loop occupies the fully looped state only a few per cent of the time, so a construct that holds two elements together continuously places the locus in a regime it never normally visits. Whether that is an advantage, a liability or immaterial is unknown; reversible, fast actuators such as light-induced looping are the instruments that could decide it, and the comparison — the same two anchors joined permanently and intermittently — has not been run.

For engineering more broadly, the consequence is that an intervention can succeed or fail through a variable the standard readouts cannot see. Population contact frequency and bulk nascent transcription are both blind to a change in how often bursts initiate at a constant mean. The same blindness explains an apparent controversy at one locus (Table 1): the productive separation of 100 nm or less reported with sub-second sampling lies inside the lowest distance bin of an earlier study that found no relationship, and the approach completes in under a minute, which a 20-second frame interval samples about four times (Alexander et al., 2019; Li et al., 2020; Cheng et al., 2026). In fixed cells, alleles bearing a nascent transcript sat about 50 nm closer than those without, yet median distances did not change across a cell-state transition in which transcription fell 8.5-fold; averaging over alleles removed the association entirely (Stumberger et al., 2025).

## 8 Discussion

Three design rules follow, and one experiment would test the first.

First, treat forced proximity as a locus-specific actuator and establish the precondition before building. A candidate should be screened for a dominant shared enhancer and for evidence that access to it is rate-limiting. The testable version of our claim is a prospective one: apply the same tethering construct across a panel of loci graded by how competitive their enhancer architecture is, and ask whether that grading predicts effect size. If it does not, the explanation offered here is wrong.

Second, prefer sequestration when the goal is repression, and expect regional rather than gene-level precision.

Third, treat boundary engineering as the highest-risk modality. Disrupting topological boundaries causes pathogenic enhancer hijacking and limb malformation in humans (Lupiáñez et al., 2015), and the one case where boundary deletion improved a differentiation outcome — removal of a HERV-H element raising cardiomyocyte yield — is confounded, because the element is simultaneously a boundary, an enhancer and a transcription unit, and the authors attribute the phenotype to transcription (Zhang et al., 2019).

Two further observations bear on what to build next. Transcription factors already reorganise topology as part of their normal action: across a synchronous reprogramming time course, changes in compartment association, domain connectivity and insulation preceded transcriptional changes far more often than they followed them (Stadhouders et al., 2018). And architectural changes can outlast the intervention that caused them, since transient histone deacetylase inhibition leaves a persisting memory of both expression and folding (Paldi et al., 2026). A transient actuator with a durable effect is what most therapeutic applications require, and this is the clearest hint that one is achievable.

The honest summary is that the field has good actuators and no predictive model of where to point them. The 4D Nucleome project, which supplied most of the relevant instruments, states that causal links between conformation and transcription remain strongly disputed (Dekker et al., 2023). That is the correct assessment, and it is a statement about targets rather than tools. The asymmetry in the literature follows from this. Successes are reported at loci chosen because something was already known about their regulatory logic, and the failures — interventions that moved the structure and changed nothing — are mostly unpublished or appear as controls. Until a locus can be classified before it is engineered, every application will resemble the globin case in method and differ from it in result.

## Figure 1

![](claude/Figure1.png){width=6.4in}

**FIGURE 1 |** The effect of a three-dimensional genome intervention is set by the target, not by the tool. **(A)** Degrading RAD21 eliminates every loop domain in HCT116 cells, yet 87% of 12,222 expressed genes change nascent transcription by less than 30% and only 0.5% change twofold or more; the middle category is the remainder implied by those two published figures (Rao et al., 2017). Dots mark the values; bars are drawn to the same scale. **(B)** Tethering the Ldb1 self-association domain to the fetal γ-globin promoters in primary adult human erythroblasts raises γ-globin from about 25% to about 85% of combined γ and β output, with the reciprocal fall in β that competition for a single enhancer predicts (Deng et al., 2014). **(C)** The proposed distinction, drawn as a schematic rather than measured: where promoters compete for one limiting enhancer, redirecting it both activates one gene and deactivates another; where each gene already has local access, the same intervention adds a contact that was not limiting. This panel is the hypothesis the Discussion proposes testing, not a result.

## Table 1

**Four classes of actuator on the three-dimensional genome.** Demonstrated transcriptional effects, with the precondition each carries.

| | Targeted tethering | Targeted repositioning | Degron | Small molecule |
| --- | --- | --- | --- | --- |
| Example | Ldb1 SA domain on a zinc finger; light-induced dCas9 loop | CRISPR-GO to periphery or nuclear bodies | auxin degron on RAD21 or CTCF | GSK3A inhibition |
| Aimed at a locus | yes | yes | no | no |
| Reversible | no | yes | yes | yes |
| Effect on transcription | γ-globin 25% to 85% of output; modest at an ordinary locus | repression over 30–600 kb | 0.5% of expressed genes change twofold | folding changes; transcription not measured |
| Precondition | access to a limiting enhancer must be rate-limiting | target compartment must be repressive | none; effect is diagnostic rather than directed | none; no locus specificity |
| Source | Deng et al. (2014); Kim et al. (2019) | Wang et al. (2018) | Rao et al. (2017); Nora et al. (2017) | Park et al. (2023) |

## Author Contributions

[To be completed by the authors.]

## Funding

[To be completed by the authors.]

## Conflict of Interest

The authors declare that the research was conducted in the absence of any commercial or financial relationships that could be construed as a potential conflict of interest.

## References

Alexander, J. M., Guan, J., Li, B., Maliskova, L., Song, M., Shen, Y., Huang, B., Lomvardas, S., and Weiner, O. D. (2019). Live-cell imaging reveals enhancer-dependent Sox2 transcription in the absence of enhancer proximity. *eLife* 8, e41769. doi: 10.7554/eLife.41769

Chen, Z., Snetkova, V., Bower, G., Jacinto, S., Clock, B., Dizehchi, A., Barozzi, I., Mannion, B. J., Alcaina-Caro, A., Lopez-Rios, J., Dickel, D. E., Visel, A., Pennacchio, L. A., and Kvon, E. Z. (2024). Increased enhancer–promoter interactions during developmental enhancer activation in mammals. *Nature Genetics* 56, 675–685. doi: 10.1038/s41588-024-01681-2

Cheng, L., De, C., Li, J., Korff, R., and Pertsinidis, A. (2026). Mechanisms of transcription control by distal enhancers from single-gene nanoscopy. *Cell* 189, 8059–8076.e19. doi: 10.1016/j.cell.2026.09.028

Dekker, J., Alber, F., Aufmkolk, S., Beliveau, B. J., Bruneau, B. G., Belmont, A. S., Bintu, L., Boettiger, A., Calandrelli, R., Disteche, C. M., Gilbert, D. M., Gregor, T., Hansen, A. S., Huang, B., Huangfu, D., Kalhor, R., Leslie, C. S., Li, W., Li, Y., Ma, J., Noble, W. S., Park, P. J., Phillips-Cremins, J. E., Pollard, K. S., Rafelski, S. M., Ren, B., Ruan, Y., Shav-Tal, Y., Shen, Y., Shendure, J., Shu, X., Strambio-De-Castillia, C., Vertii, A., Zhang, H., and Zhong, S. (2023). Spatial and temporal organization of the genome: current state and future aims of the 4D Nucleome Project. *Molecular Cell* 83, 2624–2640. doi: 10.1016/j.molcel.2023.06.018

Deng, W., Rupon, J. W., Krivega, I., Breda, L., Motta, I., Jahn, K. S., Reik, A., Gregory, P. D., Rivella, S., Dean, A., and Blobel, G. A. (2014). Reactivation of developmentally silenced globin genes by forced chromatin looping. *Cell* 158, 849–860. doi: 10.1016/j.cell.2014.05.050

Gabriele, M., Brandão, H. B., Grosse-Holz, S., Jha, A., Dailey, G. M., Cattoglio, C., Hsieh, T. S., Mirny, L., Zechner, C., and Hansen, A. S. (2022). Dynamics of CTCF- and cohesin-mediated chromatin looping revealed by live-cell imaging. *Science* 376, 496–501. doi: 10.1126/science.abn6583

Goel, V. Y., Huseyin, M. K., and Hansen, A. S. (2023). Region Capture Micro-C reveals coalescence of enhancers and promoters into nested microcompartments. *Nature Genetics* 55, 1048–1056. doi: 10.1038/s41588-023-01391-1

Hsieh, T. S., Cattoglio, C., Slobodyanyuk, E., Hansen, A. S., Darzacq, X., and Tjian, R. (2022). Enhancer-promoter interactions and transcription are largely maintained upon acute loss of CTCF, cohesin, WAPL or YY1. *Nature Genetics* 54, 1919–1932. doi: 10.1038/s41588-022-01223-8

Jerković, I., Di Stefano, M., Reboul, H., Szalay, M. F., Normanno, D., Paldi, F., Papadopoulos, G. L., Szabo, Q., Bantignies, F., and Cavalli, G. (2026). A scaffolding element rewires local 3D chromatin architecture during differentiation. *Nature Communications* 17, 10820. doi: 10.1038/s41467-026-77603-z

Kim, J. H., Rege, M., Valeri, J., Dunagin, M. C., Metzger, A., Titus, K. R., Gilgenast, T. G., Gong, W., Beagan, J. A., Raj, A., and Phillips-Cremins, J. E. (2019). LADL: light-activated dynamic looping for endogenous gene expression control. *Nature Methods* 16, 633–639. doi: 10.1038/s41592-019-0436-5

Kohwi, M., Lupton, J. R., Lai, S., Miller, M. R., and Doe, C. Q. (2013). Developmentally-regulated subnuclear genome reorganization restricts neural progenitor competence in Drosophila. *Cell* 152, 97–108. doi: 10.1016/j.cell.2012.11.049

Kubo, N., Ishii, H., Xiong, X., Bianco, S., Meitinger, F., Hu, R., Hocker, J. D., Conte, M., Gorkin, D., Yu, M., Li, B., Dixon, J. R., Hu, M., Nicodemi, M., Zhao, H., and Ren, B. (2021). Promoter-proximal CTCF-binding promotes long-range-enhancer dependent gene activation. *Nature Structural & Molecular Biology* 28, 152–161. doi: 10.1038/s41594-020-00539-5

Li, J., Hsu, A., Hua, Y., Wang, G., Cheng, L., Ochiai, H., Yamamoto, T., and Pertsinidis, A. (2020). Single-gene imaging links genome topology, promoter-enhancer communication and transcription control. *Nature Structural & Molecular Biology* 27, 1032–1040. doi: 10.1038/s41594-020-0493-6

Lucas, T., Hafer, T. L., Zhang, H. G., Molotkova, N., and Kohwi, M. (2021). Discrete cis-acting element regulates developmentally timed gene-lamina relocation and neural progenitor competence in vivo. *Developmental Cell* 56, 2649–2663.e6. doi: 10.1016/j.devcel.2021.08.020

Luo, R., Yan, J., Oh, J. W., Xi, W., Shigaki, D., Wong, W., Cho, H., Murphy, D., Cutler, R., Rosen, B. P., Pulecio, J., Yang, D., Glenn, R., Chen, T., Li, Q. V., Vierbuchen, T., Sidoli, S., Apostolou, E., Huangfu, D., and Beer, M. A. (2023). Dynamic-network-guided CRISPRi screen identifies CTCF-loop-constrained nonlinear enhancer-gene regulatory activity during cell state transitions. *Nature Genetics* 55, 1336–1346. doi: 10.1038/s41588-023-01450-7

Lupiáñez, D. G., Kraft, K., Heinrich, V., Krawitz, P., Brancati, F., Klopocki, E., Horn, D., Kayserili, H., Opitz, J. M., Laxova, R., Santos-Simarro, F., Gilbert-Dussardier, B., Wittler, L., Borschiwer, M., Haas, S. A., Osterwalder, M., Franke, M., Timmermann, B., Hecht, J., Spielmann, M., Visel, A., and Mundlos, S. (2015). Disruptions of Topological Chromatin Domains Cause Pathogenic Rewiring of Gene-Enhancer Interactions. *Cell* 161, 1012–1025. doi: 10.1016/j.cell.2015.04.004

Ni, Z., Ma, X., Do, S. C., Cheng, L., Glenn, R. A., Vierbuchen, T., and Pertsinidis, A. (2025). NIPBL-mediated 3D genome folding translates enhancer priming into gene activation and safeguards lineage fidelity during embryonic transitions. *bioRxiv*, 2025.12.30.686824. doi: 10.64898/2025.12.30.686824

Nora, E. P., Goloborodko, A., Valton, A., Gibcus, J. H., Uebersohn, A., Abdennur, N., Dekker, J., Mirny, L. A., and Bruneau, B. G. (2017). Targeted Degradation of CTCF Decouples Local Insulation of Chromosome Domains from Genomic Compartmentalization. *Cell* 169, 930–944.e22. doi: 10.1016/j.cell.2017.05.004

Paldi, F., Szalay, M., Dufau, S., Di Stefano, M., Reboul, H., Jost, D., Bantignies, F., and Cavalli, G. (2026). Transient histone deacetylase inhibition induces cellular memory of gene expression and 3D genome folding. *Nature Genetics* 58, 404–417. doi: 10.1038/s41588-025-02489-4

Park, D. S., Nguyen, S. C., Isenhart, R., Shah, P. P., Kim, W., Barnett, R. J., Chandra, A., Luppino, J. M., Harke, J., Wai, M., Walsh, P. J., Abdill, R. J., Yang, R., Lan, Y., Yoon, S., Yunker, R., Kanemaki, M. T., Vahedi, G., Phillips-Cremins, J. E., Jain, R., and Joyce, E. F. (2023). High-throughput Oligopaint screen identifies druggable 3D genome regulators. *Nature* 620, 209–217. doi: 10.1038/s41586-023-06340-w

Pulecio, J., Tayyebi, Z., Liu, D., Wong, W., Luo, R., Damodaran, J. R., Kaplan, S. J., Hu, N., Cho, H. S., Yan, J., Murphy, D., Rickert, R. W., Shukla, A., Zhong, A., Torre, D., Li, Q., González, F., Yang, D., Li, W., Zhou, T., Apostolou, E., Leslie, C. S., and Huangfu, D. (2026). Functional chromatin signatures premark future lineage-specific enhancers. *Cell Genomics* 6, 101189. doi: 10.1016/j.xgen.2026.101189

Rao, S. S. P., Huang, S. C., Glenn St Hilaire, B., Engreitz, J. M., Perez, E. M., Kieffer-Kwon, K. R., Sanborn, A. L., Johnstone, S. E., Bascom, G. D., Bochkov, I. D., Huang, X., Shamim, M. S., Shin, J., Turner, D., Ye, Z., Omer, A. D., Robinson, J. T., Schlick, T., Bernstein, B. E., Casellas, R., Lander, E. S., and Aiden, E. L. (2017). Cohesin Loss Eliminates All Loop Domains. *Cell* 171, 305–320.e24. doi: 10.1016/j.cell.2017.09.026

Stadhouders, R., Vidal, E., Serra, F., Di Stefano, B., Le Dily, F., Quilez, J., Gomez, A., Collombet, S., Berenguer, C., Cuartero, Y., Hecht, J., Filion, G. J., Beato, M., Marti-Renom, M. A., and Graf, T. (2018). Transcription factors orchestrate dynamic interplay between genome topology and gene regulation during cell reprogramming. *Nature Genetics* 50, 238–249. doi: 10.1038/s41588-017-0030-7

Stumberger, G., Hörl, D., Tsouraki, D., Steinek, C., Oudelaar, A. M., Leonhardt, H., and Harz, H. (2025). Nanoscale dynamics of enhancer-promoter interactions during exit from pluripotency. *Nucleic Acids Research* 53, gkaf1255. doi: 10.1093/nar/gkaf1255

Wang, H., Xu, X., Nguyen, C. M., Liu, Y., Gao, Y., Lin, X., Daley, T., Kipniss, N. H., La Russa, M., and Qi, L. S. (2018). CRISPR-Mediated Programmable 3D Genome Positioning and Nuclear Organization. *Cell* 175, 1405–1417.e14. doi: 10.1016/j.cell.2018.09.013

Zhang, Y., Li, T., Preissl, S., Amaral, M. L., Grinstein, J., Farah, E. N., Destici, E., Qiu, Y., Hu, R., Lee, A. Y., Chee, S., Ma, K., Ye, Z., Zhu, Q., Huang, H., Fang, R., Yu, L., Belmonte, J. C. I., Wu, J., Evans, S. M., Chi, N. C., and Ren, B. (2019). Transcriptionally active HERV-H retrotransposons demarcate topologically associating domains in human pluripotent stem cells. *Nature Genetics* 51, 1380–1388. doi: 10.1038/s41588-019-0479-7
