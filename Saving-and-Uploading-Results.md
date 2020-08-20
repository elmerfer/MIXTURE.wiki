Once running MIXTURE, results can be saved as native R data (`save`, `saveRDS` and so on), but the MIXTURE library also allows saving the results in an Excel file by 
```
SaveExcel(obj = exp.res, fileSave ="MyMIXTUREresults.xlsx")
```` 
![](https://github.com/elmerfer/MIXTURE/blob/master/wiki/SaveResults.png)

and then this can be retrieved by using 
```
exp.res <- LoadMixtureResultsFromExcel(path = "MyMIXTUREresults.xlsx")
```
