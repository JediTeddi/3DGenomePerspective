# Does a gene's position in the nucleus control competence?

Each entry below covers one paper: what was measured, which figures carry the claim, and what the study cannot show. None of these studies names a 4D Nucleome (4DN) grant in its acknowledgements, so they serve as independent tests of the idea.

**Terms used here**

- **Nuclear lamina:** the protein mesh lining the inside of the nuclear envelope. Genes parked there are usually silent.
- **Lamina-associated domain (LAD):** a long stretch of DNA that sits against the lamina.
- **Competence window:** the period during which a progenitor can still respond to a given fate signal.

## Lucas et al. 2021 — a 250 bp element moves one gene and closes a competence window

Lucas T, Hafer TL, Zhang HG et al. *Discrete cis-acting element regulates developmentally timed gene-lamina relocation and neural progenitor competence in vivo*. Developmental Cell 56, 2649–2663 (2021). [Article](https://doi.org/10.1016/j.devcel.2021.08.020) · PMC8629127

- **Read:** full text and all legends. Figs. 2, 3, 6 and 7 viewed as images.
- **System:** neuroblasts (neural stem cells) in living fruit fly embryos. Early neuroblasts make "early-born" neurons in response to the transcription factor Hunchback (Hb). The *hb* gene itself later moves to the lamina.
- **How competence was tested:** Hb was supplied continuously to one identified neuroblast, NB7-1. The authors then counted how many daughter neurons switched on a tagged copy of *hb*.
- **Measured:**
  - A 250 bp piece of the *hb* intron was deleted from the tagged copy. The gene's normal on and off timing did not change (Fig. 1H).
  - The share of *hb* copies at the lamina fell from 53.8% to 35.5% (Fig. 2B). The probe also detects the two unedited copies, so the edited gene was probably affected more than this shows.
  - The number of neurons that responded rose from 5.2 to 12.7 (Fig. 2E). Total neuron number did not change.
  - *hb* is switched off several divisions before it moves. The move therefore closes competence without being what turns the gene off.
  - Moving the element into a reporter gene raised its presence at the lamina from 21.6% to 46.7% and silenced it (Fig. 3C–E).
  - Loss of Polycomb proteins that bind the element had a similar but smaller effect: 4.5 to 7.2 responding neurons without Psc, and 5.3 to 8.7 without E(z) (Fig. 6A).
- **Figures that carry the claim:** Fig. 2B,E (position and competence change together) and Fig. 1H (transcription does not).
- **Bearing on competence:** the strongest support in this set. A small DNA edit changed a gene's position and a cell's later response, while leaving the gene's current activity alone.
- **Cannot show:**
  - That position alone does the work. The deleted element also binds Polycomb proteins, so local chromatin could contribute.
  - How far this generalizes. It is one gene, one stem cell type and one fly lineage.
  - How competence is first acquired. The experiment concerns how it ends.
  - The response was read from the same gene that was edited, so it measures that gene's inducibility more directly than whole-cell fate. This last point is my reading, not the authors'.

## Lucas et al. 2024 (preprint) — hundreds of similar elements, competence not yet tested

Lucas T, Wang LI, Glass-Klaiber J et al. *Gene mobility elements mediate cell type specific genome organization and radial gene movement in vivo*. bioRxiv (2024), not peer reviewed. [Preprint](https://doi.org/10.1101/2024.11.30.626181) · PMC11623685

- **Read:** full text and all legends. Figures read from legends only.
- **System:** the same fly neuroblasts, with Hi-C and lamina mapping (DamID) on sorted cells at an early and a late stage.
- **Measured:**
  - 859 sites across the genome share the features of the *hunchback* element. About half of the nearby genes with known functions act in embryonic nervous system development.
  - These sites contact each other over long distances (median 6.2 Mb). Of the contacts, 66% of early ones and 81% of late ones were specific to that stage (Fig. 4C). TAD borders changed much less, with 72% shared.
  - As a group, the sites moved towards the lamina between the two stages (Fig. 4E).
  - Two further elements, both from the *abd-A* locus, moved a reporter gene to the lamina and lowered its output (Fig. 5C,D).
- **Figures that carry the claim:** Fig. 4C,E (stage-specific change) and Fig. 5 (two elements tested).
- **Bearing on competence:** suggests the *hunchback* case could be one example of a wider system.
- **Cannot show:** that the other elements control competence. Only two were tested, in a reporter gene, and no cell-fate response was measured.

## Kohwi et al. 2013 — the *hunchback* gene reaches the lamina as competence ends

Kohwi M, Lupton JR, Lai SL et al. *Developmentally regulated subnuclear genome reorganization restricts neural progenitor competence in Drosophila*. Cell 152, 97–108 (2013). [Article](https://doi.org/10.1016/j.cell.2012.11.049) · PMC3670710

- **Read:** full text and all legends. Figure images were not available (author manuscript).
- **System:** the same fly neuroblasts, with DNA FISH (fluorescent labelling of one gene) in whole embryos.
- **Measured:**
  - *hb* passes through three states in NB7-1. It is on for two divisions, off but still inducible for three, then unresponsive.
  - The gene reaches the lamina about three hours after its transcription stops, as competence ends (Figs. 3D, 4E).
  - Reducing Lamin raised the share of lineages with more than five responding neurons from 20.3% to 50.3% (Fig. 5E).
  - Prolonging the nuclear protein Dan kept *hb* in the interior and raised responding neurons from about 5 to about 8, but only when Hb was also supplied (Fig. 6D–G).
  - Losing Dan and its relative Danr changed neither gene position nor the length of the window.
- **Figures that carry the claim:** Fig. 4E (timing in one identified neuroblast), Fig. 5C–E (Lamin loss).
- **Bearing on competence:** separates two things that are often merged. Hb gives the instruction, while nuclear organization decides whether the cell can still follow it.
- **Cannot show:** whether the move establishes the silent state or only maintains it, which the authors say they cannot rule out. Lamin and Dan affect many genes, so these tests are less specific than the 2021 deletion.

## Poleshko et al. 2017 — releasing heart genes from the lamina brings differentiation forward

Poleshko A, Shah PP, Gupta M et al. *Genome-nuclear lamina interactions regulate cardiac stem cell lineage restriction*. Cell 171, 573–587 (2017). [Article](https://doi.org/10.1016/j.cell.2017.09.018) · PMC5683101

- **Read:** full text and all legends. Figure images were not available (author manuscript).
- **System:** mouse ESCs differentiating to heart muscle, with the protein Hdac3 deleted at chosen times.
- **Measured:**
  - Of 552 heart-muscle genes, 499 (90%) had less lamina contact in heart muscle cells than in ESCs.
  - Deleting Hdac3 in ESCs moved *Ttn*, *Actc1* and *Calca* off the lamina. The neuronal gene *Kcnc2* stayed put (Fig. 6A,B).
  - Deleting Hdac3 at day 5, the progenitor stage, gave more heart muscle cells by day 8. Deleting it at day 7 had no effect (Fig. 1B,G).
  - An Hdac3 with no enzyme activity still restored normal behaviour. So did Hdac3 fused to a lamina protein. An Hdac3 that could not bind the lamina did not (Fig. 7B,C).
- **Figures that carry the claim:** Fig. 6 (position) and Fig. 7 (differentiation) for the same set of mutants.
- **Bearing on competence:** supports a gating role in mammalian cells. The effect depended on lamina tethering, not on Hdac3's enzyme activity, and only at the progenitor stage.
- **Cannot show:**
  - That release is enough to switch genes on. The authors say this is unknown, along with whether transcription precedes or follows the move. They "speculate" that release equals competence.
  - A direct link in the same cells. Gene position in the mutants was measured in ESCs, and differentiation in later progenitor cultures.
  - A trigger in normal development. Hdac3 levels stay stable as the heart forms, so its loss is not the natural signal.

## Dileep et al. 2019 — cells commit before large-scale structure settles

Dileep V, Wilson KA, Marchal C et al. *Rapid irreversible transcriptional reprogramming in human stem cells accompanied by discordance between replication timing and chromatin compartment*. Stem Cell Reports 13, 193–206 (2019). [Article](https://doi.org/10.1016/j.stemcr.2019.05.021) · PMC6627004

- **Read:** full text and all legends. Figs. 1, 3 and 4 viewed as images.
- **4DN link:** no 4DN grant is acknowledged, although two of the authors are 4DN investigators.
- **System:** hESCs differentiating to endoderm over 48 hours. Replication timing (whether a region is copied early or late before division) and Hi-C compartments were compared with gene expression.
- **Measured:**
  - Cells given the signal for only 6 or 12 hours and then returned to stem-cell medium for 24 hours still resembled cells differentiated for 24 hours (Fig. 1C).
  - Of genes that went up, 14% moved to earlier replication and 84% did not switch (Fig. 3C).
  - Replication timing and compartment changes barely matched at first: R = 0.09 at 24 hours and 0.17 at 48 hours, against 0.38–0.56 between established cell lines (Fig. 4C).
- **Figures that carry the claim:** Fig. 1C (commitment) and Fig. 4C (discordance).
- **Bearing on competence:** counts against large-scale structure being the decision-maker. Cells had committed while these features were still out of step.
- **Cannot show:** what compartments looked like at 6 hours, because Hi-C was done only at 24 and 48 hours. Loops were not examined, cells were pooled, and the test concerns commitment rather than competence.

## Ahanger et al. 2026 — the lamina, not H3K27me3, keeps some poised genes quiet

Ahanger SH, Semenza ER, Zhang C et al. *Subnuclear genome compartmentalization controls bivalent chromatin activity*. Nature 657, 539–548 (2026). [Article](https://doi.org/10.1038/s41586-026-10832-w) · PMC13558055

- **Read:** full text and all legends. Figs. 3 and 4 viewed as images.
- **System:** stem cells (radial glia) and their neurons sorted from mid-gestation human cortex. Follow-up tests used neural progenitors made from iPSCs, and HEK293T cells. *Bivalent* genes carry an activating mark (H3K4me3) and a repressive mark (H3K27me3) together, which is thought to hold them ready.
- **Measured:**
  - From stem cell to neuron, 14.0% of the genome moved to the lamina and 8.5% left it. Of 739 genes released, 305 moved to nuclear speckles, which are hubs of active genes.
  - 560 of 2,675 bivalent genes in the stem cells sat at the lamina, and they were expressed less than bivalent genes elsewhere (Fig. 3a).
  - Bivalent genes that lost H3K27me3 rose about twofold on average. Those that also moved from lamina to speckles rose about eightfold, but that group is only 39 genes (Fig. 3b).
  - Removing H3K27me3 with a drug did not move genes off the lamina, and *MEF2C* and *LRRC7* stayed low (Fig. 4c,d).
  - Tethering a reporter plasmid to the lamina cut its output to roughly a third. Removing H3K27me3 did not restore it (Fig. 4g,m).
- **Figures that carry the claim:** Fig. 3b (movement and activation) and Fig. 4d,m (position separated from H3K27me3).
- **Bearing on competence:** relevant to bivalent genes in pluripotent cells. Position adds a layer of control that the histone marks do not reveal.
- **Cannot show:**
  - Competence. No experiment moved a natural gene and then tested the cell's response to a differentiation signal.
  - Whether movement causes activation in the brain. The tissue data compare two cell types, and the tethering test used a plasmid in kidney-derived cells.

## Marin et al. 2025 — without lamina tethers, stem cells still change state but lose fidelity

Marin HC, Allen C, Simental E et al. *The nuclear periphery confers repression on H3K9me2-marked genes and transposons to shape cell fate*. Nature Cell Biology 27, 1311–1326 (2025). [Article](https://doi.org/10.1038/s41556-025-01703-z) · PMC12339402

- **Read:** full text and all legends. Figs. 6 and 8 viewed as images.
- **System:** mouse ESCs lacking all lamins and the lamin B receptor, then pushed from naive pluripotency to epiblast-like cells (EpiLCs), which model the next stage of the embryo.
- **Measured:**
  - Silent chromatin came off the nuclear edge, but its H3K9me2 mark stayed on the same regions (Fig. 3e–h).
  - 2,904 genes rose more than twofold and 1,595 fell. Most genes at the lamina did not change, so the authors conclude that release alone does not switch genes on.
  - Only about a quarter as many mutant cells as normal cells were present after two days of differentiation (Fig. 6b). Restoring the lamin B receptor rescued them (Fig. 6d).
  - Of the surviving mutant cells, about 90% had switched on Otx2 and lost Nanog, similar to normal cells (Fig. 6c).
  - Survivors also switched on genes of other lineages, such as *Gata6* and *Wnt5a* (Fig. 8h–j).
- **Figures that carry the claim:** Fig. 6b,c (survival against identity) and Fig. 8h (wrong-lineage genes).
- **Bearing on competence:** the lamina helps keep the response clean and the cells alive. It is not needed for the change of state itself.
- **Caution for reuse:** the abstract says mutant cells "fail to differentiate into epiblast-like cells". The results are narrower. The authors write that peripheral positioning "is not required for the transition from naive to primed pluripotency per se".
- **Cannot show:** that position is the only cause. Lamins and the lamin B receptor have other jobs, although the authors ruled out cholesterol synthesis and cell spreading. Only one clone lacking all four proteins survived, and active transposons may explain part of the cell death.
