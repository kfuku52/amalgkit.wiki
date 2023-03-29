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
* [nltk](https://www.nltk.org/)
* [obonet](https://pypi.org/project/obonet/)

### Additional dependencies
To unlock the full functionalities of AMALGKIT subcommands, additional packages are necessary. All packages are available from [Bioconda](https://bioconda.github.io/), and we constantly test the compatibility of AMALGKIT with their recent releases.

#### amalgkit getfastq
* [parallel-fastq-dump](https://github.com/rvalieris/parallel-fastq-dump) for `--pfd yes` (default)
* [fastp](https://github.com/OpenGene/fastp) for `--fastp yes` (default)

#### amalgkit quant
- [kallisto](https://github.com/pachterlab/kallisto)

#### amalgkit curate
- [R](https://www.r-project.org), with various libraries:
   - [pcamethods](https://anaconda.org/bioconda/bioconductor-pcamethods)
   - [colorspace](https://anaconda.org/r/r-colorspace)
   - [RColorBrewer](https://anaconda.org/r/r-rcolorbrewer)
   - [sva](https://anaconda.org/bioconda/bioconductor-sva)
   - [MASS](https://anaconda.org/r/r-mass)
   - [NMF](https://anaconda.org/r/r-nmf)
   - [dendextend](https://anaconda.org/conda-forge/r-dendextend)
   - [amap](https://anaconda.org/bioconda/amap)
   - [pvclust](https://anaconda.org/conda-forge/r-pvclust)
   - [Rtsne](https://anaconda.org/conda-forge/r-rtsne)
