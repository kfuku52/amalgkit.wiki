## Overview
The `amalgkit curate` function processes quantified transcriptomic data from multiple samples and studies, removing specific biases and outliers while preserving the biological signal. It produces a normalized dataset that is primed for downstream analysis. It removes specific outliers using a method described in [Fukushima & Pollock (2020)](https://www.nature.com/articles/s41467-020-18090-8) and then employs [Surrogate Variable Analysis (SVA)](https://journals.plos.org/plosgenetics/article?id=10.1371/journal.pgen.0030161) to eliminate unwanted biases, ensuring the preservation of the biological signal. The function can accept the output directory from either [`amalgkit merge`](https://github.com/kfuku52/amalgkit/wiki/amalgkit-merge) or [`amalgkit cstmm`](https://github.com/kfuku52/amalgkit/wiki/amalgkit-cstmm), as well as a `metadata.tsv` from [`amalgkit metadata`](https://github.com/kfuku52/amalgkit/wiki/amalgkit-metadata) or [`amalgkit integrate`](https://github.com/kfuku52/amalgkit/wiki/amalgkit-integrate).

## AMALGKIT and `amalgkit curate` (blue) workflow
<img width="1633" alt="Screenshot 2021-07-08 at 16 48 29" src="https://user-images.githubusercontent.com/26280235/124943094-7b6e7d00-e00c-11eb-8529-ecef703156c4.png">

## Workflow of iterative outlier removal
<img width="548" alt="image" src="https://github.com/kfuku52/amalgkit/assets/19270515/d17cfcff-447f-40ad-8abc-51aecf019ff3">

## Example command
```
amalgkit curate --out_dir "./" 
``` 

## Parallel processing
The `--batch` option is utilized in several AMALGKIT functions. However, its operation in `amalgkit curate` is distinct from the rest. Rather than curating samples individually, samples are curated based on species. The integer that follows `--batch` represents the nth species, sorted alphabetically, listed in the metadata sheet.

For instance:
```
amalgkit curate --out_dir "./" --batch 3
```

This command will specifically process the third species mentioned in the `metadata.tsv` file. Similarly, `--batch 1` processes the first species, `--batch 28` the 28th, and so forth. It is designed to work seamlessly with array jobs on a computer cluster. As an illustration, a SLURM sbatch command would appear as:

```
#!/bin/bash
#SBATCH --array=1-3

amalgkit curate --out_dir "./" --batch $SLURM_ARRAY_TASK_ID
```

## Output files
The naming convention for the output plots includes the term `sva` to indicate whether surrogate variable removal was applied. An integer following the species name indicates the step within `amalgkit curate`:

`0`: Represents the original data, sourced either from `amalgkit merge` or `amalgkit cstmm`.
`1`: Data after the application of the mapping rate cutoff specified by `--mapping_rate`.
`2` and onwards: Denotes rounds of outlier removal. For instance, in the provided example, outlier removal was performed over 15 rounds, starting from `2` and ending at `16`. The final dataset is represented by `16`.

```
Arabidopsis_thaliana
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
    ├── Arabidopsis_thaliana.metadata.tsv
    ├── Arabidopsis_thaliana.tau.tsv
    ├── Arabidopsis_thaliana.tc.tsv (Expression levels. Outliers are removed. SVA is applied.)
    ├── Arabidopsis_thaliana.tissue.mean.tsv
    ├── Arabidopsis_thaliana.uncorrected.tc.tsv (Expression levels. Outliers are removed. SVA isn't applied.)
    └── Arabidopsis_thaliana.uncorrected.tissue.mean.tsv
```

### `Arabidopsis_thaliana.0.original.pdf`
<img width="591" alt="image" src="https://github.com/kfuku52/amalgkit/assets/19270515/d34ef7f9-6aeb-46ea-b976-014f116d490a">

### `Arabidopsis_thaliana.16.correlation_cutoff.sva.pdf`
<img width="591" alt="image" src="https://github.com/kfuku52/amalgkit/assets/19270515/cf423880-372c-4a17-92f5-349d862bf307">
