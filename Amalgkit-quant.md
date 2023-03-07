## Overview
`amalgkit quant` internally runs [kallisto](https://github.com/pachterlab/kallisto) to quantify transcript abundance with fastq files prepared by `amalgkit getfastq`. A kallisto index file for the reference transcriptome is necessary. AMALGKIT automatically detects and handles single-end or paired-end reads and runs `kallisto` accordingly.

## Quick start

Assuming you already have a folder containing the necessary index files for quantification:
```
amalgkit quant --out_dir /PATH/TO/WORKING/DIRECTORY/ --metadata /PATH/TO/metadata.tsv --index_dir PATH/TO/INDEX/DIR/
```

Assuming you need `amalgkit` to create index files from cds sequences (fasta format):
```
amalgkit quant --out_dir /PATH/TO/WORKING/DIRECTORY/ --metadata /PATH/TO/metadata.tsv --fasta_dir PATH/TO/CDS.FASTA/DIR/ --build_index yes
```

## Quantification from index files

`kallisto` uses index files for quantification. These are generated from cds sequences in fasta format on a per-species basis. For example, if you have a sample in your `metadata.tsv`, that is designated with the `scientific_name` _Mus musculus_, `amalgkit` will look for a file with the prefix `Mus_musculus` in the indicated `index` folder. The index file extension can be variable, but for convention's sake, index files created by `amalgkit` will have the `.idx` extension.

If there already is an `index` folder in the working directory containing the correct index files (`./index/Mus_musculus.idx`, for example), or use `--build_index yes`, you do not need to specifiy `--index_dir`.

## Index building

If you don't already have the index files, `amalgkit` can automatically create them for you from cds sequences you provide:

```
amalgkit quant --out_dir /PATH/TO/WORKING/DIRECTORY/ --metadata /PATH/TO/metadata.tsv --fasta_dir PATH/TO/CDS.FASTA/DIR/ --build_index yes
```

Note: neither `--metadata` nor `--fasta_dir` need to be specified, if there is a `./metadata/` and `./fasta/` directory already.

cds sequences for all species in the `metadata.tsv` should be in the same directory and in `fasta` format. The file names must match the entries in the `scientific_name` column of the `metadata.tsv`. I.e. if there is a _Mus musculus_ sample in the metadata, the should be a `Mus_musculus.fasta` (`.fa` is also allowed) in the indicated directory. 
In this case, when `--build_index` is set to `yes`, `amalgkit` will first try to find an index file starting with `Mus_musculus` and if that is not found, it will make a `Mus_musculus.idx` file in the `./index/` folder from `Mus_musculus.fa`. So for multiple samples of the same species, only one index will be built.
This also works with `--batch` (see below)

## individual sample quantification and parallel processing with --batch

`--batch` is used in multiple `amalgkit` modules and works fairly straight forward: The argument takes integer numbers, where the number indicates the `nth` row of the metadata.tsv.
So 

```
amalgkit quant --out_dir /PATH/TO/WORKING/DIRECTORY/ --metadata /PATH/TO/metadata.tsv --index_dir PATH/TO/INDEX/DIR/ --batch 3
```

will process the third sample in the metadata.tsv `--batch 1` the first, `--batch 28` the 28th and so on.

This is intended to be used in combination with an array job on a computer cluster. For example, a `SLURM` `sbatch` command could look like this:

```
#!/bin/bash
#SBATCH --cpus-per-task=2
#SBATCH --array=1-3

amalgkit quant --threads $SLURM_CPUS_PER_TASK -w /home/amalgkit/ --index_dir PATH/TO/INDEX/DIR --metadata PATH/TO/metadata.tsv --batch $SLURM_ARRAY_TASK_ID
```

## Output
* **SRR8819967_abundance.h5**: bootstrap results in `h5dump` format
* **SRR8819967_run_info.json**: contains run info
* **SRR8819967_abundance.tsv**: contains target_id, lentgh, eff_length, est_counts and tpm in human readable .tsv