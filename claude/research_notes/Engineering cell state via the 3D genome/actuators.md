# Actuators: what we can actually do to the 3D genome, and what happens when we do

Per-paper notes. All read in full text from PMC; figure **legends** were available, figure images were not.

---

## Deng et al. 2014, Cell 158, 849–860 — forced looping, the field's best result

[doi:10.1016/j.cell.2014.05.050](https://doi.org/10.1016/j.cell.2014.05.050) · PMC4134511

**System.** The β-globin locus. One locus control region (LCR) is the dominant enhancer; the β-like globin promoters compete for it, and which one wins is developmentally switched. Engineered intervention: the self-association (SA) domain of Ldb1 — the part that makes the protein dimerise, nothing else — fused to an artificial zinc finger targeting a silenced globin promoter. No nuclease, no epigenetic writer: the construct's only function is to make two places stick together.

**Numbers.**
- Mouse embryonic βh1 in adult erythroblasts (G1E): 368-fold over control; in differentiating GATA1-restored cells, 26-fold, reaching ~15% of total β-globin against ~0.5% in controls.
- Mouse primary fetal-liver progenitors: ~800-fold, **exceeding 30% of total β-globin synthesis**.
- Human γ-globin in primary adult erythroblasts (GG1-SA): **~85% of total globin synthesis against ~25% in controls**; ~2.5-fold normalised to α-globin; β-globin down 13.5–18.1%.
- HbF by HPLC rose with a matching fall in HbA; total haemoglobin unchanged.
- **Nearly pancellular** HbF, against the heterocellular F-cell pattern that is normal. This matters therapeutically: it is the fraction of cells, not the mean, that determines whether sickling is prevented.
- Zinc finger without the SA domain gives ~1/6 of the effect, so most of it is the tethering, not the binding.

**Why it is a clean topology experiment.** In ΔLCR mice the activation is *completely abrogated* — so the construct is not acting as a local transcriptional activator, it needs the distal enhancer. 3C shows the LCR–γ contact appearing and the LCR–β contact diminishing. Activation of one gene comes at the expense of the other, which is what competition for a single limiting enhancer predicts.

**Figures carrying the claim.** Fig. 3 (LCR-dependence — the control that makes it a looping result), Fig. 4D–E (85% / reciprocal β loss), Fig. 5 (HbF protein by HPLC), Fig. 6 (pancellular distribution), Fig. 7 (3C showing the contact switch).

**What it cannot show.** It is one locus, and an unusual one: a single dominant enhancer with promoters in declared competition. Nothing here says the approach generalises — see Kim 2019 below, where the same class of intervention at an ordinary locus gives a modest effect. Off-target costs appeared in mouse (Band3, AHSP, Alas2 impaired, probably dominant-negative on endogenous Ldb1 complexes) though not in human cells. No in vivo or long-term safety data.

---

## Rao et al. 2017, Cell 171, 305–320 — remove every loop, and almost nothing happens

[doi:10.1016/j.cell.2017.09.026](https://doi.org/10.1016/j.cell.2017.09.026) · PMC5846482

**System.** Auxin-inducible degron on RAD21 in HCT116. Hi-C plus PRO-seq at 6 h, chosen early so effects are direct rather than consequences of a changed cell state.

**Numbers.**
- **All loop domains are eliminated.** Compartment domains and histone marks are not affected.
- Of 14,853 genes not expressed beforehand, **1% (216) were activated** — so loop domains are not what keeps most genes off.
- Of 12,222 expressed genes, **87% (10,615) changed by less than 30%**. **64 genes (0.5%) changed 2-fold. Two genes changed 5-fold.**
- Of those that did change, 61% down, 39% up.
- Downregulated genes cluster near superenhancers: 23 of 49 within 500 kb (4.8-fold enrichment); for the top 100 superenhancers, 8.5-fold.
- Without cohesin, superenhancers form hundreds of new links to each other, within and across chromosomes.
- Loops re-form fast on cohesin restoration — many megabase loops in under an hour.

**Figures.** Fig. 7A–D (PRO-seq, the effect-size distribution, superenhancer proximity of the responders).

**What it cannot show.** 6 h is deliberately early, so slow or indirect requirements are missed. HCT116 is one cancer line. Bulk PRO-seq averages over cells, so a change in burst *frequency* at a constant mean level would be invisible — which is exactly the variable Cheng et al. later found cohesin controls. "Loops are dispensable for most transcription" is the safe reading; "loop dynamics are dispensable" is not supported.

---

## Wang et al. 2018, Cell 175, 1405–1417 — CRISPR-GO, moving a locus to a compartment

[doi:10.1016/j.cell.2018.09.013](https://doi.org/10.1016/j.cell.2018.09.013) · PMC6239909

**System.** dCas9 plus a chemically induced dimerisation module that docks a targeted locus onto the nuclear periphery, Cajal bodies, or PML bodies. Inducible **and reversible**, which almost no other 3D-genome actuator is.

**Findings.** Efficient repositioning of both repetitive and non-repetitive loci. Periphery tethering suppresses the locus's movement and **reduces reporter expression**. Cajal-body association **represses endogenous genes over 30–600 kb**. Repositioning to the periphery happens by both mitosis-dependent and mitosis-independent routes. Telomere repositioning alters cellular phenotypes.

**Why it matters here.** This is the repressive counterpart to forced looping, and it is the modality that generalises best: sequestration into a repressive compartment does not require the target locus to have any special architecture. It is also the engineered version of what happens naturally at *hb* in *Drosophila* neuroblasts, where a 250 bp element drives lamina association and closes a competence window.

**What it cannot show.** Repression magnitudes are modest and mostly measured on reporters; the endogenous effect over 30–600 kb is regional rather than gene-specific, so specificity is limited by how much of the neighbourhood moves with the target.

---

## Kim et al. 2019, Nature Methods 16, 633–639 — LADL, a loop on demand, and a modest effect

[doi:10.1038/s41592-019-0436-5](https://doi.org/10.1038/s41592-019-0436-5) · PMC6599567

**System.** Light-activated dynamic looping. CRY2 and a dCas9–CIBN fusion heterodimerise under blue light, pulling two guide-targeted anchors together. No chemical cofactor, and in principle reversible and oscillatory on short timescales.

**Finding.** Applied to redirect a stretch enhancer away from its endogenous *Klf4* target and onto the *Zfp462* promoter. By single-molecule RNA FISH, de novo loop formation correlates with **"a modest but significant increase"** in *Zfp462* expression.

**Why it matters here.** This is the cleanest forced-proximity experiment at an ordinary locus, by the same logic as Deng's globin work — and the effect is modest rather than transformative. Read together, the pair is the central fact an engineer needs: the intervention class is sound; the effect size is set by the locus, not by the tool.

**What it cannot show.** Correlation between loop formation and expression in the same cells, not a demonstration that the loop caused it; no dose–response; one target pair.

---

## Park et al. 2023, Nature 620, 209–217 — HiDRO, screening for chemical handles

[doi:10.1038/s41586-023-06340-w](https://doi.org/10.1038/s41586-023-06340-w) · PMC11305015

**System.** High-throughput Oligopaint imaging (HiDRO) measuring chromatin interactions in single cells across thousands of samples; screen of the human druggable genome.

**Findings.** Over 300 factors influence interphase genome folding; **43 validated** as increasing or decreasing inter-TAD interactions. Genetic or chemical inhibition of the kinase **GSK3A increases long-range looping genome-wide, cohesin-dependently**.

**Why it matters here.** A fourth modality — small molecules — and the one with the clearest translational path. But its action is global: it turns a genome-wide dial, with no locus targeting.

**What it cannot show.** Imaging readout of interaction frequency, not of transcription; whether the folding changes have any transcriptional or phenotypic consequence is not established by the screen.

---

## The pattern across all four

| Modality | Targeted? | Reversible? | Effect on transcription |
| --- | --- | --- | --- |
| Tethered looping factor (Deng 2014) | yes | no | very large at a competitive locus |
| Light-induced loop (Kim 2019) | yes | yes, fast | modest at an ordinary locus |
| Compartment repositioning (Wang 2018) | yes | yes | repression, regional, 30–600 kb |
| Cohesin degron (Rao 2017) | no, global | yes | 0.5% of genes move 2-fold |
| Kinase inhibition (Park 2023) | no, global | yes | not measured |

The ordering is not explained by how good the tool is. Deng and Kim use the same idea — make two places stick together — and differ by two orders of magnitude in outcome. What differs is the locus: β-globin has one limiting enhancer that promoters compete for, so redirecting it both activates one gene and deactivates another. Most loci are not built that way, which is also why deleting every loop in the genome moves so few genes.

**Working rule.** Proximity is a useful actuator where access to a limiting enhancer is the rate-limiting step, and a weak one elsewhere. Repression by sequestration does not carry the same precondition, which is why it generalises better.

[[read_full_text_not_abstracts]]
