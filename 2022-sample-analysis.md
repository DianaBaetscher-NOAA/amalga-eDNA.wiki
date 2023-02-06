4 February 2023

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
    for i in ${NAMELIST}; do
    cutadapt --discard-untrimmed -g ACTGGGATTAGATACCCC -G TAGAACAGGCTCCTCTAG -o 
    trimmed/${i}_R1.fastq.gz -p trimmed/${i}_R2.fastq.gz "$DATA/${i}_L001_R1_001.fastq.gz" 
    "$DATA/${i}_L001_R2_001.fastq.gz";
    done

*note: I should make the cutadapt output into an output file that I can reference...

Unzip those files (for DADA2) and then run them through DADA2 in R

`(cutadaptenv) [diana.baetscher@akc0ss-vu-134 amalga2022]$ pigz -d trimmed/*.gz`

### DADA2 analysis in R

access the Rstudio server here:
`http://161.55.97.134:8787/`

There's adapter sequence attached to the R2 reads particularly - maybe I should change the cutadapt parameters to account for that?
