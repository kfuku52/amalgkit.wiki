## Overview
`cstmm` can be run after `quant`(plus`merge`) and before `curate` to apply cross-species [TMM-normalization](https://genomebiology.biomedcentral.com/articles/10.1186/gb-2010-11-3-r25#:~:text=TMM%20normalization%20is%20a%20simple,statistical%20methods%20for%20DE%20analysis.) to the expression set from single-copy orthogroup information. 

## Requirements
- `amalgkit quant` output, with all samples gathered in a single file per species (this format can be easily satisfied by running `amalgkit merge`.
- single copy orthogroup information from orthofinder.

## Usage

`amalgkit cstmm --ortho /PATH/TO/ORTHOFINDER/ORTHOGROUP/single_copy_orthogroup.tsv --metadata /PATH/TO/metadata.tsv --out_dir /WORKING/DIRECTORY/ --count /PATH/TO/MERGE/OUTPUT/ ` 
