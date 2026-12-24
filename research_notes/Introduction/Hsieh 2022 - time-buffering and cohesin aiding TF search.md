# Hsieh et al. 2022 — Architectural proteins establish rather than maintain E–P contacts, and cohesin speeds TF search

**Citation.** Hsieh T-HS, Cattoglio C, Slobodyanyuk E, Hansen AS, Darzacq X, Tjian R. "Enhancer–promoter interactions and transcription are largely maintained upon acute loss of CTCF, cohesin, WAPL or YY1." *Nature Genetics* 54 (2022), 1919–1932. [DOI](https://doi.org/10.1038/s41588-022-01223-8) · [PubMed 36471071](https://pubmed.ncbi.nlm.nih.gov/36471071/) · PMC9729117.
**Read.** Full text and complete figure legends, via PubMed Central. Figure images not retrieved.

## System
Mouse ESCs with auxin-inducible degrons on CTCF, RAD21, WAPL or YY1, degraded for only **3 hours** — deliberately shorter than the 6–48 h used previously, to separate direct from secondary effects. Micro-C, ChIP-seq, mNET-seq for nascent transcription, total RNA-seq, and single-molecule live imaging (spaSPT, PALM, FRAP).

## What was measured
- **>75,190 loops** called: ~13,735 cohesin, ~20,369 E–P, ~7,433 P–P, ~700 Polycomb. E–P/P–P loop strength correlates with expression; **cohesin loop strength does not**.
- **~22.5% of E–P and ~33.2% of P–P loops cross TAD boundaries** at intensity comparable to equidistant intra-TAD loops, and the genes at their anchors are expressed as well or better. The crossed boundaries carry the **same CTCF and RAD21 occupancy** as uncrossed ones — boundaries insulate cohesin loops far more effectively than they insulate E–P contacts.
- After depletion, **~90% of cohesin loops are lost** (CTCF or RAD21), yet **~80% of E–P and ~90% of P–P contacts are unchanged**. Mean intensity falls ~22.2% (CTCF) and ~29.1% (RAD21) for E–P, but only ~4.1% and ~8.4% for P–P.
- **Transcription barely moves at 3 h**: ~50 transcripts changed on CTCF loss, **~5 on RAD21**, 2 on WAPL. The early responders are cell-type-specific transcription factors (*Sox21*, *Myc*, *Klf4*) and they sit at loop anchors and TAD boundaries; genes changing at later timepoints do not, which the authors use to separate direct from indirect effects.
- **YY1 is not the architect it was proposed to be**: acute depletion moved ~1% of loops and ~11 to 34 genes. Imaging explains why — only ~31% of YY1 is chromatin-bound with residence times of ~13 s and ~1 min, against CTCF at ~50% bound for 1–4 min and cohesin for 20–25 min.
- **The unexpected result.** Cohesin depletion, but not CTCF depletion, cut YY1's bound fraction from ~33% to ~22% and slowed its **target search from 28 s to 61 s** (k_on down ~54%) without changing residence time. 3,504 of ~41,989 YY1 peaks were lost, >82% at promoters. SOX2 and KLF4 bound fractions fell ~20% too. **Cohesin helps transcription factors find their sites.**

## What it cannot show
Three hours is short by design, which is the point but also the limit: nothing here addresses what happens over a differentiation timescale. mESCs only, steady state only, no cell-state transition. The authors are explicit that an alternative reading of their data is simply that CTCF and cohesin regulate a small specific gene set rather than acting as a universal rule.

## Why it matters for this perspective
The Introduction cites it correctly as a counterweight — but citing it **only** as a counterweight misrepresents what the authors concluded.

Their stated model is the **"time-buffering" model**: CTCF, cohesin and other architectural factors **contribute to the establishment of E–P interactions but not to their maintenance**, with a molecular memory — histone marks, remodelling, DNA modification — holding contacts in place for hours afterwards. That is the review's own thesis, proposed by the authors of the paper the review uses to argue against folding. Paragraph 8 of the Introduction should say so; it costs one clause and it is more honest about the source.

The TF-search result is the other reason to keep this paper close. It supplies a **mechanism** for the activation-specific requirement that Lee and the NIPBL preprint measure: if cohesin loss doubles the time a factor needs to find its site, that is invisible at steady state and costly precisely when a new program must be switched on. It also means the two bodies of evidence are not in conflict — the same perturbation can leave existing contacts untouched and still block the building of new ones.
