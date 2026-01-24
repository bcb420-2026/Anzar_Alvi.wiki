## January 24th, 2026

### What's the goal?
So, I went through the `GEOmetadb` tutorial linked [here](https://bcb420-2026.github.io/Exercise_Finding_Expression_data). The main point of this journal is to go through the exercises in Chapter 6 (Inspect Specific GEO Series).

I was going to take notes from the other chapters, but I think it's more beneficial if I just take notes on how I did the exercises in Chapter 6 because the exercises require me to understand the concepts from the previous chapters. 

So, here's what needs to be done:
- Retrieve metadata for the following GEO Series: GSE201427, GSE166530, GSE162183, GSE186458
- For each GSE, I need to answer the following questions:
    1) What type of data is it? Describe it. (platform technology; e.g., high-throughput sequencing, array)
    2) What disease or model is it using? (infer from series title/summary/platform organism)
    3) How many samples are there? What type of data is associated with the record?
    4) How many control and how many disease?

Finally, we will see if we can find any information about the GEO dataset GSE264108.

### R script setup
For answering Q1 and Q2, I used the following code:
```
sql <- paste(
  "SELECT DISTINCT",
  "gse.gse,",
  "gse.title AS gse_title,",
  "gse.summary,",
  "gse.overall_design,",
  "gse.type AS gse_type,",
  "gse.submission_date,",
  "gpl.gpl,",
  "gpl.title AS gpl_title,",
  "gpl.technology,",
  "gpl.organism",
  "FROM gse",
  "LEFT JOIN gse_gpl ON gse_gpl.gse = gse.gse",
  "LEFT JOIN gpl ON gpl.gpl = gse_gpl.gpl",
  "WHERE gse.gse = 'GSE123456'" # CHANGE THIS TO THE CORRESPONDING GSE ID
)

rs <- dbGetQuery(con, sql)
rs
```

For answering Q3, I used the following code:
```
sql <- paste(
  "SELECT",
  "gsm.gsm,",
  "gsm.title,",
  "gsm.source_name_ch1,",
  "gsm.characteristics_ch1,",
  "gsm.description,",
  "gsm.organism_ch1",
  "FROM gse_gsm",
  "JOIN gsm ON gsm.gsm = gse_gsm.gsm",
  "WHERE gse_gsm.gse = 'GSE123456'" # CHANGE THIS TO THE CORRESPONDING GSE ID
)

gsm_rs <- dbGetQuery(con, sql)
gsm_rs

paste("There are", nrow(gsm_rs), "samples.")
```

For answering Q4, I used the following code:
```
library(dplyr)
library(stringr)

gsm_labeled <- gsm_rs %>%
  mutate(
    blob = str_to_lower(
      paste(title, source_name_ch1, characteristics_ch1, description, sep=" ")
    ),
    group = case_when(
      str_detect(blob, "control|normal|healthy|wild[- ]?type") ~ "control",
      str_detect(blob, "tumou?r|cancer|disease|patient|case|mutant|treated") ~ "disease",
      TRUE ~ "unknown"
    )
  )

gsm_labeled %>% count(group)

# Over here, we may not be able to get clear groups... if that's the case, it's best to just inspect the rows from gsm_rs manually
```

### "GSE201427"
<u> 1) What type of data is it? Describe it. (platform technology; e.g., high-throughput sequencing, array) </u>

It is RNA-seq data. Type is expression profiling by high-throughput sequencing.

<u> 2) What disease or model is it using? (infer from series title/summary/platform organism) </u>

Mouse tumour model.

<u> 3) How many samples are there? What type of data is associated with the record? </u>

There are 8 samples. It is RNA data.

<u> 4) How many control and how many disease? </u>

There are 5 control (2 normoxia, 3 hypoxia) and 3 disease (SF3B1) samples.

### "GSE166530"
<u> 1) What type of data is it? Describe it. (platform technology; e.g., high-throughput sequencing, array) </u>

It is RNA-seq data. Type is expression profiling by high-throughput sequencing.

<u> 2) What disease or model is it using? (infer from series title/summary/platform organism) </u>

Human samples (Indian) with and without SARS-CoV-2 infection were used. The goal was to investigate the host transcriptional response to the infection.

<u> 3) How many samples are there? What type of data is associated with the record? </u>

There are 41 samples. It is RNA data.

<u> 4) How many control and how many disease? </u>

There are 5 negative and 36 disease (SARS-CoV-2 infected) samples.

### "GSE162183"
<u> 1) What type of data is it? Describe it. (platform technology; e.g., high-throughput sequencing, array) </u>

It is scRNA-seq data, 10x genomics (V3.1). Type is expression profiling by high-throughput sequencing.

<u> 2) What disease or model is it using? (infer from series title/summary/platform organism) </u>

Human samples were used. The goal was to investigate the transcriptional landscape for human psoriases whole skin.

<u> 3) How many samples are there? What type of data is associated with the record? </u>

There are 6 samples. It is scRNA data.

<u> 4) How many control and how many disease? </u>

There are 3 negative (skin control, 10x scRNA-seq) and 3 positive (psoriases, 10x scRNA-seq) samples.

### "GSE186458"
<u> 1) What type of data is it? Describe it. (platform technology; e.g., high-throughput sequencing, array) </u>

It is DNA methylation data. Type is methylation profiling by high throughput sequencing.

<u> 2) What disease or model is it using? (infer from series title/summary/platform organism) </u>

Human samples were used. The goal was to use a human DNA methylation atlas to reveal the principles of cell type-specific regulatory elements.

<u> 3) How many samples are there? What type of data is associated with the record? </u>

There are 253 samples. It is DNA methylation data.

<u> 4) How many control and how many disease? </u>

There weren't 2 groups for this study. The goal was to portray the genome-wide patterns of DNA methylation across 39 primary cell-types (Aorta, Liver, Pancreas, Colon, Heart, etc.).

### Any information for "GSE264108"?
I was not able to find out any information about this dataset. This is likely because the local `GEOmetadb.sqlite` doesn't contain a record for GSE264108.

### NEXT STEPS
- Download one candidate series and its supplementary counts (I will do "GSE166530")
- Document everything (session info, package versions)
```
R version 4.5.2 (2025-10-31)
Platform: aarch64-unknown-linux-gnu
Running under: Ubuntu 24.04.3 LTS

Matrix products: default
BLAS:   /usr/lib/aarch64-linux-gnu/openblas-pthread/libblas.so.3 
LAPACK: /usr/lib/aarch64-linux-gnu/openblas-pthread/libopenblasp-r0.3.26.so;  LAPACK version 3.12.0

locale:
 [1] LC_CTYPE=en_US.UTF-8       LC_NUMERIC=C              
 [3] LC_TIME=en_US.UTF-8        LC_COLLATE=en_US.UTF-8    
 [5] LC_MONETARY=en_US.UTF-8    LC_MESSAGES=en_US.UTF-8   
 [7] LC_PAPER=en_US.UTF-8       LC_NAME=C                 
 [9] LC_ADDRESS=C               LC_TELEPHONE=C            
[11] LC_MEASUREMENT=en_US.UTF-8 LC_IDENTIFICATION=C       

time zone: Etc/UTC
tzcode source: system (glibc)

attached base packages:
[1] stats     graphics  grDevices utils     datasets  methods  
[7] base     

other attached packages:
[1] stringr_1.6.0     dplyr_1.1.4       ggplot2_4.0.1    
[4] DBI_1.2.3         GEOmetadb_1.70.0  RSQLite_2.4.5    
[7] R.utils_2.13.0    R.oo_1.27.1       R.methodsS3_1.8.2

loaded via a namespace (and not attached):
 [1] bit_4.6.0           gtable_0.3.6        compiler_4.5.2     
 [4] BiocManager_1.30.27 tidyselect_1.2.1    blob_1.2.4         
 [7] scales_1.4.0        yaml_2.3.11         fastmap_1.2.0      
[10] R6_2.6.1            labeling_0.4.3      generics_0.1.4     
[13] knitr_1.50          tibble_3.3.0        bookdown_0.46      
[16] pillar_1.11.1       RColorBrewer_1.1-3  rlang_1.1.6        
[19] stringi_1.8.7       cachem_1.1.0        xfun_0.54          
[22] S7_0.2.1            bit64_4.6.0-1       memoise_2.0.1      
[25] cli_3.6.5           withr_3.0.2         magrittr_2.0.4     
[28] digest_0.6.39       grid_4.5.2          rstudioapi_0.17.1  
[31] lifecycle_1.0.4     vctrs_0.6.5         evaluate_1.0.5     
[34] glue_1.8.0          farver_2.1.2        rsconnect_1.7.0    
[37] rmarkdown_2.30      tools_4.5.2         pkgconfig_2.0.3    
[40] htmltools_0.5.9    
```
