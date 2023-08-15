## Overview
The `amalgkit curate` function processes quantified transcriptomic data from multiple samples and studies, removing specific biases and outliers while preserving the biological signal. It produces a normalized dataset that is primed for downstream analysis. It removes specific outliers using a method described in [Fukushima & Pollock (2020)](https://www.nature.com/articles/s41467-020-18090-8) and then employs [Surrogate Variable Analysis (SVA)](https://journals.plos.org/plosgenetics/article?id=10.1371/journal.pgen.0030161) to eliminate unwanted biases, ensuring the preservation of the biological signal. The function can accept the output directory from either [`amalgkit merge`](https://github.com/kfuku52/amalgkit/wiki/amalgkit-merge) or [`amalgkit cstmm`](https://github.com/kfuku52/amalgkit/wiki/amalgkit-cstmm).


A couple of input files have to be prepared:
- quantified expression data (TPM, FPKM, or raw counts + gene lengths in seperate files)
- metadata as supplied by `amalkgit metadata` or `amalgkit integrate`

Broad overview of `amalgkit` and `amalgkit curate` (blue) workflow and example dataset:
<img width="1633" alt="Screenshot 2021-07-08 at 16 48 29" src="https://user-images.githubusercontent.com/26280235/124943094-7b6e7d00-e00c-11eb-8529-ecef703156c4.png">


## Usage
   ```
amalgkit curate --out_dir /PATH/TO/WORKING/DIR/ --metadata /PATH/TO/metadata.tsv --input_dir /PATH/TO/EXPRESSION/DATA/DIR/ --norm log2p1-fpkm 
``` 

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
All files need to be sorted and named by species. I.e. all _Mus musculus_ samples should be in `Mus_musculus.tsv`.
If you ran `amalgkit merge`, this should be automatically generated from `amalgkit quant` output.

### Metadata
The metadata put out by `amalgkit metadata` or `amalgkit integrate` is already in the correct format, but some curation may be still required.

The main adjustment is unification of the `curate_group` and `scientific_name` column. In the example below, `curate_group_original` contains the values originally put out by `amalgkit metadata`. These can contain typos, variants or more specific description of a given tissue and should be unified into the same value in the `tissue` column. For example "Leaf" and "young leaves" should both have the value "leaf" in the tissue column, if they are meant to be in the same group for normalization. In the same way "Roots" and "roots" should have a single value, like "root" or "roots". These values should be the same that are given in the `--tissues` option of `amalgkit curate`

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

## individual species and parallel processing with --batch on computer clusters

--batch is used in multiple amalgkit modules, but works slightly different in `amalgkit curate` than everywhere else. Since samples aren't curated one-by-one, but species-wise, the integer number following `--batch` indicates the nth species (by alphabet) in the metadata sheet.

amalgkit curate --norm log2p1-fpkm --batch 3

will process only the third species in the metadata.tsv --batch 1 the first, --batch 28 the 28th and so on.

This is intended to be used in combination with an array job on a computer cluster. For example, a SLURM sbatch command could look like this:

#!/bin/bash
#SBATCH --array=1-3

amalgkit curate --out_dir /PATH/TO/WORKING/DIR/ --metadata /PATH/TO/metadata.tsv --input_dir /PATH/TO/EXPRESSION/DATA/DIR/--norm log2p1-fpkm 
 --batch $SLURM_ARRAY_TASK_ID

