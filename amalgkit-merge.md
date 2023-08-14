## Overview
The `amalgkit merge` command consolidates the output from [`amalgkit quant`](https://github.com/kfuku52/amalgkit/wiki/amalgkit-quant), gathering expression data from all samples listed in `metadata.tsv` into a unified file for each species. This consolidated format is essential for both [`amalgkit cstmm`](https://github.com/kfuku52/amalgkit/wiki/amalgkit-cstmm) and [`amalgkit curate`](https://github.com/kfuku52/amalgkit/wiki/amalgkit-curate).

## Example command
If the outputs of [`amalgkit quant`](https://github.com/kfuku52/amalgkit/wiki/amalgkit-quant) and [`amalgkit metadata`](https://github.com/kfuku52/amalgkit/wiki/amalgkit-metadata) are in the same working directory, you can run `amalgkit merge` with the following simple command:
``` 
amalgkit merge --out_dir "./"
```
