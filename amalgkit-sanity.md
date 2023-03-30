## Overview
`amalgkit sanity` scans the working directory and checks if all outputs for `quant` and `getfastq` are present for all samples in the `metadata.tsv`, as well as the index files required for quantification. Should, for example a sample from `amalgkit quant` be missing an expression file, `sanity` will report so to the user. 
This is especially useful when processing a large number of samples, where manually inspecting all outputs is impractical.

## Usage
This will run the checks for presence of index files, `quant` and `getfastq` outputs. Any of the arguments can be ommited, if those checks are not necessary.

```
amalgkit sanity --metadata /PATH/TO/metadata.tsv --out_dir /WORKING/DIRECTORY/ --index --quant --getfastq
```

Alternatively, `--all` will also run the complete set of checks:

```
amalgkit sanity --metadata /PATH/TO/metadata.tsv --out_dir /WORKING/DIRECTORY/ --all
```

The `STDOUT` will provide information about missing files and suggests a command to rerun the failed samples. 
