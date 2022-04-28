We have already processed with MIXTURE all the TCGA tumor samples.
TPM gene expression data where used to estimate immune cell proportions from the LM22 molecular signature [Newman et al.](http://www.nature.com/nmeth/journal/v12/n5/abs/nmeth.3337.html).

They are stored as an RDS file. It holds a list with all the tumor types in each slot.
```
download.file("https://github.com/elmerfer/MIXTURE/raw/master/wiki/mixres_pancancer_tpm.RDS",
              destfile = "mixres_pancancer_tpm.RDS")
mix <- readRDS("mixres_pancancer_tpm.RDS")
names(mix)
head(mix$ACC$Subjects)
```
Please cite:
Rocha, D.; García, I.A.; González Montoro, A.; Llera, A.; Prato, L.; Girotti, M.R.; Soria, G.; Fernández, E.A. Pan-Cancer Molecular Patterns and Biological Implications Associated with a Tumor-Specific Molecular Signature. Cells 2021, 10, 45. [https://doi.org/10.3390/cells10010045](https://doi.org/10.3390/cells10010045)

