## Try the demo first

The repository includes a small demo: chr20 of a 100M-contact LCL Hi-C map, called at 1 kb in about 10 seconds. It is a quick way to check your installation:

```
cd CRUSH/demo
./run_demo.sh
```

The script runs CRUSH and checks the output against the expected track. See [demo/README.md](https://github.com/JRowleyLab/CRUSH/tree/main/demo).

## Basic run

```
crush-rs -i sample.hic -g hg38.sizes -a hg38_genes.bed -b hg38.fa -r 1000 -c 16 -o sample_
```

This writes `CRUSHtracks/sample_mergedCrush_1000.bedgraph`, plus a `.bw` if `bedGraphToBigWig` is available.

## Required inputs

| Flag | Input |
|---|---|
| `-i, --hic` | A `.hic` file (Juicer, versions 6–9) |
| `-g, --genomesize` | Chromosome sizes, 2 columns. Only these chromosomes are run. |
| `-a, --initialA` | A BED file that marks A, usually genes |
| `-b, --initialB` | A BED file that marks B, or a genome FASTA (low-GC 500 bp bins are used) |

## Common options

| Flag | Default | Meaning |
|---|---|---|
| `-r, --res` | 1000 | Finest resolution. The `.hic` file must contain it. |
| `-m, --maxres` | 1000000 | Coarsest resolution to start the walk from |
| `-c, --cpu` | 24 | Number of threads (chromosomes run in parallel) |
| `-o, --outpre` | none | Prefix for the output files |
| `-O, --outdir` | `CRUSHtracks` | Output folder |
| `-N, --norm` | NONE | Normalisation to read from the `.hic` file: NONE, VC, VC_SQRT, KR or SCALE |

## Choosing a resolution

CRUSH walks through **every resolution stored in the `.hic` file** between `-m` and `-r`. For a standard Juicer file, the walk is 1 Mb → 500 kb → 250 kb → 100 kb → 50 kb → 25 kb → 10 kb → 5 kb → 1 kb.

Depth guidelines from the paper (LCL subsampling):

| Contacts | Resolution that is reliable with CRUSH |
|---|---|
| ~100 M | 1 kb calls already agree well with the 20.3 B-contact map |
| ≥ 1 B | 1 kb |

The eigenvector needed about 5 B contacts to reach comparable agreement. For sparse maps, use the compartment check at the end of the run to decide whether the track is supported ([Output files](Output-files#compartment-check)).

## Examples

Several resolutions, keeping the per-resolution tracks:

```
crush-rs -i sample.hic -g hg38.sizes -a genes.bed -b hg38.fa -r 5000 --keepres 100000,25000,5000 -o sample_
```

KR-balanced input with q-values:

```
crush-rs -i sample.hic -g hg38.sizes -a genes.bed -b hg38.fa -r 1000 -N KR -p 1 -q 0.05 -o sample_
```

Short-range contacts only, e.g. to test whether calls hold without long-range contacts:

```
crush-rs -i sample.hic -g hg38.sizes -a genes.bed -b hg38.fa -r 25000 -u 10000000 -o sample_short_
```

Long-range contacts only (> 10 Mb):

```
crush-rs -i sample.hic -g hg38.sizes -a genes.bed -b hg38.fa -r 25000 -d 10000000 -o sample_long_
```

Use a single seeding route, which halves the run time:

```
crush-rs ... --seed-select annotation    # or: eigen
```

## Comparing samples

CRUSH rescales each track so that the mean |score| is 100, so tracks from different maps are on the same scale. For differential analysis between samples, we IQR-normalise each track before taking differences. This is the scale used for the comparisons in the paper.

## Resources

Genome-wide, human, 24 threads:

| Contacts | 100 kb | 25 kb | 1 kb |
|---|---|---|---|
| 100 M | 1.4 min, 2.3 GB | 1.5 min, 2.6 GB | 3.3 min, 3.5 GB |
| 250 M | 1.2 min, 2.4 GB | 1.6 min, 3.6 GB | 4.0 min, 5.4 GB |
| 500 M | 1.1 min, 2.4 GB | 1.7 min, 4.2 GB | 6.7 min, 8.9 GB |
| 1 B | 1.2 min, 2.4 GB | 1.9 min, 5.1 GB | 6.4 min, 15 GB |
| 5 B | 1.2 min, 2.3 GB | 2.3 min, 7.5 GB | 14 min, 58 GB |
| 20.3 B | 1.2 min, 2.3 GB | 2.4 min, 9.0 GB | 33 min, 175 GB |

Memory grows with the number of contacts at the finest resolution. The largest chromosomes run at the same time, so lowering `-c` also lowers peak memory.
