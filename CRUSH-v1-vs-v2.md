## Summary

| | v1 (bash, `CRUSH_v1.0` / `CRUSHv1.1`) | v2 (`crush-rs` 0.2) |
|---|---|---|
| Implementation | bash + awk + python + bedtools, with intermediate files on disk | A single Rust binary that works in memory |
| Input | `.hic`, `.mcool`, `.cool` | `.hic` only |
| Initialisation | Eigenvector, or annotations | Both, keeping the stronger result per chromosome. The principal component is chosen by its match to gene density and GC. |
| Orientation | From the seeds | Explicit check against gene density and GC |
| Compartment check | none | Printed at the end of every run |
| Time, 1 kb, 20.3 B contacts | 192 min | 33 min |

## Which version to use

Use v2 for new analyses. If you are comparing against tracks made with v1 (including those in the first version of the paper), regenerate both sides with the same version rather than mixing versions within one comparison.

## Reproducing v1 tracks

```
crush-rs --v1 -i sample.hic -g hg19.sizes -a hg19_genes.bed -b hg19.fa -r 1000 -o sample_v1_
```

`--v1` defaults to the bash pipeline's settings (`-m 2500000 -w 5 -T 10`). Flags you set explicitly still override them. For runs made before eigenvector seeding was added, also use `--eigen-init 0`.

We validated `--v1` against the published ENCODE 1 kb tracks in five cell lines: Pearson r = 1.000000, with identical signs in every bin.

The original bash scripts remain in the repository for reference.
