Welcome to the rsdmx wiki!

RSDMX is a package to parse/read SDMX data in R. The package is for now at its earlier stages and the aim is to make it evolving in the future. It will provide classes and methods to read SDMX data in R base objects such as.data.frame.

### User guide
#### How to install RSDMX in R

The package installation requires at least R 2.15 and installing the devtools package
```
install.packages("devtools")
```
Once the devtools package loaded, you can use the install_github as follows:
```
require("devtools")
install_github("rsdmx", "opensdmx")
```

#### Read SDMX datasets

* Example 1: Read data from [FAO data portal](http://data.fao.org/sdmx/index.html) (OpenSDMX)
```
myUrl <- "http://data.fao.org/sdmx/repository/data/CROP_PRODUCTION/.156.5312../FAO?startPeriod=2008&endPeriod=2008"
dataset <- readSDMX(myUrl)
stats <- as.data.frame(dataset) 
```
* Example 2: Read data from [OECD StatExtracts portal](http://stats.oecd.org)
```
dataURL <- "http://stats.oecd.org/restsdmx/sdmx.ashx/GetData/MIG/TOT../OECD?startTime=2000&endTime=2011"
sdmx <- readSDMX(dataURL)
stats <- as.data.frame(sdmx)
head(stats)
```

### Developer guide

#### Development status
Check the [Change History] (https://github.com/opensdmx/rsdmx/wiki/Change-History) which provides a list of fixes and improvements by milestone

#### Issue reporting
Issues can be reported at https://github.com/opensdmx/rsdmx/issues

### Unit tests
* Each new feature should be accompanied with unit tests, by using the ```testthat``` R package.
* For each R-script file named ```script.R```, a correspond test file should be created in ```inst/tests``` directory, using the writing convention ```test_<script>.R```
* The ```test_<script>.R``` should have the following structure:
```{r, echo = FALSE, message = FALSE}
require(rsdmx, quietly = TRUE) #load the RFigisGeo package
require(testthat) # load the testthat package
context("script") # create a unit test context for the given script file

#unit test 1
test_that("Test1",{
   ...
})

#unit test 2
test_that("Test2",{
   ...
})
```

### Build tests
* After any modification of the source code (bug fix, enhancement, added feature), a package build should be tested by the developer using the command ```R CMD check rsdmx``` (requires installation of an R instance and RTools). Such program will run a set of check operations required for a proper package build, including the unit tests.
* In order to guarantee a proper R package build, the R CMD check will be performed automatically after each commit, through Travis Continuous Integration (see [https://travis-ci.org/opensdmx/rsdmx](https://travis-ci.org/opensdmx/rsdmx)). This second build test is required to ensure users will be able to successfully install the package from Github.

The build status is reported here below:

branch | build status
-------|-------------
master | [![Build Status](https://travis-ci.org/opensdmx/rsdmx.svg?branch=master)](https://travis-ci.org/opensdmx/rsdmx.svg?branch=master)
0.2 | [![Build Status](https://travis-ci.org/opensdmx/rsdmx.svg?branch=0.2)](https://travis-ci.org/opensdmx/rsdmx.svg?branch=0.2)
0.1 | -

### Credits

Did you use ``rsdmx`` in your work?

We would be very grateful if you can add a citation in your published work. By citing ``rsdmx``, beyond acknowledging the work, you contribute to make it more visible and guarantee its growing and sustainability. For this, you can get the preferred citation running the R command ``citation("rsdmx")``

Don't forget to [star](https://github.com/opensdmx/rsdmx/star) the project!
