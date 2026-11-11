All output goes into `-O` (default `CRUSHtracks/`). Every file name starts with the `-o` prefix, and `{res}` is the `-r` resolution.

## Files

| File | When | Contents |
|---|---|---|
| `{pre}mergedCrush_{res}.bedgraph` | always | **The compartment track.** |
| `{pre}mergedCrush_{res}.bw` | if `bedGraphToBigWig` is installed | The same track as a bigWig |
| `{pre}mergedqvalue_{res}.bedgraph` | `-p 1` | Benjamini–Hochberg q-value for each bin |
| `{pre}mergedCrush_{res}_qfiltered.bedgraph` | `-p 1` and `-q` > 0 | The track restricted to bins with q ≤ `-q` |
| `{pre}Crush_{r}.bedgraph` | `--keepres` | The final round's track at resolution `r` |

## Reading the track

* **A is positive and B is negative**, on every chromosome. Unlike the eigenvector, you never need to flip the sign.
* The scores are rescaled so that the genome-wide mean |score| is 100. They are then capped at ±500, because a few bins can sit orders of magnitude away from the rest, and IGV autoscales to them. Use `--clamp 0` to keep the raw rescaled values.
* Bins with no coverage (centromeres, gaps, unmappable regions) are left out of the track, not set to 0.
* By default, bigWig chromosome names get a `chr` prefix if they lack one, so the file loads against IGV's hg19 and hg38. The bedGraph keeps the names from your size file. Use `--chr-prefix 0` to turn this off.
* The magnitude of a score reflects how strongly a bin prefers A or B contacts. To compare samples, IQR-normalise each track first.

## Compartment check

At the end of every run, CRUSH prints a table like this one:

```
  compartment check
      (AA+BB)/2AB over quartiles of the merged track, scored at 100 kb,
      contacts >= 1 Mb apart; 1.0 = the track shifted along itself
        1       1.934   null 0.996   z   116.2      2256 bins
        10      2.203   null 0.996   z   143.6      1302 bins
        ...
        X       1.515   null 0.998   z   220.0      1519 bins
      median over 23 chromosomes: 2.079  [supported]
```
(GM12878, 20.3 B contacts, `-r 1000`.) Columns: the strength, the null (the same track shifted along the chromosome), a z-score against the null, and the number of 100 kb bins scored.

The check takes the top and bottom quartiles of the track, labels them A and B, and compares contacts within each compartment with contacts between them, using observed/expected contacts ≥ 1 Mb apart. The null value comes from the same track shifted around the chromosome. It has the same shape but no longer lines up with the map, so it sits near 1.0.

| Median | Message | Meaning |
|---|---|---|
| ≥ 1.40 | supported | The contacts support the track. |
| 1.20–1.40 | inconclusive (NOTE) | Weak or unusual compartments. Short-range compartments, such as in pachytene, land here. Check before interpreting. |
| < 1.20 | unsupported (WARNING) | At chance. The map does not support the track. Possible causes: there are no compartments (e.g. mitosis), there are too few contacts, or the normalisation (`-N`) is wrong. |

CRUSH always writes a signed track, whatever the input. The check is how you tell a real compartment track from one that merely looks like one. The check is advisory: a low score never stops a run.

## Messages during a run

* `NOTE: no data for chrN at R bp — skipping`: that chromosome has no contacts at that resolution. This is common for chrY and small contigs.
* `NOTE: no usable seeds at R bp — skipping this pass`: one resolution had too few A or B seeds. The walk continues with the other resolutions.
* `NOTE: bedGraphToBigWig not on PATH`: only bedGraph files are written.
