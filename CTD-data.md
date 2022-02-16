16 February 2022

Laura Timm wrote a sweet little python script to add some of the .csv header info into the main .csv format so that I can easily read it into R.

Now I want to loop over all of the ctd files in the directory `CTDCasts`, run the reheader script, and then read all of the files in the output directory into my RStudio project.

```for filename in *.csv; do python3 recast_header.py -i "$filename" -r 2,4,10,11,22; done```

Move those files over into the reheaded directory.
```
(base) [diana.baetscher@akc0ss-vu-134 CTDCasts]$ mkdir reheaded
(base) [diana.baetscher@akc0ss-vu-134 CTDCasts]$ mv *reheaded.csv reheaded
```

The file name exists on every line from that file, so we should be able to read these in as one big data frame.

