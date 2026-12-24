# One locus, three studies, opposite answers

These notes support the section on what the measurements can and cannot resolve. The three live-imaging papers below all measure enhancer–promoter proximity in mouse embryonic stem cells, two of them at the same gene, and they disagree about whether transcription tracks proximity. The disagreement is the section's subject.

**Terms used here**

- **3C and its descendants (Hi-C, Micro-C, Region Capture Micro-C):** methods that chemically join DNA segments that are near each other, then sequence the joins. They give a contact frequency averaged over millions of cells, not a distance.
- **Live-cell imaging of a locus:** two chosen points on the chromosome are made fluorescent, in different colours, and watched in a living cell. This gives a physical distance in nanometres, in one cell, over time.
- **MS2 tagging:** a sequence added to a gene so that each new RNA molecule lights up. Watching it alongside the two labelled points shows transcription and distance at once.
- **Localization precision:** how accurately the centre of a fluorescent spot can be placed. It sets the smallest distance the experiment can honestly report.
- **Transcriptional burst:** genes do not transcribe steadily. They fire in episodes lasting minutes, separated by silence.
- **Loop extrusion:** the cohesin complex threads DNA through itself, pulling a loop out progressively, like reeling in a rope.

## Alexander et al. 2019 — at 40–50 nm resolution, Sox2 transcription has nothing to do with enhancer proximity

Alexander JM, Guan J, Li B, Maliskova L et al. *Live-cell imaging reveals enhancer-dependent Sox2 transcription in the absence of enhancer proximity*. eLife 8, e41769 (2019). [Article](https://doi.org/10.7554/eLife.41769) · PMC6534382

- **Read:** full text and all legends. Fig. 6 viewed as an image.
- **System:** mouse ESCs with cuO and tetO operator arrays inserted either side of the ~111 kb separating *Sox2* from its control region (SCR), imaged live by confocal microscopy at 20-second intervals, with MS2 tagging of *Sox2* to read transcription at the same time. Two control label pairs and a CRISPR deletion that shortens the tether to 14 kb.
- **Measured:**
  - Localization precision 12/10/36 nm (x/y/z) for one label and 16/16/50 nm for the other, giving **3D distance uncertainty of 40–50 nm; distances below 55 nm are dominated by noise**, which the authors state plainly.
  - The *Sox2*–SCR distance distribution is **unimodal with positive skew** (Hartigan's dip test p = 1), not the two-peaked mixture a looped and unlooped population would give. Mean separation 339 nm; 2.1% of measurements above 750 nm, 0.35% above 1 µm (Fig. 2B).
  - **The *Sox2*–SCR pair is no closer than the SCR paired with a non-specific control** (Fig. 2C,D). The deletion leaving a 14 kb tether does shift distances markedly shorter, so the assay can see a real contact when one exists.
  - Locus organisation is robust to activity. Differentiation to neural or mesodermal precursors compacts the whole locus regardless of whether *Sox2* is on; deleting the SCR, which drops *Sox2* from that allele to undetectable, shifts distances only slightly and the cells still cluster with other ESCs (Fig. 3C,D).
  - Dynamics are slow. Relative step size 180 nm and change in separation 79 nm per 20-second frame; few pairs explore their full range in 25 minutes; autocorrelation flattens beyond 10 minutes, which the authors read as long-lived conformational memory (Fig. 4C,D).
  - **Encounters depend on where a cell starts.** 73% of pairs beginning within 200 nm have at least one encounter below 100 nm during 25 minutes; this falls to 18% for pairs beginning beyond 600 nm (Fig. 4E).
  - **No association between proximity and transcription.** Percent time bursting is flat across distance bins; bursting and non-bursting frames do not differ (Mann–Whitney p = 0.68); burst-aligned traces match a shuffled control; mean distance does not correlate with transcriptional activity (Spearman ρ = 0.06 among transcribing cells); transcribing and non-transcribing cells do not differ (p = 0.15) (Fig. 6C–G).
- **Figures that carry the claim:** Fig. 6C (bursting flat across distance), Fig. 6E (burst-centred traces identical to random), Fig. 2C,D (no special proximity).
- **Bearing on the section:** the clearest published statement that spatial proximity and 3C contact are not the same quantity. The authors say so: their observations "may allude to fundamental differences between spatial proximity and the features captured by proximity ligation."
- **Caution for reuse.** The lowest distance bin in Fig. 6C is **0–150 nm**, which lumps the range later reported as productive (≲100 nm) together with distances half again as large. With a mean of 339 nm and 40–50 nm uncertainty, few measurements fall in the productive range and none can be resolved within it. *This reading is ours, not the authors'.* The labels also sit kilobases from the promoter and the SCR, which the authors flag as a source of error.
- **Cannot show:** that no productive contact occurs, only that none is detectable at this precision and at 20-second sampling. The authors propose two alternatives themselves (Fig. 6H): long-lived activation outlasting the contact, or activation at a distance through an activator hub.

## Li et al. 2020 — at ≈20 nm resolution, the same enhancers are usually close

Li J, Hsu A, Hua Y, Wang G et al. *Single-gene imaging links genome topology, promoter-enhancer communication and transcription control*. Nature Structural & Molecular Biology 27, 1032–1040 (2020). [Article](https://doi.org/10.1038/s41594-020-0493-6) · PMC7644657

- **Read:** full text and all legends. Figures read from legends only; no figure images were in the open-access package.
- **System:** mouse ESCs. Fluorescent catalytically dead Cas9 guided by up to 18 guide RNAs tags a genomic region **spanning under 1 kb**, and the distance is measured to the MS2-tagged transcription site itself rather than to a second DNA tag. Nine regions across the *Pou5f1* locus and five across *Sox2*.
- **Measured:**
  - Replicate distance measurements agree to **≈20 nm r.m.s.** (Extended Data Fig. 3a,b).
  - At *Pou5f1*, the −20 kb and +40 kb putative enhancers sit on average within the regulatory-factor clustering distance of under 200 nm, and each individual distal enhancer cluster is close to the transcription site in **60% to over 80% of measurements** (Fig. 4b,c).
  - At *Sox2*, **the enhancer clusters 90–110 kb downstream — the SCR region — are frequently within 180 nm of the transcription site** (Extended Data Fig. 4b,c).
  - Regulatory factors cluster at scales of ~100–200 nm, and their recruitment depends on specific DNA and chromatin recognition rather than on unstructured-region interactions.
- **Figures that carry the claim:** Fig. 4b,c (*Pou5f1*), Extended Data Fig. 4b,c (*Sox2*).
- **Bearing on the section:** the same locus and cell type as Alexander and colleagues, a tenfold smaller tag, twice the precision, distance measured to the transcription site by construction — and the opposite answer. The variable that changed is the measurement.
- **Caution for reuse:** measuring to the transcription site means only transcribing alleles contribute a reference point, so the comparison is not symmetric with a DNA-to-DNA measurement. This paper and the next come from the same laboratory, so their agreement is not independent corroboration.
- **Cannot show:** causation. Proximity and activity are observed together; nothing is perturbed.

## Cheng et al. 2026 — productive encounters are ≲100 nm, timed to bursts, and actively made

Cheng L, De C, Li J, Korff R, Pertsinidis A. *Mechanisms of transcription control by distal enhancers from single-gene nanoscopy*. Cell 189, 8059–8076.e19 (2026). [Article](https://doi.org/10.1016/j.cell.2026.09.028) · PMC13744399

- **Read:** full text and all legends. Figures read from legends only; no figure images were in the open-access package.
- **System:** mouse ESCs at *Klf4*, *Tbx3* and *Sox2*. Operator arrays of 48–96 repeats (~1.5–3 kb) knocked in **2.7–5 kb from contact points predicted by Micro-C**, with MS2 in a third colour; ~13 nm localization error in the imaging plane, 2D distance precision 28 nm, sub-second sampling. Plus a degron for the cohesin subunit RAD21, OligoPAINT FISH, PRO-seq and a 42 kb deletion.
- **Measured:**
  - Depleting RAD21 lowers burst frequency about twofold at *Klf4*, 1.5-fold at *Tbx3* and **1.3-fold at *Sox2***, while burst amplitude and duration change by under 15–20% inconsistently — so cohesin acts on burst initiation (Fig. 1C–E).
  - RAD21 loss raises median enhancer–promoter distance at genes whose nascent transcription falls, and specifically **removes encounters in the 150–200 nm range**; a control gene unaffected in PRO-seq shows unchanged distances (Fig. 1G,H).
  - **Deleting 42 kb between *Klf4* and its +55 kb enhancer shortens the distance, increases close-range encounters and raises burst frequency** (Fig. 1I–L). This is the converse experiment, and it is causal.
  - In live nanoscopy, enhancer and promoter approach to a median **≲100 nm before a burst begins**, stay close while RNA is made, and separate as the burst ends; the delay between approach and MS2 signal grows with gene length, matching Pol II elongation time (Fig. 2C–F).
  - Relative motion in the OFF state is strongly sub-diffusive, with an anomalous exponent of about 0.2–0.3, below ideal (0.5) or crumpled-polymer (0.4) expectations. A thousandfold increase in time raises the relative mean-square displacement only fourfold. The pair explores a 100 nm radius in under a second but needs hundreds of seconds to reach its average separation of 200–250 nm (Figs. S3N, S5B,C).
  - **A paradox that rules out passive search.** RAD21 depletion does not change the confinement radius but raises relative diffusivity, halving the relaxation time. A random-search model therefore predicts more encounters and more bursts; the measurement shows fewer (Figs. S5B–F).
  - Approaches before a burst are abrupt and monotonic, completing in a median under one minute — far faster than the OFF-state relaxation time — while separations are gradual and random. That asymmetry is a signature of loop extrusion, and **RAD21 depletion abolishes it**, making approach and separation mirror images (Fig. 3A–H).
  - From a ~20-second closure time for the last 10–30 kb of a ~60 kb loop, extrusion speed is estimated at **0.5–1.5 kb per second**.
  - Mechanistically, the encounter embeds the promoter in clusters of general transcription factors that form at the enhancer.
- **Figures that carry the claim:** Fig. 2D–F (approach, burst, separation), Fig. 3A–H (kinetic asymmetry and its loss without cohesin), Fig. 1I–L (shorten the distance, raise the burst rate).
- **Bearing on the section:** supplies the causal link the earlier sections could not find, and changes its direction. Proximity is not merely permissive; at these genes it is actively produced by extrusion and is rate-limiting for burst initiation. It also explains the *Sox2* disagreement from the other side: *Sox2* has the smallest cohesin effect of the three genes tested.
- **Caution for reuse:** alleles in long-OFF states that persist for hours are **excluded** from the burst analysis, on the stated grounds that including them would blend two phenomena. That is defensible and it is also precisely the population that would dilute an association in an analysis which keeps them. The authors note their tags still sit 2.7–5 kb away, that 2D tracking cannot give absolute encounter rates, and that the conclusions apply most directly to genes where cohesin matters.
- **Cannot show:** that this holds at genes with weak cohesin dependence, which the authors say is most genes; they describe cohesin as fine-tuning rather than determining output for most genes.

## What changes across the three

| | Alexander 2019 | Li 2020 | Cheng 2026 |
| --- | --- | --- | --- |
| Tag size and placement | operator arrays, kb from the elements | dCas9 over <1 kb | arrays 2.7–5 kb from Micro-C contact points |
| Distance precision | 40–50 nm in 3D; noise below 55 nm | ≈20 nm | 28 nm in 2D |
| Sampling | 20 s | snapshots | sub-second |
| Measured to | a second DNA tag | the transcription site | a second DNA tag, with MS2 |
| Long-OFF alleles | included | not applicable | excluded |
| Answer at *Sox2* | mean 339 nm, no link to bursting | clusters within 180 nm of the transcription site | 1.3-fold burst drop without cohesin |

The conclusion tracks the resolution and the placement of the probe, not the biology of the locus.
