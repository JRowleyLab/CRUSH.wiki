## Requirements

There are two ways to get CRUSH:

| | Prebuilt binary | Build from source |
|---|---|---|
| Platform | Linux x86-64 (any distribution; statically linked) | Linux, macOS |
| Needs | Nothing | Rust toolchain 1.81 or newer (https://rustup.rs) |
| Where | `crush-rs` in the repository, or [Releases](https://github.com/JRowleyLab/CRUSH/releases) | `cargo build --release` |
| Speed | About 30% slower; identical output | Full speed |

Optional for both: UCSC `bedGraphToBigWig` on your `PATH`. If it is there, CRUSH also writes bigWig files.

That is all. Version 2 reads `.hic` files itself. Unlike the bash pipeline, it does not need bedtools, python, numpy, scipy, statsmodels, tqdm, hicstraw or cooler.

## Prebuilt binary (Linux x86-64)

The repository includes `crush-rs`, a statically linked binary of the current version. It needs no libraries and runs on any 64-bit Linux, including older cluster systems:

```
git clone https://github.com/JRowleyLab/CRUSH.git
cp CRUSH/crush-rs ~/bin/
crush-rs -h
```

It runs about 30% slower than a build from source, with identical output.

## Build from source

```
git clone https://github.com/JRowleyLab/CRUSH.git
cd CRUSH
cargo build --release
```

The binary is `target/release/crush-rs`. Copy it, or link it, somewhere on your `PATH`:

```
cp target/release/crush-rs ~/bin/
crush-rs -h
```

Rust dependencies (`flate2`, `nalgebra`, `rayon`) are fetched automatically by `cargo`.

## Getting bedGraphToBigWig

```
# Linux x86_64
wget https://hgdownload.soe.ucsc.edu/admin/exe/linux.x86_64/bedGraphToBigWig
chmod +x bedGraphToBigWig
# or: conda install -c bioconda ucsc-bedgraphtobigwig
```

If it is missing, CRUSH prints a note and writes bedGraph files only. Use `--bigwig 0` to turn the note off.

## Reference files

Besides the `.hic` file, you need the following for your genome build:

* **Chromosome sizes**, e.g. `hg38.chrom.sizes` from UCSC, or `cut -f1,2 genome.fa.fai`. Remove any chromosomes you do not want analysed, such as unplaced contigs, chrM or chrY.
* **A seeds (`-a`)**: a gene annotation BED, e.g. from a GENCODE or RefSeq GTF:
  ```
  awk '$3=="gene"' genes.gtf | awk 'BEGIN{OFS="\t"}{print $1,$4-1,$5}' > genes.bed
  ```
* **B seeds (`-b`)**: the genome FASTA. CRUSH picks low-GC 500 bp bins as B seeds. You can also give your own BED file.

Chromosome names must match between the size file, the BED files and the FASTA. The `.hic` file may differ from them by a `chr` prefix.

## Legacy bash version

The original `CRUSH_v1.0` and `CRUSHv1.1` bash scripts remain in the repository under `legacy/`. They need bash, bedtools, python3, numpy, scipy, statsmodels, tqdm, hicstraw (for `.hic`) and cooler (for `.mcool`). Use them only if you need `.mcool` input without converting it. To reproduce v1 tracks, use `crush-rs --v1` instead ([CRUSH v1 vs v2](CRUSH-v1-vs-v2)).
