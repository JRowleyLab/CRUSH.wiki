## Summary

| | v1 (bash, `CRUSH_v1.0` / `CRUSHv1.1`) | v2 (`crush-rs` 0.2) |
|---|---|---|
| Implementation | bash + awk + python + bedtools, with intermediate files on disk | A single Rust binary that works in memory |
| Input | `.hic`, `.mcool`, `.cool` | `.hic` only |
| Initialisation | Eigenvector, or annotations | Both, keeping the stronger result per chromosome. The principal component is chosen by its match to gene density and GC. |
| Orientation | From the seeds | Explicit check against gene density and GC |
| Compartment check | none | Printed at the end of every run |
| Time, 1 kb, 20.3 B contacts | 192 min | 33 min |

## What changed in the algorithm

v2 fixes several behaviours of the bash pipeline. Each one is reproduced deliberately under `--v1`:

* **Sign of B-only bins.** In v1, a bin seen only by B seeds was given a positive contribution. In v2 it is negative.
* **z-score.** v1 normalised each contact by the *partner* bin's mean and SD. v2 uses the bin's own row.
* **Overlapping seeds.** In v1, A and B seed sets could overlap, and a seed ending on a bin edge also seeded the next bin. v2 keeps them disjoint.
* **Seed updates.** v1's re-initialised seeds collapsed back to the original annotation each round. v2 re-derives the seeds from the current score.
* **Shifter.** v1 declared a coarse-resolution input but never read it, so the shifter was a pure high-pass filter that removed regional signal. v2 re-centres each finer track on the coarser one (`--shifter-mode coarse`).
* **Reverse pass.** v1 used the sliding window of the current resolution for every coarser resolution. v2 uses each resolution's own window.
* **Merge.** v1 divided each resolution's score by its bin width before averaging. v2 does not.
* **Coverage.** v2 drops bins with no coverage instead of scoring them.

## Which version to use

Use v2 for new analyses. If you are comparing against tracks made with v1 (including those in the first version of the paper), regenerate both sides with the same version rather than mixing versions within one comparison.

## Reproducing v1 tracks

```
crush-rs --v1 -i sample.hic -g hg19.sizes -a hg19_genes.bed -b hg19.fa -r 1000 -o sample_v1_
```

`--v1` defaults to the bash pipeline's settings (`-m 2500000 -w 5 -T 10`). Flags you set explicitly still override them. For runs made before eigenvector seeding was added, also use `--eigen-init 0`.

We validated `--v1` against the published ENCODE 1 kb tracks in five cell lines: Pearson r = 1.000000, with identical signs in every bin.

The original bash scripts remain in the repository for reference.
