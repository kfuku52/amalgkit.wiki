## Overview
The command amalgkit metadata scans the [NCBI SRA database](https://www.ncbi.nlm.nih.gov/sra) to retrieve metadata based on specific query information defined by the `--search_string` option. An active Internet connection is essential for this operation. The result of this query is stored in the output file `metadata.tsv`, where each row signifies a single SRA sample and includes diverse details such as species, tissue, treatment, BioProject ID, and more. This output offers a comprehensive overview of the data available for the given query, furnishing the necessary information for both data retrieval and subsequent analyses. Other subfunctions within the AMALGKIT toolset depend on the output from `amalgkit metadata`. For guidance on the available configurations of `--search_string`, please refer to [NCBI's instruction on the Entrez search](https://www.ncbi.nlm.nih.gov/books/NBK25499/).

## Example command
```
amalgkit metadata  --out_dir "./" --entrez_email "example@email.com" --search_string 'metadata --redo no --search_string '("platform illumina"[Properties]) AND ("type rnaseq"[Filter]) AND ("Nepenthaceae"[Organism]) NOT ("DNA"[Source])'
```

## Example output (`metadata.tsv`)

## Manual curation

## Integrating private FASTQ files into `metadata.tsv`
While the `amalgkit metadata` command retrieves database metadata, you can also integrate your local FASTQ files into the metadata.tsv file. This integration allows you to process both the database and local data simultaneously within the downstream AMALGKIT subfunctions. For more details on how to accomplish this integration, please refer to the [amalgkit integrate guide](https://github.com/kfuku52/amalgkit/wiki/amalgkit-integrate).

## Automatic sample selection
If the `metadata.tsv` file contains data that you don't wish to retain, and manual removal seems too laborious, you can utilize the `amalgkit select` command to facilitate this task. This command provides a more efficient way to filter and manage the data according to your specific requirements. For detailed instructions on how to use this command, please refer to the [amalgkit select guide](https://github.com/kfuku52/amalgkit/wiki/amalgkit-select).
