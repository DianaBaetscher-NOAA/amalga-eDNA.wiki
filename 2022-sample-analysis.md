## Overview

I sequenced these libraries across multiple runs, often in combination with other libraries.

The data are:

* 20230330_YukChum_Amalga (12S)
* 20230313_Amalga_GOAgadid (cyt B)
* 20230310_Amalga_BottomTrawl (cyt B)
* 20230201_Amalga12S_cytB_test (300-cycle kit)



### 4 February 2023

Test libraries to see how the initial data look from the 12S and cytB libraries prepared by Meredith.


Raw data here on the VM:
`/genetics/edna/rawdata/20230201_Amalga`

Working here on the VM:
`/genetics/edna/workdir/amalga2022`

Activate conda environment:
`conda activate cutadaptenv`


    # set DATA= to the directory with the rawdata files
    DATA=/genetics/edna/rawdata/20230201_Amalga/12S

    # below, the first set of () creates an array, containing n elements of the desired trimmed and 
    unique names
    NAMELIST=$(ls ${DATA} | sed 's/e*_L001.*//' | uniq)
    echo "${NAMELIST}"

    # this provides the "basename" for the files, each of which has a read 1 and read 2

    # Iterate over all elements in the above array
    # because the reads also include adapter sequence, I should tack that onto the primer sequences when trimming
    for i in ${NAMELIST}; do
    cutadapt --discard-untrimmed -g CGACAGGTTCAGAGTTCTACAGTCCGACGATCACTGGGATTAGATACCCC -G GTGACTGGAGTTCAGACGTGTGCTCTTCCGATCTTAGAACAGGCTCCTCTAG -o trimmed2/${i}_R1.fastq.gz -p trimmed2/${i}_R2.fastq.gz "$DATA/${i}_L001_R1_001.fastq.gz" "$DATA/${i}_L001_R2_001.fastq.gz"; done

*note: I should make the cutadapt output into an output file that I can reference...

Unzip those files (for DADA2) and then run them through DADA2 in R

`(cutadaptenv) [diana.baetscher@akc0ss-vu-134 amalga2022]$ pigz -d trimmed/*.gz`

## Trim Cytb reads

28 Feb 2023

Same MiSeq run as the 12S test data.

Rawdata on the NOAA eDNA VM here: /genetics/edna/rawdata/20230201_Amalga/cytB/

    # set DATA= to the directory with the rawdata files
    DATA=/genetics/edna/rawdata/20230201_Amalga/cytB

    # below, the first set of () creates an array, containing n elements of the desired trimmed and unique names
NAMELIST=$(ls ${DATA} | sed 's/e*_L001.*//' | uniq)
echo "${NAMELIST}"

    # this provides the "basename" for the files, each of which has a read 1 and read 2

    # Iterate over all elements in the above array
    for i in ${NAMELIST}; do 
    cutadapt --discard-untrimmed -g CTTCTCACTATAATRAC -G GTGAARGVCGAAAAATCG -o cytb_trimmed/${i}_R1.fastq.gz -p cytb_trimmed/${i}_R2.fastq.gz "$DATA/${i}_L001_R1_001.fastq.gz" "$DATA/${i}_L001_R2_001.fastq.gz"; done

### DADA2 analysis in R

access the Rstudio server here:
`http://161.55.97.134:8787/`

Analyze cyt B data and 12S data separately in the same R project.

### Blastn search

    # beginning with the 12S pooled sequences:
    (base) [diana.baetscher@akc0ss-vu-134 csv_outputs]$ nohup blastn -db nt -query Amalga2022_12S_UniqueSeqs.fasta -perc_identity 96 -qcov_hsp_perc 100 -num_threads 10 -out Amalga2022_12S_blastn.out -outfmt "6 qseqid sseqid pident length mismatch gapopen qstart qend sstart send evalue bitscore sscinames staxids"

    # and then cyt B sequences:
    (base) [diana.baetscher@akc0ss-vu-134 csv_outputs]$ nohup blastn -db nt -query Amalga2022_CytBUniqueSeqs.fasta -perc_identity 96 -qcov_hsp_perc 100 -num_threads 10 -out Amalga2022_CytB_blastn.out -outfmt "6 qseqid sseqid pident length mismatch gapopen qstart qend sstart send evalue bitscore sscinames staxids"


### Taxonkit

    # activate conda env
    # run taxonkit
    # and then limit the number of lineage names

    # Cyt B
    [diana.baetscher@akc0ss-vu-134 csv_outputs]$ conda activate cutadaptenv
    (cutadaptenv) [diana.baetscher@akc0ss-vu-134 csv_outputs]$ cat Amalga2022_CytB_blastn.out | taxonkit lineage -c -i 14 > Amalga2022_CytB_taxonomy.out
    (cutadaptenv) [diana.baetscher@akc0ss-vu-134 csv_outputs]$ taxonkit reformat Amalga2022_CytB_taxonomy.out -i 16 > Amagla2022_CytB_96perc_taxlineage.txt

    # 12S
    (cutadaptenv) [diana.baetscher@akc0ss-vu-134 csv_outputs]$ cat Amalga2022_12S_blastn.out | taxonkit lineage -c -i 14 > Amalga2022_12S_taxonomy.out
    (cutadaptenv) [diana.baetscher@akc0ss-vu-134 csv_outputs]$ taxonkit reformat Amalga2022_12S_taxonomy.out -i 16 > Amagla2022_12S_96perc_taxlineage.txt


Output from that:

    19:14:47.919 [WARN] taxid 2910012 not found
    19:14:47.922 [WARN] taxid 2978582 not found
    19:14:47.922 [WARN] taxid 2978582 not found
    19:14:47.891 [WARN] taxid 2905919 was deleted
    # worth checking in blast to make sure we're not missing a key species

Now switch to the R project for taxonomic filtering and assignment.


### Generate full datasets for the Cyt B and 12S markers, separately

Cyt B data are here:
```/genetics/edna/rawdata/2023_AmalgaCytB```

