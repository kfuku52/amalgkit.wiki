## Installation
AMALGKIT runs on [python 3](https://www.python.org/) and uses [pip](https://pypi.org/project/pip/) for installation.
```
# Installation with pip
pip install git+https://github.com/kfuku52/amalgkit

# This should show complete options
amalgkit -h
```

## Dependencies
This page lists dependencies in one consolidated matrix (package/tool-first).  
Dropped dependencies are removed from this list.

| Package / tool | Type | Used in step(s) | Required when |
| --- | --- | --- | --- |
| [numpy](https://github.com/numpy/numpy) | Python package | Core Python commands (metadata, select, integrate, getfastq, quant, merge, busco, cstmm, csca, curate, sanity, dataset, config) | Always |
| [pandas](https://github.com/pandas-dev/pandas) | Python package | Core Python commands (metadata, select, integrate, getfastq, quant, merge, busco, cstmm, csca, curate, sanity, dataset, config) | Always |
| [biopython](https://biopython.org/) | Python package | Core Python commands (metadata, select, integrate, getfastq, quant, merge, busco, cstmm, csca, curate, sanity, dataset, config) | Always |
| [ete4](https://github.com/etetoolkit/ete) | Python package | `amalgkit getfastq` (taxonomy handling for contaminant filtering and metadata lineage expansion) | Always installed with pip package; functionally needed for taxonomy-aware paths |
| [SeqKit](https://github.com/shenwei356/seqkit) | External tool | `amalgkit getfastq`, `amalgkit integrate` | Required for `getfastq`; recommended for fast/accurate FASTQ stats in `integrate` |
| [fasterq-dump](https://github.com/ncbi/sra-tools) | External tool | `amalgkit getfastq` | Required (public SRA extraction path) |
| [fastp](https://github.com/OpenGene/fastp) | External tool | `amalgkit getfastq` | Required when `--fastp yes` (default) |
| [MMseqs2](https://github.com/soedinglab/MMseqs2) | External tool | `amalgkit getfastq` | Required when `--rrna_filter yes` and/or `--contam_filter yes` |
| [kallisto](https://github.com/pachterlab/kallisto) | External tool | `amalgkit quant` | Required for `quant` |
| [busco](https://busco.ezlab.org/) | External tool | `amalgkit busco` | Required when `--tool busco` (or when auto-select picks `busco`) |
| [compleasm](https://github.com/huangnengCSU/compleasm) | External tool | `amalgkit busco` | Required when `--tool compleasm` (or when auto-select picks `compleasm`) |
| [R](https://www.r-project.org/) + `Rscript` | Runtime | `amalgkit merge`, `amalgkit cstmm`, `amalgkit csca`, `amalgkit curate` | Required for these R-backed steps |
| [ggplot2](https://ggplot2.tidyverse.org/) | R package | `amalgkit merge`, `amalgkit cstmm`, `amalgkit csca` | Required for plotting/report outputs |
| [edgeR](https://anaconda.org/bioconda/bioconductor-edger) | R package | `amalgkit cstmm` | Required for TMM normalization |
| [Rtsne](https://anaconda.org/conda-forge/r-rtsne) | R package | `amalgkit csca`, `amalgkit curate` | Required for t-SNE |
| [RUVSeq](https://anaconda.org/bioconda/bioconductor-ruvseq) | R package | `amalgkit curate` | Required when `--batch_effect_alg ruvseq` |
| [sva](https://anaconda.org/bioconda/bioconductor-sva) | R package | `amalgkit curate` | Required when `--batch_effect_alg sva` or `combatseq` |

Commands that require no additional external tools beyond the core Python packages are: `amalgkit config`, `amalgkit metadata`, `amalgkit select`, `amalgkit dataset`, and `amalgkit sanity`.
