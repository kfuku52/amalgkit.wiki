## Overview
`amalgkit integrate` generates a `metadata.tsv` from local `fastq`files compatible with all other `amalgkit` modules, including `amalgkit metadata` for combining local and SRA samples. 

## Usage

```
amalgkit integrate --fastq_dir /PATH/TO/FASTQ/DIRECTORY/ --out_dir /WORKING/DIRECTORY/ --metadata /PATH/TO/metadata.tsv
```

See [amalgkit metadata](https://github.com/kfuku52/amalgkit/wiki/Amalgkit-metadata#integrating-local-fastq-files-into-amalgkit-metadata-output) for more information. 