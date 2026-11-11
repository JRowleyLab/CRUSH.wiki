**`.hic version N is not supported (need 6-9)`**
The file was written by a very old or very new Juicer. Rebuild it with Juicer Tools `pre`.

**I have an `.mcool` file**
v2 reads `.hic` only. Convert the `.mcool`: export the pairs with `cooler dump --join` and run Juicer Tools `pre` at all the resolutions you need. Alternatively, use the legacy bash `legacy/CRUSH_v1.0`.

**`--keepres asked for [...], which the walk never visits`**
You can only keep resolutions that are on the ladder. The ladder is every resolution in the `.hic` file between `-m` and `-r`, and the error message lists it.

**The `.hic` file does not contain my `-r` resolution**
CRUSH walks only the resolutions that are stored in the file. Rebuild the `.hic` file with that resolution, or choose a resolution that is listed.

**No output for some chromosomes**
They have no contacts at that resolution, or they are missing from the size file. The chromosome names in the size file, the BED files and the FASTA must match each other.

**WARNING: compartment strength ... is at chance**
The contact map does not support the track. Check the normalisation (`-N`), the depth, and whether the cells are mitotic. See [Output files](Output-files#compartment-check).

**The track looks flat in IGV**
A few extreme bins can flatten IGV's autoscale. The default `--clamp 500` prevents this. If you used `--clamp 0`, set IGV's data range manually.

**bigWig will not load in IGV (chromosome not found)**
The genome in IGV uses different chromosome names. By default the bigWig gets `chr` prefixes; use `--chr-prefix 0` for genomes without them.

**Memory**
Peak memory grows with the number of contacts at the finest resolution (about 175 GB for 20 B contacts at 1 kb). Lower `-c` so that fewer large chromosomes are processed at once, or run at 5 kb.

**Run time**
`--seed-select both` (the default) runs the walk twice. Use `--seed-select annotation` or `--seed-select eigen` to halve the time.
