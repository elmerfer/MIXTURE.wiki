We have already processed with MIXTURE all the TCGA tumor samples.
TPM gene expression data where used to estimate immune cell proportions from the LM22 molecular signature [Neuman et al].

They are stored as an RDS file. It holds a list with all the tumor types in each slot.
```
download.file("https://github.com/elmerfer/MIXTURE/raw/master/wiki/mixres_pancancer_tpm.RDS",
              destfile = "mixres_pancancer_tpm.RDS")
mix <- readRDS("mixres_pancancer_tpm.RDS")
names(mix)
head(mix$ACC$Subjects)
```

