### How to install RSDMX in R

The package installation requires at least R 2.15 and installing the devtools package
```
install.packages("devtools")
```
Once the devtools package loaded, you can use the install_github as follows:
```
require("devtools")
install_github("rsdmx", "opensdmx")
```

### Read SDMX datasets

* Example 1: Read data from [FAO data portal](http://data.fao.org/sdmx/index.html) (OpenSDMX)
```
myUrl <- "http://data.fao.org/sdmx/repository/data/CROP_PRODUCTION/.156.5312../FAO?startPeriod=2008&endPeriod=2008"
dataset <- readSDMX(myUrl)
stats <- as.data.frame(dataset) 
```
* Example 2: Read data from [OECD StatExtracts portal](http://stats.oecd.org)
```
sdmx <- readSDMX("http://stats.oecd.org/restsdmx/sdmx.ashx/GetData/MIG/TOT.B11.TOT.AUS+AUT+BEL+CAN+CHL+CZE+DNK+EST+FIN+FRA+DEU+GRC+HUN+ISL+IRL+ISR+ITA+JPN+KOR+LUX+MEX+NLD+NZL+NOR+POL+PRT+SVK+SVN+ESP+SWE+CHE+TUR+GBR+USA/OECD?startTime=2000&endTime=2011")
stats <- as.data.frame(sdmx)
head(stats)
```
