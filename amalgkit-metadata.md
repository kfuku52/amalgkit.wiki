## Overview
`amalgkit metadata` scours the [NCBI SRA database](https://www.ncbi.nlm.nih.gov/sra) to retrieve metadata based on query information saved in a series of config files. The output is a .tsv file, in which each row contains metadata for a single Biosample, such as species, tissue, treatment Biosample ID, etc. This gives an overview of what data is available for a given query, as well as provides the necessary info required for data retrieval and downstream analysis. Other `amalgkit` subfunctions rely on `amalgkit metadata` output. If a network connection error occurs, simply rerun the same `amalgkit metadata` command. The program will resume the analysis using intermediate files in `--out_dir`.

## Quick start
Provided the config files are prepared, usage of `amalgkit metadata` is fairly simple:

`amalgkit metadata --config_dir PATH/TO/CONFIG/FOLDER --entrez_email example@email.com --work_dir ./`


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



## Setting up metadata config files with `amalgkit config`

`amalgkit config` will help getting you the config files you need. A typical command looks something like this:
```
amalgkit config --config test --config_name /PATH/TO/CONFIG_DIR_OF_CHOICE/
```
`--config` is either a curated and filled out set of config files (for example `test`, `plantae` or `vertebrae`) where you may want to modify certain `.config`s to tailor your query,
or it is `base`, which creates a nearly empty set of config files, just containing the formatting instructions for each file. `base` is useful if you want to create your own `.config` files from scratch. 


## Integrating local fastq files into amalgkit metadata output

If you intend to either combine SRA metadata with local `fastq` files for downstream processing with `amalgkit`, or to exclusively use local `fastq` files with `amalgkit`, you will need `amalgkit integrate`.

`amalgkit integrate` detects `fastq` files in a given directory and creates a new `metadata.tsv` file for later use with `amalgkit`. This works stand-alone, or with a previous `amalgkit metadata` run and a typical command looks like this:

```
amalgkit integrate --fastq_dir /PATH/TO/FASTQ/DIRECTORY/ --out_dir /WORKING/DIRECTORY/
```
This will create a `metadata.tsv` from all fastq files in the indicated directory. This metadata.tsv includes all columns relevant to `amalgkit` functions and contains sequence statistics, like read length, or total number of bases.

If you ran `amalgkit metadata` and got a `metadata.tsv` you would like to expand with your local `fastq` files, all you need to do is add the path to the `metadata.tsv`:
```
amalgkit integrate --fastq_dir /PATH/TO/FASTQ/DIRECTORY/ --out_dir /WORKING/DIRECTORY/ --metadata /PATH/TO/metadata.tsv
```
## local fastq file directory structure

`fastq` files inside the `fastq_dir` folder should not be in subdirectories and paired-end samples should be indicated by `_1` and `_2` suffixes for a pair, like this:

```
fastq_files/
├── Sample1_1.fq.gz
├── Sample1_2.fq.gz
├── Sample2_1.fq.gz
├── Sample2_2.fq.gz
├── Sample3_1.fq.gz
├── Sample3_2.fq.gz
├── ...

```

Aside from the `_1` or `_2` suffixes, sample names can be variable.


## Filling out amalgkit integrate generated metadata.tsv


The resulting `metadata.tsv` is in the `metadata` folder of the working directory. This table is a reformatted version of SRA metadata converted from the XML format. A variety of curation steps are applied according to `.config` settings. Data unsuitable for evolutionary gene expression analysis such as those from miRNA-seq are marked `No` in the `is_qualified` column. There are particular samples which have been intensively sequenced (e.g., livers of *Bos taurus*). Those samples can be subsampled by the `--max_sample` option and excluded data are marked `No` in the `is_sampled` column.
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:////Users/s229181/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip.htm">
<link rel=File-List
href="file:////Users/s229181/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip_filelist.xml">
</head>

<body link="#0563C1" vlink="#954F72">



scientific_name | curate_group | run | read1_path | read2_path | is_sampled | is_qualified | exclusion | lib_layout | spot_length | total_spots | total_bases | size | private_file
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
Please add in format: Genus species | Please add | MMB1| /home/amalgkit/fastq_files/MMB1_1.fq.gz | /home/amalgkit/fastq_files/MMB1_2.fq.gz | yes | yes | no | paired | 150 | 32656950 | 9797085000 | 2222523362 | yes
Please add in format: Genus species | Please add | MML1 | /home/amalgkit/fastq_files/MMB1_1.fq.gz | /home/amalgkit/fastq_files/MML1_2.fq.gz | yes | yes | no | paired | 150 | 32706861 | 9812058300 | 2221154716 | yes
Please add in format: Genus species | Please add | MMK1 | /home/amalgkit/fastq_files/MMB1_1.fq.gz | /home/amalgkit/fastq_files/MMK1_2.fq.gz | yes | yes | no | paired | 150 | 33152521 | 9945756300 | 2248867766 | yes

</body>

</html>

`scientific_name` and `curate_group` are not automatically detected and have to be filled out manually in the `.tsv` to be used with `amalgkit` later on.

The `scientific_name` column should have the format: Genus[SPACE]species

`curate_group` indicates a defining characteristic within a single species' set of samples. This is usually something like a tissue or organ, or a certain treatment. This is necessary if you intend to use `amalgkit curate`. Here is how a filled out metadata.tsv could look like:

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:////Users/s229181/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip.htm">
<link rel=File-List
href="file:////Users/s229181/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip_filelist.xml">
</head>

<body link="#0563C1" vlink="#954F72">



scientific_name | curate_group | run | read1_path | read2_path | is_sampled | is_qualified | exclusion | lib_layout | spot_length | total_spots | total_bases | size | private_file
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
Mus musculus | brain | MMB1 | /home/amalgkit/fastq_files/MMB_1.fq.gz | /home/amalgkit/fastq_files/MMB_2.fq.gz | yes | yes | no | paired | 150 | 32656950 | 9797085000 | 2222523362 | yes
Mus musculus | liver | MML1 | /home/amalgkit/fastq_files/MML_1.fq.gz | /home/amalgkit/fastq_files/MML_2.fq.gz | yes | yes | no | paired | 150 | 32706861 | 9812058300 | 2221154716 | yes
Mus musculus | kidney | MMK1 | /home/amalgkit/fastq_files/MMK_1.fq.gz | /home/amalgkit/fastq_files/MMK_2.fq.gz | yes | yes | no | paired | 150 | 33152521 | 9945756300 | 2248867766 | yes



</body>

</html>

