## Overview
After using [`amalgkit merge`](https://github.com/kfuku52/amalgkit/wiki/amalgkit-merge), you can run the optional `amalgkit cstmm` step before proceeding to [`curate`](https://github.com/kfuku52/amalgkit/wiki/amalgkit-curate). This step applies [TMM normalization](https://genomebiology.biomedcentral.com/articles/10.1186/gb-2010-11-3-r25) across species by utilizing single-copy genes. These genes can be identified by tools such as [`BUSCO`](https://gitlab.com/ezlab/busco) and [`OrthoFinder`](https://github.com/davidemms/OrthoFinder), or any other programs capable of producing orthogroup tables akin to `OrthoFinder`'s format.

<img width="742" alt="image" src="https://github.com/kfuku52/amalgkit/assets/19270515/885b8695-8433-4479-966d-fcf8a8ece491">

## Example command
```
amalgkit cstmm --out_dir "./" --ortho /PATH/TO/ORTHOFINDER/Orthogroups.tsv
``` 

## Example outputs

### `GENUS_SPECIES_cstmm_counts.tsv`
This file provides estimated read counts that have been TMM-normalized across multiple species.
|target_id|SRR5293276|SRR5293273|SRR5293269|SRR5293266|SRR606855|SRR606852|SRR606854|SRR606853|SRR5293262|SRR5293261|SRR9087794|SRR5293260|
|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|
|Amborella_trichopoda_AmTr_v1.0_scaffold04288.1|0|0|0|0|0|0|0|0|0|0|0|0|
|Amborella_trichopoda_AmTr_v1.0_scaffold03588.1|16.71225697|0|0|2.332555035|0|0|0|0|63.53605977|18.77425528|21.32903178|30.53267439|
|Amborella_trichopoda_AmTr_v1.0_scaffold01954.1|89.14098397|153.6455554|60.40623939|88.96132534|0|0|0|0|174.2946448|146.2895484|69.35051875|220.8475044|

### `GENUS_SPECIES_eff_length.tsv`
This file is a direct copy of the [`amalgkit merge`](https://github.com/kfuku52/amalgkit/wiki/amalgkit-merge) outputs.
|target_id|SRR5293276|SRR5293273|SRR5293269|SRR5293266|SRR606855|SRR606852|SRR606854|SRR606853|SRR5293262|SRR5293261|SRR9087794|SRR5293260|
|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|
|Amborella_trichopoda_AmTr_v1.0_scaffold04288.1|62.7904|64.9115|64.4135|64.8845|27.8721|27.8721|27.8721|27.8721|65.2098|51.4336|61.4917|70.9078|
|Amborella_trichopoda_AmTr_v1.0_scaffold03588.1|437.932|441.25|441.095|439.537|422|422|422|422|348.469|363.874|434.085|350.633|
|Amborella_trichopoda_AmTr_v1.0_scaffold01954.1|455.888|459.239|459.028|457.492|440|440|440|440|366.469|381.865|452.073|368.598|
