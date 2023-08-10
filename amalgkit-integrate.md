## Overview
The `amalgkit integrate` command detects FASTQ files in a specified directory and generates either `metadata.tsv` or `metadata_updated_for_private_fastq.tsv`, preparing local FASTQ files for later use with multiple AMALGKIT subcommands. This functionality allows you to analyze only local FASTQ files by using the command without the `--metadata` option, or you can analyze a combined set of local FASTQ files and SRA entries from NCBI by including the `--metadata` option that locates the `metadata.tsv` file from `amalgkit metadata`. Before using this command, it is advisable to refer to the [amalgkit metadata guide](https://github.com/kfuku52/amalgkit/wiki/amalgkit-metadata) for essential information and guidance.

## Example command
```
amalgkit integrate --fastq_dir /PATH/TO/FASTQ/DIRECTORY/ --out_dir "./" --metadata "./metadata/metadata.tsv"
```

## Directory structure for `--fastq_dir`
FASTQ files within the folder specified by the `--fastq_dir` option must not be stored in subdirectories. For paired-end samples, the files should be indicated with `_1` and `_2` suffixes to denote the pair. The file extension can be one of the following: `.fastq`, `.fastq.gz`, `.fq`, or `.fq.gz`. Sample names, such as `Sample1`, can vary, providing flexibility in naming conventions. Sample names should be unique across analyzed species.

```
fastq_files/
├── Sample1_1.fq.gz
├── Sample1_2.fq.gz
├── Sample2_1.fq.gz
├── Sample2_2.fq.gz
├── Sample3_1.fq.gz
├── Sample3_2.fq.gz
├── ...

```

## Filling out metadata.tsv
The resulting `metadata.tsv` file is located in the metadata folder. This table serves as a simplified version of the SRA metadata, providing a concise overview for further analysis.

scientific_name | curate_group | run | read1_path | read2_path | is_sampled | is_qualified | exclusion | lib_layout | spot_length | total_spots | total_bases | size | private_file
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
Please add in format: Genus species | Please add | MMB1| /home/amalgkit/fastq_files/MMB1_1.fq.gz | /home/amalgkit/fastq_files/MMB1_2.fq.gz | yes | yes | no | paired | 150 | 32656950 | 9797085000 | 2222523362 | yes
Please add in format: Genus species | Please add | MML1 | /home/amalgkit/fastq_files/MMB1_1.fq.gz | /home/amalgkit/fastq_files/MML1_2.fq.gz | yes | yes | no | paired | 150 | 32706861 | 9812058300 | 2221154716 | yes
Please add in format: Genus species | Please add | MMK1 | /home/amalgkit/fastq_files/MMB1_1.fq.gz | /home/amalgkit/fastq_files/MMK1_2.fq.gz | yes | yes | no | paired | 150 | 33152521 | 9945756300 | 2248867766 | yes

The columns `scientific_name` and `curate_group` in the metadata.tsv file are not automatically detected and must be filled out manually to be used with AMALGKIT later on. Specifically, the `scientific_name` column should follow a specific format: `GENUS[SPACE]SPECIES` (e.g., `Homo sapiens`). The `curate_group` column is used to indicate a defining characteristic within a single species' set of samples, such as a particular tissue, organ, or treatment type. This information is essential if you intend to use [`amalgkit curate`](https://github.com/kfuku52/amalgkit/wiki/amalgkit-curate). For detailed instructions and examples on how to complete these fields, see the [amalgkit metadata guide](https://github.com/kfuku52/amalgkit/wiki/amalgkit-metadata). Below is an example of how a filled-out `metadata.tsv` might look:

scientific_name | curate_group | run | read1_path | read2_path | is_sampled | is_qualified | exclusion | lib_layout | spot_length | total_spots | total_bases | size | private_file
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
Mus musculus | brain | MMB1 | /home/amalgkit/fastq_files/MMB_1.fq.gz | /home/amalgkit/fastq_files/MMB_2.fq.gz | yes | yes | no | paired | 150 | 32656950 | 9797085000 | 2222523362 | yes
Mus musculus | liver | MML1 | /home/amalgkit/fastq_files/MML_1.fq.gz | /home/amalgkit/fastq_files/MML_2.fq.gz | yes | yes | no | paired | 150 | 32706861 | 9812058300 | 2221154716 | yes
Mus musculus | kidney | MMK1 | /home/amalgkit/fastq_files/MMK_1.fq.gz | /home/amalgkit/fastq_files/MMK_2.fq.gz | yes | yes | no | paired | 150 | 33152521 | 9945756300 | 2248867766 | yes

