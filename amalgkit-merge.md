## Overview
The `amalgkit merge` command consolidates the output from [`amalgkit quant`](https://github.com/kfuku52/amalgkit/wiki/amalgkit-quant), gathering expression data from all samples listed in `metadata.tsv` into a unified file for each species. This consolidated format is essential for both [`amalgkit cstmm`](https://github.com/kfuku52/amalgkit/wiki/amalgkit-cstmm) and [`amalgkit curate`](https://github.com/kfuku52/amalgkit/wiki/amalgkit-curate).

## Example command
If the outputs of [`amalgkit quant`](https://github.com/kfuku52/amalgkit/wiki/amalgkit-quant) and [`amalgkit metadata`](https://github.com/kfuku52/amalgkit/wiki/amalgkit-metadata) are in the same working directory, you can run `amalgkit merge` with the following simple command:
``` 
amalgkit merge --out_dir "./"
```
## Example outputs

### `GENUS_SPECIES_eff_length.tsv`
|target_id|SRR5293276|SRR5293273|SRR5293269|SRR5293266|SRR606855|SRR606852|SRR606854|SRR606853|SRR5293262|SRR5293261|SRR9087794|SRR5293260|
|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|
|Amborella_trichopoda_AmTr_v1.0_scaffold04288.1|62.7904|64.9115|64.4135|64.8845|27.8721|27.8721|27.8721|27.8721|65.2098|51.4336|61.4917|70.9078|
|Amborella_trichopoda_AmTr_v1.0_scaffold03588.1|437.932|441.25|441.095|439.537|422|422|422|422|348.469|363.874|434.085|350.633|
|Amborella_trichopoda_AmTr_v1.0_scaffold01954.1|455.888|459.239|459.028|457.492|440|440|440|440|366.469|381.865|452.073|368.598|

### `GENUS_SPECIES_est_counts.tsv`
|target_id|SRR5293276|SRR5293273|SRR5293269|SRR5293266|SRR606855|SRR606852|SRR606854|SRR606853|SRR5293262|SRR5293261|SRR9087794|SRR5293260|
|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|
|Amborella_trichopoda_AmTr_v1.0_scaffold04288.1|0|0|0|0|0|0|0|0|0|0|0|0|
|Amborella_trichopoda_AmTr_v1.0_scaffold03588.1|19.4268|0|0|2.85503|0|0|0|0|75.0638|20.8164|22.2937|33.9867|
|Amborella_trichopoda_AmTr_v1.0_scaffold01954.1|103.62|184.317|76.3196|108.888|0|0|0|0|205.918|162.202|72.4871|245.831|

### `GENUS_SPECIES_tpm.tsv`
|target_id|SRR5293276|SRR5293273|SRR5293269|SRR5293266|SRR606855|SRR606852|SRR606854|SRR606853|SRR5293262|SRR5293261|SRR9087794|SRR5293260|
|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|
|Amborella_trichopoda_AmTr_v1.0_scaffold04288.1|0|0|0|0|0|0|0|0|0|0|0|0|
|Amborella_trichopoda_AmTr_v1.0_scaffold03588.1|3.8415|0|0|0.510657|0|0|0|0|7.17768|2.12277|3.31094|4.18482|
|Amborella_trichopoda_AmTr_v1.0_scaffold01954.1|19.6831|34.2805|12.8966|18.7116|0|0|0|0|18.723|15.7614|10.337|28.7942|

