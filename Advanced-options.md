These options are listed by `crush-rs -H`. The defaults are the settings used in the paper. Change them only if you have a reason to.

## Resolution ladder

| Flag | Default | Meaning |
|---|---|---|
| `-r, --res` | 1000 | Finest resolution |
| `-m, --maxres` | 1000000 | Coarsest resolution in the walk |
| `-Z, --eigenres` | 100000 | Resolution used for the eigenvector initialisation |

## Output

| Flag | Default | Meaning |
|---|---|---|
| `-B, --bigwig 0\|1` | 1 | Write bigWig files (needs `bedGraphToBigWig`) |
| `--keep-bedgraph 0\|1` | 1 | Keep the bedGraph next to the bigWig |
| `--chr-prefix 0\|1` | 1 | Add `chr` to bigWig chromosome names that lack it (bigWig only) |
| `--clamp V` | 500 | Cap scores at ±V after rescaling. 0 turns the cap off. |
| `--keepres SPEC` | off | Also write per-resolution tracks: `all`, or a comma-separated list such as `100000,10000,5000` |

## Algorithm

| Flag | Default | Meaning |
|---|---|---|
| `-N, --norm` | NONE | `.hic` normalisation: NONE, VC, VC_SQRT, KR or SCALE |
| `-T, --threshold` | 10 | Cap on distance-normalised values, which limits extreme outliers |
| `-w, --window` | 5 | Sliding-window width in kb |
| `-d, --distance` | 0 | Ignore contacts closer than this many bp |
| `-u, --upperlim` | 0 (all) | Ignore contacts farther than this many bp |
| `-p, --pcalculation 0\|1` | 0 | Compute p-values and write the q-value and q-filtered tracks. This adds a pass at the finest resolution. |
| `-q, --qvalue` | 0.05 | FDR threshold for the q-filtered track |
| `-E, --endZ` | 1000 | Mean-centre each chromosome at resolutions ≥ this value. 0 turns it off. |
| `-V, --vc-filter 0\|1` | 1 | Drop bins with no coverage (centromeres, gaps) |
| `-M, --shifter-mode` | coarse | `coarse` re-centres each finer track on the coarser one, which keeps regional structure. `highpass` subtracts only the local mean (v1 behaviour). |
| `--coarse-interp 0\|1` | 1 | Interpolate the coarse track between bin centres when re-centring, so that no steps appear at coarse bin edges |
| `--reverse-pass 0\|1` | 1 | After the finest resolution, score every resolution again, seeded from the finest result |

## Initialisation

| Flag | Default | Meaning |
|---|---|---|
| `--seed-select` | both | `both` runs the walk from the annotation seeds and from the eigenvector seeds, and keeps the stronger result per chromosome. This doubles the run time. Use `annotation` or `eigen` to run one route only. |
| `--orient 0\|1` | 1 | Flip any chromosome whose track anti-correlates with gene density minus low-GC density |
| `--eigen-init 0\|1` | 1 | Seed round 0 from a principal component. Use 0 to seed from `-a`/`-b` only. |
| `-e, --eigenfile FILE` | none | Seed round 0 from this bedGraph instead, e.g. a pseudo-bulk track for single cells |

## Seeding

| Flag | Default | Meaning |
|---|---|---|
| `--seed-res` | 500 | Resolution at which seeds are kept, independent of the pass being scored |
| `--seed-split` | sign | Split new seeds into A and B at 0 (`sign`) or at each sample's median (`median`). `sign` is more reproducible between replicates. |
| `--seed-frac` | 1.0 | Fraction of bins used as seeds, taken from the extremes. For example, 0.5 drops the middle half. |
| `--seed-damping` | 0 | Fraction of the previous round's seeds carried forward |
| `--seed-anchor 0\|1` | 0 | Keep the seed positions fixed to the original annotation and only relabel them |

## Compatibility

| Flag | Meaning |
|---|---|
| `--v1` | Run the line-for-line port of the bash v1 pipeline. See [CRUSH v1 vs v2](CRUSH-v1-vs-v2). |
| `--reshift 0\|1` | `--v1` only: apply bash v1's Final Shifter |
| `--smoothing 0\|1` | `--v1` only: apply bash v1's 3-point smoothing after the Final Shifter |
