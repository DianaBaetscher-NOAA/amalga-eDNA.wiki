10 December 2021

Analyzing the 12S (Riaz) data for the Amalga eDNA samples.

## Some organization

Working on the NOAA VM accessed from my NOAA laptop:

```
ssh diana.baetscher@161.55.97.134
```

I set up the file structure, separating raw data files from the analyses on a per-project basis.

Directories:
```
rawdata
```
This includes sequencing data in unprocessed form. Subdirectories within ```rawdata``` should contain data for a given project, organized by DATE (YYYYMMDD).

```
workdir
```
Directories within ```workdir``` should be project-specific and contain all analyses for each project (e.g., amalga).


The rawdata for this project are here: ```/genetics/edna/rawdata/20211210_Amalga12S```.


## Cutadapt

DADA2 assumes that primers have been removed prior to analysis. 
Make a directory for the cutadapt-trimmed reads:

```
mkdir trimmed
```

```
# To activate this environment, use
#
#     $ conda activate cutadaptenv
#
# To deactivate an active environment, use
#
#     $ conda deactivate
```

Primer sequences
```
12S_fish_SRS_F ACTGGGATTAGATACCCC
12S_fish_MR2S_R TAGAACAGGCTCCTCTAG

# In general, for trimming paired end reads:
cutadapt -g ACTGGGATTAGATACCCC -G TAGAACAGGCTCCTCTAG -o $basename_R1_trimmed.fastq.gz -p $basename_R2_trimmed.fastq.gz ls -*_R1_001.fastq.gz *_R2_001.fastq.gz
```

Working in the ```/genetics/edna/workdir/amalga``` directory, make a list of the files that I want to trim using cutadapt and cycle over them using the above PE linked trimming.
```
# set DATA= to the directory with the rawdata files
DATA=/genetics/edna/rawdata/20211210_Amalga12S

# below, the first set of () creates an array, containing n elements of the desired trimmed and unique names
NAMELIST=$(ls ${DATA} | sed 's/e*_L001.*//' | uniq)
echo "${NAMELIST}"

# this provides the "basename" for the files, each of which has a read 1 and read 2

# Iterate over all elements in the above array
for i in ${NAMELIST}; do
   cutadapt --discard-untrimmed -g ACTGGGATTAGATACCCC -G TAGAACAGGCTCCTCTAG -o trimmed/${i}_R1.fastq.gz -p trimmed/${i}_R2.fastq.gz "$DATA/${i}_L001_R1_001.fastq.gz" "$DATA/${i}_L001_R2_001.fastq.gz";
done
```

Unzip those trimmed files for analysis in DADA2 (accessed through R).
(DADA2 expects unzipped files)

```
# unzip files using pigz (much faster than gunzip)
[diana.baetscher@akc0ss-vu-134 amalga]$ pigz -d trimmed/*.gz
```

## DADA2 analysis in R

Need to install a few dependencies first...
Using the conda cutadaptenv environment, install homebrew to then install the missing dependencies.
```
(cutadaptenv) [diana.baetscher@akc0ss-vu-134 amalga]$ brew install jpeg
```

For now, following along the default tutorial as relevant, here: https://benjjneb.github.io/dada2/tutorial.html

```
# open up a new R workspace
[diana.baetscher@akc0ss-vu-134 amalga]$ R

R version 4.1.2 (2021-11-01) -- "Bird Hippie"
Copyright (C) 2021 The R Foundation for Statistical Computing
Platform: x86_64-redhat-linux-gnu (64-bit)

R is free software and comes with ABSOLUTELY NO WARRANTY.
You are welcome to redistribute it under certain conditions.
Type 'license()' or 'licence()' for distribution details.

  Natural language support but running in an English locale

R is a collaborative project with many contributors.
Type 'contributors()' for more information and
'citation()' on how to cite R or R packages in publications.

Type 'demo()' for some demos, 'help()' for on-line help, or
'help.start()' for an HTML browser interface to help.
Type 'q()' to quit R.


# install DADA2 through bioconductor
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install("dada2", version = "3.14")
```


Okay, so John Miller, who is taking care of my Linux VM, installed libtiff-dev and libjpeg-dev. Maybe now I can get the DADA2 installation to work?

```
# installing via bioconductor, again...
The downloaded source packages are in
        ‘/tmp/RtmpCUMxAH/downloaded_packages’
Installation paths not writeable, unable to update packages
  path: /usr/lib64/R/library
  packages:

# but it appears to have worked! Hurrah!
> library(dada2)
Loading required package: Rcpp
> getwd()
[1] "/genetics/edna/workdir/amalga"
> path <- "trimmed"
> path
[1] "trimmed"
> list.files(path)
   [1] "e00001-A_S1_R1.fastq"            "e00001-A_S1_R2.fastq"
   [3] "e00001-B_S97_R1.fastq"           "e00001-B_S97_R2.fastq"
   [5] "e00001-C_S193_R1.fastq"          "e00001-C_S193_R2.fastq"
   [7] "e00002-A_S2_R1.fastq"            "e00002-A_S2_R2.fastq"
   [9] "e00002-B_S98_R1.fastq"           "e00002-B_S98_R2.fastq"
  [11] "e00002-C_S194_R1.fastq"          "e00002-C_S194_R2.fastq"
  [13] "e00003-A_S3_R1.fastq"            "e00003-A_S3_R2.fastq"
  [15] "e00003-B_S99_R1.fastq"           "e00003-B_S99_R2.fastq"
```
Now we read in the names of the fastq files, and perform some string manipulation to get matched lists of the forward and reverse fastq files.

```
# Forward and reverse fastq filenames have format: SAMPLENAME-N_SX_R1.fastq and SAMPLENAME-N_SX_R2.fastq
fnFs <- sort(list.files(path, pattern="_R1.fastq", full.names = TRUE))
fnRs <- sort(list.files(path, pattern="_R2.fastq", full.names = TRUE))
# Extract sample names, assuming filenames have format: SAMPLENAME_XXX.fastq
sample.names <- sapply(strsplit(basename(fnFs), "_"), `[`, 1)
```


## Using the Rstudio server on the Linux VM

access the Rstudio server here:
```http://161.55.97.134:8787/```

Type in username and pw associated with VM.

Save output to ```/genetics/edna/workdir/amalga/Rmd```

I have both the tidyverse and dada2 installed in R 4.1 whereas I can't seem to get the tidyverse (???) in R 4.2.

This sucks. Around and around we go.
```
ERROR: configuration failed for package ‘xml2’
* removing ‘/home/diana.baetscher/R/x86_64-pc-linux-gnu-library/4.2/xml2’
ERROR: dependency ‘openssl’ is not available for package ‘ids’
* removing ‘/home/diana.baetscher/R/x86_64-pc-linux-gnu-library/4.2/ids’
ERROR: dependency ‘openssl’ is not available for package ‘httr’
* removing ‘/home/diana.baetscher/R/x86_64-pc-linux-gnu-library/4.2/httr’
ERROR: dependency ‘httr’ is not available for package ‘gargle’
* removing ‘/home/diana.baetscher/R/x86_64-pc-linux-gnu-library/4.2/gargle’
ERROR: dependencies ‘httr’, ‘xml2’ are not available for package ‘rvest’
* removing ‘/home/diana.baetscher/R/x86_64-pc-linux-gnu-library/4.2/rvest’
ERROR: dependencies ‘gargle’, ‘httr’ are not available for package ‘googledrive’
* removing ‘/home/diana.baetscher/R/x86_64-pc-linux-gnu-library/4.2/googledrive’
ERROR: dependencies ‘gargle’, ‘googledrive’, ‘httr’, ‘ids’ are not available for package ‘googlesheets4’
* removing ‘/home/diana.baetscher/R/x86_64-pc-linux-gnu-library/4.2/googlesheets4’
ERROR: dependencies ‘googledrive’, ‘googlesheets4’, ‘httr’, ‘rvest’, ‘xml2’ are not available for package ‘tidyverse’
* removing ‘/home/diana.baetscher/R/x86_64-pc-linux-gnu-library/4.2/tidyverse’

The downloaded source packages are in
	‘/tmp/RtmpxTOZTC/downloaded_packages’


✔ Package 'tidyverse' successfully installed.
There were 26 warnings (use warnings() to see them)
```

