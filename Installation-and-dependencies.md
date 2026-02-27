## Installation
AMALGKIT runs on [python 3](https://www.python.org/) and uses [pip](https://pypi.org/project/pip/) for installation.
```
# Installation with pip
pip install git+https://github.com/kfuku52/amalgkit

# This should show complete options
amalgkit -h
```

## Dependency

### Installed by default
The following packages are installed together with AMALGKIT by `pip`.
* [biopython](https://biopython.org/)
* [numpy](https://github.com/numpy/numpy)
* [pandas](https://github.com/pandas-dev/pandas)
* [lxml](https://lxml.de/)

### Additional dependencies
To unlock the full functionalities of AMALGKIT subcommands, additional packages are necessary. Most (if not all) packages are available from [Bioconda](https://bioconda.github.io/), and we constantly test the compatibility of AMALGKIT with their recent releases.

#### `amalgkit config`
- Nothing

#### `amalgkit metadata`
- Nothing

#### `amalgkit integrate`
- [SeqKit](https://github.com/shenwei356/seqkit)

#### `amalgkit getfastq`
- [SeqKit](https://github.com/shenwei356/seqkit)
- [fasterq-dump](https://github.com/ncbi/sra-tools) from SRA Toolkit
- [fastp](https://github.com/OpenGene/fastp) for `--fastp yes` (default)
- [MMseqs2](https://github.com/soedinglab/MMseqs2) for `--rrna_filter yes` and/or `--contam_filter yes`
- [ete4](https://github.com/etetoolkit/ete) for taxonomy-aware contaminant filtering (`--contam_filter yes`)

#### `amalgkit quant`
- [kallisto](https://github.com/pachterlab/kallisto)

#### `amalgkit merge`
- Nothing

#### `amalgkit cstmm`
- [R](https://www.r-project.org), with libraries:
  - [edgeR](https://anaconda.org/bioconda/bioconductor-edger)
  - ggplot2

#### `amalgkit curate`
With `conda,` try `conda install bioconductor-pcamethods r-colorspace r-rcolorbrewer bioconductor-sva bioconductor-ruvseq r-mass r-nmf r-dendextend r-amap r-pvclust r-rtsne`.
- [R](https://www.r-project.org), with libraries:
  - [pcaMethods](https://anaconda.org/bioconda/bioconductor-pcamethods)
  - [colorspace](https://anaconda.org/r/r-colorspace)
  - [RColorBrewer](https://anaconda.org/r/r-rcolorbrewer)
  - [sva](https://anaconda.org/bioconda/bioconductor-sva)
  - [RUVseq](https://anaconda.org/bioconda/bioconductor-ruvseq)
  - [MASS](https://anaconda.org/r/r-mass)
  - [NMF](https://anaconda.org/r/r-nmf)
  - [dendextend](https://anaconda.org/conda-forge/r-dendextend)
  - [amap](https://anaconda.org/bioconda/amap)
  - [pvclust](https://anaconda.org/conda-forge/r-pvclust)
  - [Rtsne](https://anaconda.org/conda-forge/r-rtsne)

#### `amalgkit csca`
- [R](https://www.r-project.org), with libraries:
  - amap
  - RColorBrewer
  - colorspace
  - dendextend
  - NMF
  - MASS
  - pvclust
  - Rtsne
  - ggplot2
  - patchwork

#### `amalgkit sanity`
- Nothing
