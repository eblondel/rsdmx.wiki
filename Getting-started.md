### How to install RSDMX in R

The package installation requires at least R 2.15 and installing the devtools package
```r
install.packages("devtools")
```
Once the devtools package loaded, you can use the install_github as follows:
```r
require("devtools")
install_github("rsdmx", "opensdmx")
```

### Use RSDMX with your data

* SDMX datasets
```r
myUrl <- "http://data.fao.org/sdmx/repository/data/CROP_PRODUCTION/.156.5312../FAO?startPeriod=2008&endPeriod=2008"
dataset <- readSDMX(myUrl)
as.data.frame(dataset) 
```