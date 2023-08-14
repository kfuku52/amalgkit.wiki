## Overview

The `amalgkit getfastq` command serves two primary purposes:

1. Retrieving SRA data and extracting FASTQ files.
2. Quality control of FASTQ files using [`fastp`](https://github.com/OpenGene/fastp).

To operate, `amalgkit getfastq` requires a metadata table (`--metadata`) produced from one or more of the following commands: [`amalgkit metadata`](https://github.com/kfuku52/amalgkit/wiki/amalgkit-metadata), [`amalgkit integrate`](https://github.com/kfuku52/amalgkit/wiki/amalgkit-integrate), or [`amalgkit select`](https://github.com/kfuku52/amalgkit/wiki/amalgkit-select). Alternatively, you can input a specific BioProject, BioSample, or SRA ID directly using `--id`, which will generate the corresponding RNA-seq fastq files.

The resulting fastq files are suitable for tasks like expression level quantification with [`amalgkit quant`](https://github.com/kfuku52/amalgkit/wiki/amalgkit-quant) or for transcriptome assembly using tools such as [`Trinity`](https://github.com/trinityrnaseq/trinityrnaseq). 

## Features

### Two-step FASTQ extraction
With `amalgkit getfastq`, when a target FASTQ size is set using `--max_bp`, a unique two-step extraction process is initiated:

1. **First-round extraction:** During this phase, AMALGKIT attempts to extract a FASTQ file that exactly matches the target size specified.
2. **Second-round compensatory extraction:** Since there are inherent losses during the processing by [fastq-dump](https://github.com/ncbi/sra-tools) and [fastp](https://github.com/OpenGene/fastp), AMALGKIT factors in this loss. It then initiates a second round of extraction to supplement the FASTQ reads. This ensures the cumulative data size closely aligns with the target size.

This two-fold approach ensures precision while maximizing data utility. This feature is available only for data derived from the SRA and not for private FASTQ files.


## Quick Start
Minimum options to download samples from the SRA are just a metadata.tsv from either `amalgkit metadata` and/or `amalgkit integrate` and an email adress:

`amalgkit getfastq -e example@email.com --metadata /PATH/TO/metadata.tsv`

If there already is a `/metadata/metadata.tsv` in the same working directory you are running `amalgkit getfastq` in (which is the standard output of `amalgkit metadata` and `amalgkit integrate`), `amalgkit` will recognise that automatically and you do not need to specify `--metadata`.

This will go through the whole metadata.tsv and process each sample one by one. If you have access to a computer cluster, have a look at this chapter.
## Download options
### cloud options
Recently, the SRA made the option for retrieving fastq files from different cloud services available. `amalgkit` uses `wget` to retrieve a list of samples taking from the metadata.tsv. This is the faster and preferred download option. Currently, there are three cloud storage services to retrieve samples from: Amazon (AWS), Google (GCP) and NCBI itself.
Availability of samples from these can vary for each sample. Also, AWS and GCP may be restricted by location.
By default, `amalgkit getfastq` will try to download a sample from one of these three clouds. If this sample is not available from this cloud, `amalgkit` will try a different cloud. Should all three downloads fail, `amalgkit` will then use `parallel fastq dump`, which is the legacy way of retrieving samples from the SRA. 
By default, `amalgkit` will try all three services until one succeed. If you do not want to use one or more of these, you can turn them on/off individually with `--aws yes|no`, `--ncbi yes|no`, and/or `--gcp yes|no`

Since the download is done via `wget`, you do not need an Amazon AWS or Google GCP account!

### parallel fastq dump
Should download from all three cloud services fail, or all three were turned off by optional arguments, `amalgkit` will use [parallel fastq dump](https://github.com/rvalieris/parallel-fastq-dump), which is a parallelized version of the inhouse NCBI `fastq-dump`. This makes use of multiple threads, which can be adjusted by `--threads THREAD_NUM`.

## fastp
By default, amalgkit will run [fastp](https://github.com/OpenGene/fastp) immediately after download, this can be controlled by the `--fastp` option:

`amalgkit getfastq -e example@email.com --metadata /PATH/TO/metadata.tsv --fastp no`

`fastp` is run with default options, but additional options can be added with `--fastp_options`:

`amalgkit getfastq -e example@email.com --metadata /PATH/TO/metadata.tsv --fastp_options "--cut_front --cut_tail"`

## usage with local fastq files
If you want to use local fastq files not found on the SRA together with `amalgkit`, you should use `amalgkit integrate` first to obtain a `metadata.tsv` sheet containing all relevant information for `amalgkit`. [(See here)](https://github.com/kfuku52/amalgkit/wiki/Amalgkit-metadata#integrating-local-fastq-files-into-amalgkit-metadata-output)

While `amalgkit getfastq` is mainly for data retrieval, we highly recommend using `amalgkit getfastq` even if you only using local fastq files. `amalgkit getfastq` will still run fastp to trim adapter sequences and low quality reads. 

The command is identical to the one including downloads, except an email adress is not necessary:
`amalgkit getfastq --metadata /PATH/TO/metadata.tsv`

If you are using a mixed SRA and local fastq metadata.tsv, you will need the email again. `amalgkit` will download and process SRA samples, and local fastq files will just be processed with fastp.

## individual sample acquisition and parallel processing with --batch

`--batch` is used in multiple `amalgkit` modules and works fairly straight forward: The argument takes integer numbers, where the number indicates the `nth` row of the metadata.tsv.
So 

```amalgkit getfastq --metadata /PATH/TO/metadata.tsv --batch 3```

will process the third sample in the metadata.tsv `--batch 1` the first, `--batch 28` the 28th and so on.

This is intended to be used in combination with an array job on a computer cluster. For example, a `SLURM` `sbatch` command could look like this:

```
#!/bin/bash
#SBATCH --cpus-per-task=2
#SBATCH --array=1-3

amalgkit getfastq -e abc@abc.com --threads $SLURM_CPUS_PER_TASK -w /home/amalgkit/ --metadata PATH/TO/metadata.tsv --batch $SLURM_ARRAY_TASK_ID
```

## Tips for transcriptome assembly
When it comes to assembly, including more RNA-seq libraries generally yields more transcripts. However, handling an excessive amount of data can be computationally demanding. To address this, `amalgkit getfastq` offers an automatic subsampling feature for RNA-seq reads from various libraries. The volume of data necessary, denoted by the --max_bp parameter, can vary based on several factors, including the specific assembly program in use. For a deeper dive into this topic, you can refer to [this paper](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0146062).