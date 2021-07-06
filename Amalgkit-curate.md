## Overview
`Amalgkit curate` is taking quantified transcriptomic data from multiple samples and multiple sources/bioprojects and tries to remove certain biases and outliers, while keeping the biological signal intact. Ideally, the end result will be a normalized dataset, ready for downstream analysis. It uses Surrogate Variable Removal (SVA) to accomplish this. 
A couple of input files have to be prepared:
- quantified expression data (TPM, FPKM, or raw counts + gene lengths in seperate files)
- metadata as supplied by `amalkgit metadata` or `amalgkit quant`

Broad overview of `amalgkit` and `amalgkit curate` (blue) workflow and example dataset:
<img width="1119" alt="Screenshot 2021-04-15 at 12 13 56" src="https://user-images.githubusercontent.com/26280235/114856505-7ae89080-9de7-11eb-887f-198ed1c3b809.png">


## Usage
    `amalgkit curate --work_dir ./ --infile ./Arabidopsis_thaliana_raw_counts.tsv --eff_len_file ./Arabidopsis_thaliana_eff_length.tsv --metafile ./metadata.tsv --norm fpkm --tissues "leaf flower root"` 

## Input files

### Expression Data
Formatting of the input files and curating of the metadata file is crucial for `amalgkit curate` to work. Expression data should follow this 
general format:

  | SAMPLE-ID-1 | SAMPLE-ID-2 | SAMPLE-ID-3 | SAMPLE-ID-4
-- | -- | -- | -- | --
Gene 1 | 0 | 2 | 103 | 1
Gene 2 | 30 | 62 | 45 | 65
Gene 3 | 32 | 89 | 98 | 290
Gene 4 | … | … | … | …

SAMPLE-ID needs to match an entry in the `run` column of the metadata sheet (usually an SRA run accession). 

In case the expression data are raw counts, an additional file containing the effective gene lengths should also be supplied. This file should follow the same format, just with gene lengths instead of raw counts. The order of columns and rows don't need to be identical, but any gene of any sample should have a pendant in the raw count file as well as the gene length file.

### Metadata
The metadata put out by `amalgkit metadata` or `amalgkit quant` is already in the correct format, but some curation may be still required.

The main adjustment is unification of the `tissue` and `scientific_name` column. In the example below, `tissue_original` contains the values originally put out by `amalgkit metadata`. These can contain typos, variants or more specific description of a given tissue and should be unified into the same value in the `tissue` column. For example "Leaf" and "young leaves" should both have the value "leaf" in the tissue column, if they are meant to be in the same group for normalization. In the same way "Roots" and "roots" should have a single value, like "root" or "roots". These values should be the same that are given in the `--tissues` option of `amalgkit curate`

The same goes for `scientific_name`. Sometimes there are typos or subspecies in this in this column, which should be uniform if they are meant to be in the same group for analysis.

scientific_name | tissue | tissue_original | genotype | sex | age | treatment | source_name | is_sampled | is_qualified | exclusion | protocol | bioproject | biosample | experiment | run | …
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
Arabidopsis thaliana | leaf | Leaf | WT_R3 |   |   | Unwounded |   | yes |   | no |   | PRJNA692417 | SAMN17323905 | SRX9856672 | SRR13443286 | …
Arabidopsis thaliana | leaf | Leaf | WT_R2 |   |   | Unwounded |   | yes |   | no |   | PRJNA692417 | SAMN17323904 | SRX9856671 | SRR13443287 | …
Arabidopsis thaliana | leaf | young leaves |   |   | 4 weeks |   |   |yes   |   | no |   | PRJNA671591 | SAMN16535306 | SRX9352414 | SRR12886730 | …
Arabidopsis thaliana | root | Roots |  |   | seedlings |   |   |yes  |  | no |   | PRJNA638890 | SAMN15214431 | SRX8530607 | SRR11996965 | …
Arabidopsis thaliana | root | roots |   |   | Ten-day-old | Control, biological replicate 3 |  |yes |   | no |   | PRJNA628103 | SAMN14731370 | SRX8175508 | SRR11609216 | …


## Output
```
curate
├── metadata.tsv
├── plots
│   ├── Arabidopsis_thaliana.0.original.pdf
│   ├── Arabidopsis_thaliana.0.original.sva.pdf
│   ├── Arabidopsis_thaliana.1.mapping_cutoff.pdf
│   ├── Arabidopsis_thaliana.1.mapping_cutoff.sva.pdf
│   ├── Arabidopsis_thaliana.16.correlation_cutoff.pdf
│   └── Arabidopsis_thaliana.16.correlation_cutoff.sva.pdf
├── rdata
│   ├── Arabidopsis_thaliana.sva.0.RData
│   ├── Arabidopsis_thaliana.sva.1.RData
│   └── Arabidopsis_thaliana.sva.16.RData
└── tables
    ├── Arabidopsis_thaliana.0.original.sva.r2.tsv
    ├── Arabidopsis_thaliana.1.mapping_cutoff.sva.r2.tsv
    ├── Arabidopsis_thaliana.16.correlation_cutoff.sva.r2.tsv
    ├── Arabidopsis_thaliana.sra.tsv
    ├── Arabidopsis_thaliana.tau.tsv
    ├── Arabidopsis_thaliana.tc.tsv (Expression levels. Outliers are removed. SVA is applied.)
    ├── Arabidopsis_thaliana.tissue.mean.tsv
    ├── Arabidopsis_thaliana.uncorrected.tc.tsv (Expression levels. Outliers are removed. SVA isn't applied.)
    └── Arabidopsis_thaliana.uncorrected.tissue.mean.tsv
```

## Advanced options
