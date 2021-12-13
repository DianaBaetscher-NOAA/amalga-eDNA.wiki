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

# more installation issues:
Warning messages:
1: In .inet_warning(msg) :
  installation of package ‘jpeg’ had non-zero exit status
2: In .inet_warning(msg) :
  installation of package ‘latticeExtra’ had non-zero exit status
3: In .inet_warning(msg) :
  installation of package ‘ShortRead’ had non-zero exit status
4: In .inet_warning(msg) :
  installation of package ‘dada2’ had non-zero exit status

# the heart of the problem seems to be this:
** libs
gcc -m64 -I"/usr/include/R" -DNDEBUG   -I/usr/local/include   -fpic  -O2 -g -pipe -Wall -Werror=format-security -Wp,-D_FORTIFY_SOURCE=2 -Wp,-D_GLIBCXX_ASSERTIONS -fexceptions -fstack-protector-strong -grecord-gcc-switches -specs=/usr/lib/rpm/redhat/redhat-hardened-cc1 -specs=/usr/lib/rpm/redhat/redhat-annobin-cc1 -m64 -mtune=generic -fasynchronous-unwind-tables -fstack-clash-protection -fcf-protection  -c read.c -o read.o
In file included from read.c:1:
rjcommon.h:11:10: fatal error: jpeglib.h: No such file or directory
 #include <jpeglib.h>
          ^~~~~~~~~~~
compilation terminated.
```
Okay. Still fumbling around here.

```
(cutadaptenv) [diana.baetscher@akc0ss-vu-134 include]$ brew doctor
Please note that these warnings are just used to help the Homebrew maintainers
with debugging if you file an issue. If everything you use Homebrew for is
working fine: please don't worry or file an issue; just ignore this. Thanks!

Warning: "config" scripts exist outside your system or Homebrew directories.
`./configure` scripts often look for *-config scripts to determine if
software packages are installed, and which additional flags to use when
compiling and linking.

Having additional scripts in your path can confuse software installed via
Homebrew if the config script overrides a system or Homebrew-provided
script of the same name. We found the following "config" scripts:
  /home/diana.baetscher/.conda/envs/cutadaptenv/bin/ncursesw6-config
  /home/diana.baetscher/.conda/envs/cutadaptenv/bin/python3-config
  /home/diana.baetscher/.conda/envs/cutadaptenv/bin/python3.9-config
  /opt/anaconda/bin/python3-config
  /opt/anaconda/bin/python3.9-config
  /opt/anaconda/bin/ncursesw6-config
  /opt/anaconda/bin/xml2-config
  /opt/anaconda/bin/libpng-config
  /opt/anaconda/bin/libpng16-config
  /opt/anaconda/bin/pcre2-config
  /opt/anaconda/bin/krb5-config
  /opt/anaconda/bin/gsl-config
  /opt/anaconda/bin/curl-config
  /opt/anaconda/bin/icu-config
  /opt/anaconda/bin/freetype-config

Warning: Your Homebrew's prefix is not /home/linuxbrew/.linuxbrew.
Some of Homebrew's bottles (binary packages) can only be used with the default
prefix (/home/linuxbrew/.linuxbrew).
You will encounter build failures with some formulae.
Please create pull requests instead of asking for help on Homebrew's GitHub,
Twitter or any other official channels. You are responsible for resolving
any issues you experience while you are running this
unsupported configuration.
```


