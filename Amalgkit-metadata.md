-- WORK IN PROGRESS -- 

## Overview
`amalgkit metadata` scours the Sequence Read Archive to retrieve Biosample metadata based on query information saved in a series of config files. The output is a .tsv file, in which each row contains metadata for a single Biosample, such as species, tissue, treatment Biosample ID, etc. 
This gives an overview of what data is available for a given query, as well as provides the necessary info required for data retrieval and downstream analysis. Other `amalgkit` subfunctions rely on `amalgkit metadata` output.

## Quick start
Provided the config files are prepared, usage of `amalgkit metadata` is fairly simple:

`amalgkit metadata -c PATH/TO/CONFIG/FOLDER -e example@email.com --work_dir ./`


## Configs
Amalgkit comes with predefined config files found [here](https://github.com/kfuku52/amalgkit/tree/master/config) https://github.com/kfuku52/amalgkit/tree/master/config and will be expanded from vertebrae. These config files can be edited to tailor the search to your interests. The most important file to edit for this are all files with the prefix "search_term_", such as `search_term_species.config`. As the name suggests, these contain the relevant keywords for the query. 

- `search_term_species.config`: Defines species to be included in the search
- `search_term_tissue.config`: Defines tissues to be included in the search
- `search_term_exclusion.config`: Defines Biosample IDs to be specifically excluded from the search
- `search_term_Other.config`: Other search terms (such as instruments/sequencing techniques, etc.)

### Example config file (search_term_tissue.config)

    # case-insensitive
    # regular expressions not allowed

    "brain"
    "liver"
    "kidney"
    "testis"
    "testes"
    "heart"
    "cerebellum"

### Example config file (search_term_other.config)
    # case-insensitive
    # regular expressions not allowed
    # Compatible with Entrez"s search field description
    # https://www.ncbi.nlm.nih.gov/books/NBK49540/
    # (Search Field)[TAB](Value)

    "Properties"    "platform illumina"

    "Filter"        "type rnaseq"
    "Filter"        "sra biosample"



## How to write own configs