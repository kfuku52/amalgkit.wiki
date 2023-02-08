## Overview
`Amalgkit quant` will run `kallisto` to quantify transcriptome data downloaded from the SRA. An index based on a transcriptome or genome assembly is required for this. When supplying an ID, amalgkit will look for a matching foldername in the working directory and check, if there are any fastq files inside. `Amalgkit` will automatically identify single-end or paired-end reads and run `kallisto` accordingly.

## Quick start

Assuming you already have a folder containing the necessary index files for quantification:
`amalgkit quant --out_dir /PATH/TO/WORKING/DIRECTORY/ --metadata /PATH/TO/metadata.tsv --index_dir PATH/TO/INDEX/DIR/`

Assuming you need `amalgkit` to create index files from cds sequences (fasta format):
`amalgkit quant --out_dir /PATH/TO/WORKING/DIRECTORY/ --metadata /PATH/TO/metadata.tsv --fasta_dir PATH/TO/CDS.FASTA/DIR/ --build_index yes`

## Quantification from index files

`kallisto` uses index files for quantification. These are generated from cds sequences in fasta format on a per-species basis. For example, if you have a sample in your `metadata.tsv`, that is designated with the `scientific_name` _Mus musculus_, `amalgkit` will look for a file with the prefix `Mus_musculus` in the indicated `index` folder. The index file extension can be variable, but for convention's sake, index files created by `amalgkit` will have the `.idx` extension.

If there already is an `index` folder in the working directory containing the correct index files (`./index/Mus_musculus.idx`, for example), or use `--build_index yes`, you do not need to specifiy `--index_dir`.

## Index building

If you don't already have the index files, `amalgkit` can automatically create them for you from cds sequences you provide:

`amalgkit quant --out_dir /PATH/TO/WORKING/DIRECTORY/ --metadata /PATH/TO/metadata.tsv --fasta_dir PATH/TO/CDS.FASTA/DIR/ --build_index yes`

Note: neither `--metadata` nor `--fasta_dir` need to be specified, if there is a `./metadata/` and `./fasta/` directory already.

cds sequences for all species in the `metadata.tsv` should be in the same directory and in `fasta` format. The file names must match the entries in the `scientific_name` column of the `metadata.tsv`. I.e. if there is a _Mus musculus_ sample in the metadata, the should be a `Mus_musculus.fasta` (`.fa` is also allowed) in the indicated directory. 
In this case, when `--build_index` is set to `yes`, `amalgkit` will first try to find an index file starting with `Mus_musculus` and if that is not found, it will make a `Mus_musculus.idx` file in the `./index/` folder from `Mus_musculus.fa`. So for multiple samples of the same species, only one index will be built.

## Batch mode
`amalgkit quant --out_dir /PATH/TO/WORKING/DIRECTORY/ --metadata /PATH/TO/metadata.tsv --index_dir PATH/TO/INDEX/DIR/ --batch 1`

This will process the first entry in the metadata.tsv file. This is intended for array jobs on computing clusters.
