![](https://github.com/JRowleyLab/CRUSH/raw/main/examples/figures/CRUSH_logo.jpg)

## What is CRUSH?

CRUSH (**C**ompartmental **R**efinement for **U**ltraprecise **S**tratification within **H**i-C) calls A/B compartments in chromatin conformation maps at resolutions down to 1 kb. It has been used on Hi-C, Micro-C and single-cell Hi-C (Dip-C). It needs far less sequencing depth than the eigenvector, which makes kilobase-scale compartments reachable in standard-depth and precious samples. It also gives more consistent calls between Hi-C and Micro-C.

## How does CRUSH work?

The eigenvector decomposes the whole contact matrix and reports its largest axis of variance. That axis is not always the compartment axis. CRUSH works differently. For each bin, it measures how strongly the bin interacts with A-type and B-type reference regions. This is the Genomic Interaction (GI) score: positive means A, negative means B.

1. **Initialisation.** CRUSH starts at the coarsest resolution. It computes the top principal components of the observed/expected Pearson matrix and keeps the component that best matches gene density (high) and low GC (low). PC1 is not used blindly. In parallel, CRUSH also seeds a second run from the `-a` and `-b` annotations (genes, and low-GC bins).
2. **Resolution walk.** At each resolution stored in the `.hic` file, from coarse to fine, every bin is scored against the current A and B seeds. The seeds are then re-derived from that score. Each finer track is re-centred on the coarser one so that regional structure is kept.
3. **Reverse pass.** Once the finest resolution has been scored, every resolution is scored again, seeded from that fine result. Information therefore flows both down and back up the ladder.
4. **Merge and orientation.** The resolutions are merged into one track at the finest resolution. For each chromosome, CRUSH keeps whichever of the two runs (eigenvector-seeded or annotation-seeded) gives the stronger compartments. Chromosomes are oriented so that A is the gene-rich, GC-rich side.
5. **Compartment check.** CRUSH measures whether the contacts actually support the track it wrote ([Output files](Output-files#compartment-check)).

The final calls do not depend on the starting seeds. GC-only and random initialisations reach the same track. The annotations are needed only to decide which side is A.

## Pages

* [Installation and Dependencies](Installation-and-Dependencies)
* [Running CRUSH](Running-CRUSH)
* [Output files](Output-files)
* [Advanced options](Advanced-options)
* [CRUSH v1 vs v2](CRUSH-v1-vs-v2)
* [Single-cell Hi-C](Single-cell-Hi-C)
* [Troubleshooting](Troubleshooting)
