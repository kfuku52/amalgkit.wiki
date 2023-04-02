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

## 3. `amalgkit getfastq`


## 4. `amalgkit quant`


## 5. `amalgkit merge`


## 6. `amalgkit cstmm`


## 7. `amalgkit curate`


## 8. `amalgkit csca`


