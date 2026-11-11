CRUSH can score single-cell maps, such as Dip-C, at 25 kb. Individual cells are too sparse for a correlation matrix: the principal component is undefined on every chromosome. Seed round 0 from a **pseudo-bulk** track instead.

## 1. Pseudo-bulk seed track

Merge the cells of a dataset (or of each cell type) into one `.hic` file and run CRUSH on it at 100 kb:

```
crush-rs -i pseudobulk.hic -g mm10.sizes -a mm10_genes.bed -b mm10.fa -r 100000 -o pseudobulk_
```

## 2. Each cell

Each cell needs its own `.hic` file containing the resolutions you want to walk (e.g. 500 kb, 100 kb, 50 kb, 25 kb):

```
for c in cells/*.hic; do
  n=$(basename $c .hic)
  crush-rs -i $c -g mm10.sizes -a mm10_genes.bed -b mm10.fa \
           -e CRUSHtracks/pseudobulk_mergedCrush_100000.bedgraph --seed-select eigen \
           -m 500000 -r 25000 -c 4 -O cells_out -o ${n}_
done
```

The pseudo-bulk track is used **only** to seed the first round. Every later round is scored from the cell's own contacts. Every cell gets the same seed track, so the seeds cannot by themselves separate cell types.

## 3. Downstream

Build a cell × bin matrix from the per-cell tracks, z-score each feature, and run your dimensionality reduction. In the paper we used UMAP with the cosine metric, 15 neighbours and min_dist 0.01. Resolution matters: GM12878 and PBMCs separated only at 25 kb.

Expect the compartment check to give low or inconclusive values for single cells. With so few contacts, the check has little power.
