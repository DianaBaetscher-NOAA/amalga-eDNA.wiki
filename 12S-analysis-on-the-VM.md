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


