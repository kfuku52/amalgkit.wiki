## Overview

This tutorial illustrates how AMALGKIT creates a curated transcript abundance dataset for a minimal example of two tissues in two species.

## 0. Creating directory
In this tutorial, all AMALGKIT output files will be generated in the current directory (`amalgkit_out`).
```
mkdir ./amalgkit_out
cd ./amalgkit_out
```

## 1. `amalgkit config`
This command creates a new config directory, `config_tutorial1`, which is then renamed to `config` so AMALGKIT can automatically detect it.
```
amalgkit config --config tutorial1
mv config_tutorial1 config
```

In this tutorial, species and tissues are specified as follows.

### search_term_species.config
```
Astyanax mexicanus
Gadus morhua
```

### search_term_keyword.config
```
brain
heart
```

## 2. `amalgkit metadata`
This command downloads SRA metadata information from the NCBI database using the `config` settings.
```
amalgkit metadata
```

### Editing `metadata/metadata/metadata.tsv`

Because Gadus morhua's retina sample is not necessary, please manually edit its `is_sampled` value to `no`. AMALGKIT only analyzes the samples with `yes` in this column.

| scientific_name    | curate_group | tissue | tissue_original | genotype | sex            | age     | treatment | source_name       | is_sampled | is_qualified | exclusion | protocol | bioproject  | biosample    | experiment  | run         | sra_primary | sra_sample  | sra_study |
|--------------------|--------------|--------|-----------------|----------|----------------|---------|-----------|-------------------|------------|--------------|-----------|----------|-------------|--------------|-------------|-------------|-------------|-------------|-----------|
| Astyanax mexicanus | heart        | heart  | heart           |          |                |         |           | cardiac ventricle | yes        | yes          | no        |          | PRJNA799038 | SAMN25144068 | SRX13845027 | SRR17681728 | SRA1371526  | SRS11722145 | SRP356005 |
| Astyanax mexicanus | heart        | heart  | Heart           |          | female         | unknown |           |                   | yes        | yes          | no        |          | PRJNA285202 | SAMN03742297 | SRX1044020  | SRR2045429  | SRA270520   | SRS949454   | SRP058866 |
| Astyanax mexicanus | heart        | heart  | Heart           |          | female         | unknown |           |                   | yes        | yes          | no        |          | PRJNA285201 | SAMN03742268 | SRX1043996  | SRR2045407  | SRA270522   | SRS949437   | SRP058863 |
| Astyanax mexicanus | heart        | heart  | Heart           |          |                |         |           |                   | yes        | yes          | no        |          | PRJNA177689 | SAMN01915414 | SRX230380   | SRR695563   | SRA066394   | SRS392195   | SRP018725 |
| Astyanax mexicanus | brain        | brain  | Brain           |          | female         | unknown |           |                   | yes        | yes          | no        |          | PRJNA285202 | SAMN03742295 | SRX1044018  | SRR2045427  | SRA270520   | SRS949456   | SRP058866 |
| Astyanax mexicanus | brain        | brain  | Brain           |          | female         | unknown |           |                   | yes        | yes          | no        |          | PRJNA285201 | SAMN03742266 | SRX1043994  | SRR2045405  | SRA270522   | SRS949441   | SRP058863 |
| Astyanax mexicanus | brain        | brain  | Brain           |          |                |         |           |                   | yes        | yes          | no        |          | PRJNA177689 | SAMN01915488 | SRX230379   | SRR692924   | SRA066393   | SRS392423   | SRP018725 |
| Gadus morhua       | retina       | retina | retina          |          | not determined | missing |           |                   | ***no***     | yes          | no        |          | PRJNA421052 | SAMN10473270 | SRX5060684  | SRR8242438  | SRA814794   | SRS4076625  | SRP126129 |
| Gadus morhua       | heart        | heart  | Heart           |          | female         | unknown |           |                   | yes        | yes          | no        |          | PRJNA256972 | SAMN02944943 | SRX1044008  | SRR2045418  | SRA270521   | SRS949462   | SRP058865 |
| Gadus morhua       | brain        | brain  | Brain           |          | female         | unknown |           |                   | yes        | yes          | no        |          | PRJNA256972 | SAMN02944941 | SRX1044006  | SRR2045416  | SRA270521   | SRS949464   | SRP058865 |

## 3. `amalgkit getfastq`
```
amalgkit getfastq --thread 4
```

## 4. `amalgkit quant`

### 4.1. Reference transcriptome download
```
mkdir fasta
cd fasta
wget https://ftp.ensembl.org/pub/release-109/fasta/astyanax_mexicanus/cdna/Astyanax_mexicanus.Astyanax_mexicanus-2.0.cdna.all.fa.gz
wget 
cd ..
```


### 4.2 AMALGKIT run
```
amalgkit quant --thread 4 --build_index yes
```


## 5. `amalgkit merge`
```
amalgkit merge
```


## 6. `amalgkit cstmm`
```
amalgkit cstmm --orthogroup_table ./ortholog_table/N0.tsv
```


## 7. `amalgkit curate`
```
amalgkit curate
```


## 8. `amalgkit csca`
```
amalgkit csca --orthogroup_table ./ortholog_table/N0.tsv
```


