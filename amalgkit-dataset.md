# amalgkit dataset

## Overview

`amalgkit dataset` extracts bundled test datasets for quick testing and demonstration of AMALGKIT's functionality. These datasets include pre-processed reference transcriptomes (BUSCO genes only), BUSCO analysis results, and optimized configuration files.

## Usage

```bash
# List available datasets
amalgkit dataset --list

# Extract a dataset to a directory
amalgkit dataset --name yeast --out_dir ./my_test
```

## Options

| Option | Default | Description |
|--------|---------|-------------|
| `--name` | None | Name of the dataset to extract (e.g., `yeast`) |
| `--list` | False | List available datasets and exit |
| `--out_dir` | `./` | Output directory for extracted files |
| `--overwrite` | `no` | Allow overwriting existing files |

## Available Datasets

### yeast

Two yeast species for quick pipeline testing (~3 MB total):

- **Species**: *Saccharomyces cerevisiae*, *Schizosaccharomyces pombe*
- **FASTA files**: BUSCO genes only (extracted from Ensembl Fungi cDNA)
- **BUSCO results**: Pre-computed `full_table.tsv` files (ascomycota_odb12 lineage)
- **Config files**: Yeast-optimized configuration for `amalgkit select`

#### Extracted directory structure

```
out_dir/
├── fasta/
│   ├── Saccharomyces_cerevisiae.fa.gz
│   └── Schizosaccharomyces_pombe.fa.gz
├── busco/
│   ├── Saccharomyces_cerevisiae.tsv
│   └── Schizosaccharomyces_pombe.tsv
└── config/
    ├── control_term.config
    ├── exclude_keyword.config
    └── group_attribute.config
```

## Example: Quick Pipeline Test

After extracting the yeast dataset, you can run a complete pipeline test:

```bash
# 1. Extract yeast test dataset
amalgkit dataset --name yeast --out_dir ./test_run

# 2. Create base config and replace with yeast-optimized config
amalgkit config --out_dir ./test_run --config base --overwrite yes
cp ./test_run/config/*.config ./test_run/config_base/

# 3. Retrieve metadata from NCBI SRA
amalgkit metadata \
    --out_dir ./test_run \
    --entrez_email your@email.com \
    --search_string '("ERP109456"[Accession] AND "Saccharomyces cerevisiae"[Organism]) OR ("SRP565465"[Accession] AND "Schizosaccharomyces pombe"[Organism])'

# 4. Continue with select, getfastq, quant, merge, cstmm, curate, csca...
```

## Adding New Datasets

To add a new dataset:

1. Create a new directory under `amalgkit/datasets/` (e.g., `amalgkit/datasets/mammals/`)
2. Add FASTA, BUSCO, and config files
3. Update `DATASETS` dictionary in `amalgkit/dataset.py`
4. Update `package_data` in `setup.py` to include the new files

## See Also

- [Tutorial 1](Tutorial-1) - Complete pipeline walkthrough
- [amalgkit config](amalgkit-config) - Creating configuration files
- [amalgkit cstmm](amalgkit-cstmm) - Cross-species TMM normalization with BUSCO
