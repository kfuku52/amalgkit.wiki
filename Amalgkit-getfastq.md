--WORK IN PROGRESS--

## Overview

`amalgkit getfastq` is intended to do two things: Retrieving SRA data and quality improvement of that data via adapter trimming programs such as [fastp](https://github.com/OpenGene/fastp). 

## Quick Start
Minimum options to download a specific sample from the SRA are just the sample ID and an email adress:

`amalgkit getfastq -e example@email.com --id SRR1772146`

By default, amalgkit will run `fastp` immediately after download, this can be controlled by the `--fastp` option:

`amalgkit getfastq -e example@email.com --id SRR1772146 --fastp no`

`fastp` is run with default options, but additional options can be added with `--fastp_options`:

`amalgkit getfastq -e example@email.com --id SRR1772146 --fastp_options "--cut_front --cut_tail"`
