20 January 2022

Data from the MiSeq run on 12-11-2021.

Working on the NOAA eDNA VM here: ```/genetics/edna/rawdata/20211211_AmalgaCytB```

## Cutadapt

Set up a working directory and make a directory for primer-trimmed reads.

```(cutadaptenv) [diana.baetscher@akc0ss-vu-134 trimmed]$ pwd
/genetics/edna/workdir/amalga/cytb/trimmed
```

We used the primers from Damian Menning at USGS in Anchorage. 
Primer sequence from AKOncCytb	Cytochrome b	Oncorhynchus sp.	

```FWD 5'-3' CTTCTCACTATAATRAC```	
```REV 5'-3' GTGAARGVCGAAAAATCG```

Test a single sample:

```cutadapt -g CTTCTCACTATAATRAC -G GTGAARGVCGAAAAATCG -o ../POSITIVE-Plate2-A_S384_R1_trimmed.fastq.gz -p ../POSITIVE-Plate2-A_S384_R2_trimmed.fastq.gz POSITIVE-Plate2-A_S384_L001_R1_001.fastq.gz POSITIVE-Plate2-A_S384_L001_R2_001.fastq.gz```



```# In general, for trimming paired end reads:

# set DATA= to the directory with the rawdata files
DATA=/genetics/edna/rawdata/20211211_AmalgaCytB

# below, the first set of () creates an array, containing n elements of the desired trimmed and unique names
NAMELIST=$(ls ${DATA} | sed 's/e*_L001.*//' | uniq)
echo "${NAMELIST}"

# this provides the "basename" for the files, each of which has a read 1 and read 2

# Iterate over all elements in the above array
for i in ${NAMELIST}; do
   cutadapt --discard-untrimmed -g CTTCTCACTATAATRAC -G GTGAARGVCGAAAAATCG -o trimmed/${i}_R1.fastq.gz -p trimmed/${i}_R2.fastq.gz "$DATA/${i}_L001_R1_001.fastq.gz" "$DATA/${i}_L001_R2_001.fastq.gz";
done
```
Here's example output that indicates these primer pairs are correctly oriented and being trimmed appropriately:

```
=== Summary ===

Total read pairs processed:             29,935
  Read 1 with adapter:                  29,867 (99.8%)
  Read 2 with adapter:                  29,617 (98.9%)

== Read fate breakdown ==
Pairs discarded as untrimmed:              377 (1.3%)
Pairs written (passing filters):        29,558 (98.7%)

Total basepairs processed:     9,007,849 bp
  Read 1:     4,501,575 bp
  Read 2:     4,506,274 bp
Total written (filtered):      7,860,560 bp (87.3%)
  Read 1:     3,942,424 bp
 Read 2:     3,918,136 bp
```
If most of the reads were untrimmed, then that would indicate the primer isn't present and either the orientation is wrong or something went awry during library prep.

Unzip trimmed files for processing in DADA2.

```
(cutadaptenv) [diana.baetscher@akc0ss-vu-134 trimmed]$ pwd
/genetics/edna/workdir/amalga/cytb/trimmed

(cutadaptenv) [diana.baetscher@akc0ss-vu-134 trimmed]$ pigz -d *.gz
```

## DADA2

Switching to the Rstudio server on the VM:

access the Rstudio server here: ```http://161.55.97.134:8787/```

Type in username and pw associated with VM.

Save output to ```/genetics/edna/workdir/amalga/Rmd```


## BLAST

```nohup blastn -db nt -query CytB_ASV_seqtab_nochim.csv -perc_identity 96 -qcov_hsp_perc 100 -num_threads 10 -out ../blast_outputs/CytB_pool.out -outfmt "6 qseqid sseqid pident length mismatch gapopen qstart qend sstart send evalue bitscore sscinames staxids"```

## Taxonkit

```
# activate conda env
# run taxonkit
# and then limit the number of lineage names

[diana.baetscher@akc0ss-vu-134 csv_outputs]$ conda activate cutadaptenv
(cutadaptenv) [diana.baetscher@akc0ss-vu-134 csv_outputs]$ cat CytBblast.out | taxonkit lineage -c -i 14 > CytB_taxonomy.out
(cutadaptenv) [diana.baetscher@akc0ss-vu-134 csv_outputs]$ taxonkit reformat CytB_taxonomy.out -i 16 > CytB_96perc_taxlineageV2.txt

```
The output includes BOTH the full lineage (column 16) and the shortened lineage (column 17).

