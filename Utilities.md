## amalgkit merge
### Overview
`amalgkit merge` takes the output from `amalgkit quant` and gathers the expression from all samples in the `metadata.tsv` into a single file per species. This format is required for `amalgkit csca`, `amalgkit quant` and `amalgkit curate`. 

### Usage
If `amalgkit quant` and `amalgkit metadata` outputs were run in the same working directory, `merge` can be run simply like this:
``` 
amalgkit merge
```

Otherwise, path to `metadata.tsv` can be specified with `--metadata`.

```
amalgkit merge --out_dir /path/to/working/directory/ --metadata /path/to/metadata.tsv
```

## amalgkit integrate
### Overview
`amalgkit integrate` generates a `metadata.tsv` from local `fastq`files compatible with all other `amalgkit` modules, including `amalgkit metadata` for combining local and SRA samples. 
### Usage

```
amalgkit integrate --fastq_dir /PATH/TO/FASTQ/DIRECTORY/ --out_dir /WORKING/DIRECTORY/ --metadata /PATH/TO/metadata.tsv
```

See [amalgkit metadata](https://github.com/kfuku52/amalgkit/wiki/Amalgkit-metadata#integrating-local-fastq-files-into-amalgkit-metadata-output) for more information. 
## amalgkit sanity
### Overview
`amalgkit sanity` scans the working directory and checks if all outputs for `quant` and `getfastq` are present for all samples in the `metadata.tsv`, as well as the index files required for quantification. Should, for example a sample from `amalgkit quant` be missing an expression file, `sanity` will report so to the user. 
This is especially useful when processing a large number of samples, where manually inspecting all outputs is impractical.
### Usage
This will run the checks for presence of index files, `quant` and `getfastq` outputs. Any of the arguments can be ommited, if those checks are not necessary.

```
amalgkit sanity --metadata /PATH/TO/metadata.tsv --out_dir /WORKING/DIRECTORY/ --index --quant --getfastq
```

Alternatively, `--all` will also run the complete set of checks:

```
amalgkit sanity --metadata /PATH/TO/metadata.tsv --out_dir /WORKING/DIRECTORY/ --all
```

The `STDOUT` will provide information about missing files and suggests a command to rerun the failed samples. 

## amalgkit cstmm
### Overview
`cstmm` can be run after `quant`(plus`merge`) and before `curate` to apply cross-species [TMM-normalization](https://genomebiology.biomedcentral.com/articles/10.1186/gb-2010-11-3-r25#:~:text=TMM%20normalization%20is%20a%20simple,statistical%20methods%20for%20DE%20analysis.) to the expression set from single-copy orthogroup information. 
### Requirements
- `amalgkit quant` output, with all samples gathered in single file per species (this format can be easily satisfied by running `amalgkit merge`.
- single copy orthogroup information from orthofinder.

### Usage

`amalgkit cstmm --ortho /PATH/TO/ORTHOFINDER/ORTHOGROUP/single_copy_orthogroup.tsv --metadata /PATH/TO/metadata.tsv --out_dir /WORKING/DIRECTORY/ --count /PATH/TO/MERGE/OUTPUT/ ` 
