Once installed you may load the library as 
```{r load, echo = TRUE}
library(MIXTURE)
```
Then you may upload the molecular signature. The MIXTURE library has two validated immune molecular signature (MS) already stored:
* The leukocyte gene signature (LM22) from [Newman et al](http://www.nature.com/nmeth/journal/v12/n5/abs/nmeth.3337.html). This MS contain 547 genes and 22 cell types and can be loaded into ar as `data(LM22)`
* The Tumor Infiltrating Cell types holding 10 different cell types, thus named here as TIL10, from [Finotello et al](https://genomemedicine.biomedcentral.com/articles/10.1186/s13073-019-0638-6). This signatre can be loaded as `data(TIL10)`

However, MIXTURE can be used with any molecular signatura. This home made molecular signature should be stored in a `data.matrix` or `data.frame` format with genes in rows and cell type profiles in columns. The gene ID or Gene names should be coded as `rownames` of the `data.matrix` or `data.frame`

![](https://github.com/elmerfer/MIXTURE/blob/master/wiki/LM22.png)

## Uploading bulk tissue gene expression file
MIXTURE may analyze gene expression data follwoing the same format as the signature matrix explained above. For instance if your gene expression file is an excel file 

![](https://github.com/elmerfer/MIXTURE/blob/master/wiki/ExcelFile.png)

you can upload it as follows

```{r load, echo = TRUE}
library(openxlsx)
exp <- read.xlsx("/home/elmer/Dropbox/IDEAS/cibersort/MIXTURE/Data/BRCA.subsample.xlsx", rowNames = T)
head(exp)
```
![](https://github.com/elmerfer/MIXTURE/blob/master/wiki/head_exp.png)

Then, run MIXTURE as
```{r load, echo = TRUE}
exp.mix <- MIXTURE(expressionMatrix = exp, signatureMatrix = LM22, useCores = 4L)
head(GetMixture(exp.mix))
```
![](https://github.com/elmerfer/MIXTURE/blob/master/wiki/GetMixture.png)
