# Tutorial 1: Yeast Cross-Species Analysis

## Overview

This tutorial demonstrates a complete AMALGKIT pipeline using two yeast species (*Saccharomyces cerevisiae* and *Schizosaccharomyces pombe*) with two conditions each (wild-type vs mutant). The bundled yeast dataset makes this tutorial quick to run (~30-60 min depending on download speed).

**What you'll learn:**
- How to use `amalgkit dataset` to extract test data
- Complete pipeline from metadata retrieval to cross-species analysis
- How to interpret key output files

## Prerequisites

- AMALGKIT installed (`pip install git+https://github.com/kfuku52/amalgkit`)
- SRA Toolkit (prefetch, parallel-fastq-dump)
- fastp
- kallisto
- R with packages: edgeR, ggplot2, patchwork, pcaMethods

## 0. Setup: Create working directory

```bash
mkdir ./amalgkit_tutorial
cd ./amalgkit_tutorial
```

## 1. `amalgkit dataset`: Extract test data

Extract the bundled yeast dataset containing BUSCO-gene-only FASTAs, pre-computed BUSCO results, and optimized config files.

```bash
amalgkit dataset --name yeast --out_dir ./
```

**Output:**
```
fasta/
├── Saccharomyces_cerevisiae.fa.gz   # BUSCO genes only (~1.2 MB)
└── Schizosaccharomyces_pombe.fa.gz  # BUSCO genes only (~1.2 MB)
busco/
├── Saccharomyces_cerevisiae.tsv     # BUSCO full_table (ascomycota_odb12)
└── Schizosaccharomyces_pombe.tsv
config/
├── control_term.config
├── exclude_keyword.config
└── group_attribute.config
```

## 2. `amalgkit config`: Create base config

```bash
amalgkit config --out_dir ./ --config base --overwrite yes

# Replace with yeast-optimized config files
cp ./config/*.config ./config_base/
```

## 3. `amalgkit metadata`: Retrieve SRA metadata

This retrieves metadata for two yeast RNA-seq studies:
- **ERP109456**: *S. cerevisiae* WT vs IRE1-delta (8 samples)
- **SRP565465**: *S. pombe* WT vs H2BK119R (6 samples)

```bash
amalgkit metadata \
    --out_dir ./ \
    --entrez_email your@email.com \
    --search_string '("ERP109456"[Accession] AND "Saccharomyces cerevisiae"[Organism]) OR ("SRP565465"[Accession] AND "Schizosaccharomyces pombe"[Organism])'
```

**Output:** `metadata/metadata.tsv` containing 14 SRA runs.

### Post-processing: Fix sample_group for yeast

Yeast SRA records often have uninformative tissue fields. We use genotype to distinguish conditions:

```bash
# Create fix_sample_group.py
cat << 'EOF' > fix_sample_group.py
#!/usr/bin/env python
import sys
import pandas as pd

path = sys.argv[1]
df = pd.read_csv(path, sep='\t')

def is_empty(series):
    return series.isna() | (series.astype(str).str.strip().isin(['', 'nan']))

# Use genotype as sample_group
if 'genotype' in df.columns:
    fill = df['genotype'].copy()
    cleaned = fill.astype(str).str.lower().str.strip()
    cleaned = cleaned.str.replace(r'[\s.(),/]+', '_', regex=True)
    cleaned = cleaned.str.replace(r'_+', '_', regex=True)
    cleaned = cleaned.str.replace(r'^_|_$', '', regex=True)
    df['sample_group'] = cleaned.values
    print(f'sample_group values: {list(df["sample_group"].unique())}')

df.to_csv(path, sep='\t', index=False)
EOF

python fix_sample_group.py metadata/metadata.tsv
```

**Expected output:** `sample_group values: ['h2bk119r', 'wt', 'ire1-delta', 'wild_type_genotype']`

## 4. `amalgkit select`: Select samples

```bash
amalgkit select \
    --out_dir ./ \
    --config_dir ./config_base \
    --min_nspots 100000 \
    --max_sample 2
```

This selects up to 2 samples per condition per species, resulting in 8 sampled runs.

**Output:** Updated `metadata/metadata.tsv` with `is_sampled` column.

## 5. `amalgkit getfastq`: Download FASTQ files

```bash
amalgkit getfastq \
    --out_dir ./ \
    --max_bp 70000000 \
    --threads 2
```

**Note:** `--max_bp 70000000` limits total download to ~70 MB across all 14 runs (~5 MB per run). This is sufficient for testing but use larger values for real analyses.

**Output:** `getfastq/<SRR_ID>/<SRR_ID>_1.fastp.fastq.gz` (and `_2` for paired-end)

## 6. `amalgkit quant`: Quantify transcript abundance

```bash
amalgkit quant \
    --out_dir ./ \
    --build_index yes \
    --clean_fastq no \
    --threads 2
```

**Output:**
- `index/` - kallisto indices for each species
- `quant/<SRR_ID>/abundance.tsv` - per-sample abundance estimates

## 7. `amalgkit merge`: Merge abundance tables

```bash
amalgkit merge --out_dir ./
```

**Output:** `merge/<Species>/<Species>_tpm.tsv` - merged TPM matrix per species

## 8. `amalgkit cstmm`: Cross-species TMM normalization

Using the pre-computed BUSCO results for single-copy ortholog detection:

```bash
amalgkit cstmm \
    --out_dir ./ \
    --dir_busco ./busco
```

**Output:**
- `cstmm/cstmm_multispecies_busco_table.tsv` - merged BUSCO orthologs
- `cstmm/<Species>/<Species>_cstmm_counts.tsv` - TMM-normalized counts
- `cstmm/cstmm_exclusion.pdf` - sample exclusion summary

**Key result:** 1,958 single-copy orthologs detected across both species.

## 9. `amalgkit curate`: Curate expression data

For this small test dataset, we skip batch effect removal:

```bash
amalgkit curate \
    --out_dir ./ \
    --batch_effect_alg no \
    --skip_curation yes
```

**Output:** `curate/<Species>/tables/`
- `<Species>.uncorrected.tc.tsv` - log2(FPKM+1) transformed expression
- `<Species>.uncorrected.sample_group.mean.tsv` - sample group means
- `<Species>.metadata.tsv` - per-species metadata

## 10. `amalgkit csca`: Cross-species correlation analysis

```bash
amalgkit csca \
    --out_dir ./ \
    --dir_busco ./busco \
    --batch_effect_alg no
```

### Key Output Files

| File | Description |
|------|-------------|
| `csca/csca_unaveraged_pca_PC12.uncorrected.pdf` | PCA plot (PC1 vs PC2) showing sample clustering |
| `csca/csca_SVA_heatmap.pdf` | Heatmap of ortholog expression across species |
| `csca/csca_SVA_dendrogram.pdf` | Hierarchical clustering dendrogram |
| `csca/csca_averaged_summary.pdf` | Dimensionality reduction summary (PCA, t-SNE) |
| `csca/csca_sample_number_heatmap.pdf` | Sample counts per species per condition |
| `csca/csca_ortholog_averaged.corrected.tsv` | Averaged ortholog expression matrix |

### Example: PCA Plot

The PCA plot (`csca_unaveraged_pca_PC12.uncorrected.pdf`) shows how samples cluster:
- Samples from the same species cluster together (PC1 separates species)
- Within each species, conditions (WT vs mutant) may show separation on PC2

### Example: Sample Number Heatmap

The sample number heatmap (`csca_sample_number_heatmap.pdf`) shows:

| | h2bk119r | wt | ire1-delta | wild_type_genotype |
|---|---|---|---|---|
| S. cerevisiae | 0 | 0 | 2 | 2 |
| S. pombe | 2 | 2 | 0 | 0 |

## Summary

The complete pipeline creates this directory structure:

```
amalgkit_tutorial/
├── fasta/           # Reference transcriptomes (BUSCO genes)
├── busco/           # BUSCO full_table results
├── config/          # Yeast-optimized config
├── config_base/     # Base config (overwritten with yeast config)
├── metadata/        # SRA metadata
├── getfastq/        # Downloaded FASTQ files
├── index/           # kallisto indices
├── quant/           # Per-sample quantification
├── merge/           # Merged abundance tables
├── cstmm/           # Cross-species TMM normalized data
├── curate/          # Curated expression data
└── csca/            # Cross-species correlation analysis outputs
```

## Next Steps

- For real analyses, use full transcriptomes (not BUSCO-only)
- Run BUSCO on your reference transcriptomes: `busco -m transcriptome -l <lineage>`
- Enable batch effect removal: `--batch_effect_alg sva`
- Increase `--max_bp` for full sequence data

## See Also

- [amalgkit dataset](amalgkit-dataset) - Extracting bundled datasets
- [amalgkit cstmm](amalgkit-cstmm) - Cross-species TMM normalization
- [amalgkit curate](amalgkit-curate) - Batch effect removal
- [amalgkit csca](amalgkit-csca) - Cross-species correlation analysis
