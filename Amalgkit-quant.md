--WORK IN PROGRESS--
## Overview
`Amalgkit quant` will run `kallisto` to quantify transcriptome data downloaded from the SRA. An index based on a transcriptome or genome assembly is required for this. When supplying an ID, amalgkit will look for a matching foldername in the working directory and check, if there are any fastq files inside. `Amalgkit` will automatically identify single-end or paired-end reads and run `kallisto` accordingly.


## Quick start
`amalgkit quant --work_dir ./ --id SRR1772146 --ref ./Index/Brassica_rapa.idx`

## Index building
`amalgkit quant --index ./Index/Brassica_rapa --ref Brassica_rapa_genome_or_transcriptome.fasta`

## Batch mode
`amalgkit quant --work_dir ./ --metadata metadata.tsv --ref ./Index/Brassica_rapa.idx --batch 1`

This will process the first entry in the metadata.tsv file. This is intended for array jobs on computing clusters.
