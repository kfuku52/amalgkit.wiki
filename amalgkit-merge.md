## Overview
`amalgkit merge` takes the output from `amalgkit quant` and gathers the expression from all samples in the `metadata.tsv` into a single file per species. This format is required for `amalgkit csca`, `amalgkit quant` and `amalgkit curate`. 

## Usage
If `amalgkit quant` and `amalgkit metadata` outputs were run in the same working directory, `merge` can be run simply like this:
``` 
amalgkit merge
```

Otherwise, path to `metadata.tsv` can be specified with `--metadata`.

```
amalgkit merge --out_dir /path/to/working/directory/ --metadata /path/to/metadata.tsv
```