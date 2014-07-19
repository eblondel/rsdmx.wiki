Welcome to the rsdmx wiki!

[rsdmx](https://github.com/opensdmx/rsdmx) is a package to read SDMX-ML data in R. The package is for now at its earlier stages and the aim is to make it evolving in the future. It will provide classes and methods to read SDMX data in R base objects such as.data.frame.

**Table of contents**

[**1. User guide**](#user_guide)<br/>
[1.1 Install rsdmx](#install_guide)<br/>
[1.2 Read SDMX-ML datasets](#read_datasets)<br/>
[1.3 R documentation](#R_doc)<br/>
[**2. Package developments**](#package_developments)<br/>
[2.1 Development status](#package_status)<br/>
[2.2 How to contribute](#package_contributions)<br/>
[2.3 Issue reporting](#package_issues)<br/>
[2.4 Unit tests](#package_unit_tests)<br/>
[2.5 Build tests](#package_build_tests)<br/>
[**3. Credits**](#package_credits)<br/>
[**3. Fundings**](#package_development_funding)<br/>

<a name="user_guide"/>
### 1. User guide
***

<a name="install_rsdmx"/>
#### 1.1 How to install RSDMX in R

The package installation requires at least R 2.15 and installing the devtools package
```
install.packages("devtools")
```
Once the devtools package loaded, you can use the install_github as follows:
```
require("devtools")
install_github("rsdmx", "opensdmx")
```

<a name="read_datasets"/>
#### 1.2 Read SDMX datasets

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
* Example 3: Read data from [EUROSTAT portal](http://epp.eurostat.ec.europa.eu/portal/page/portal/sdmx_web_services/getting_started/rest_sdmx_2.1)
```
dataURL <- "http://ec.europa.eu/eurostat/SDMX/diss-web/rest/data/cdh_e_fos/..PC.FOS1.BE/?startperiod=2005&endPeriod=2011 "
sdmx <- readSDMX(dataURL)
stats <- as.data.frame(sdmx)
head(stats)
```
<a name="R_doc"/>
#### 1.3 R package documentation

The package embedds R documentation accessible from the R console (e.g. doing ``?readSDMX``), or as PDF documentation available, once installed, in the package directory.

The R documentation can also accessed online [here](http://www.rdocumentation.org/packages/rsdmx/) (thanks to [rdocumentation.org](http://www.rdocumentation.org))

<a name="package_developments"/>
### 2. Package development & status
***

<a name="package_status"/>
#### 2.1 Development status
Check the [Change History] (https://github.com/opensdmx/rsdmx/wiki/Change-History) which provides a list of fixes and improvements by milestone

<a name="package_contributions"/>
#### 2.2 How to contribute

Here some guidelines how to contribute to the package:
* the first step is to create an issue, and describe the bug/enhancement/new feature, in order to discuss/exchange around the new requirement (let's use the issues as the place for exchanging, like a mailing list)
* create a branch on your fork with reference to the issue. A branch for an improvement can be named like that: ``branch-issueNb-shortdescription`` e.g. ``master-18-readsdmx-httpheader``
* commit/push to your branch after having a successfull ``R CMD check``, and reference each commit in this way: ``branch #issuenb message`` e.g. ``master #issuenb my commit``. By adding the issue number, it will be added to the github issue previously created. Indicating the branch is very useful, especially when we want to handle a fix in a previous version.
* once you commited all the work, with a successfull package building made with ``R CMD check``, you can do a pull request

<a name="package_issues"/>
#### 2.3 Issue reporting
Issues can be reported at https://github.com/opensdmx/rsdmx/issues

<a name="package_unit_tests"/>
#### 2.4 Unit tests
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
<a name="package_build_tests"/>
#### 2.5 Build tests
* After any modification of the source code (bug fix, enhancement, added feature), a package build should be tested by the developer using the command ```R CMD check rsdmx``` (requires installation of an R instance and RTools). Such program will run a set of check operations required for a proper package build, including the unit tests.
* In order to guarantee a proper R package build, the R CMD check will be performed automatically after each commit, through Travis Continuous Integration (see [https://travis-ci.org/opensdmx/rsdmx](https://travis-ci.org/opensdmx/rsdmx)). This second build test is required to ensure users will be able to successfully install the package from Github.

The build status is reported here below:

branch | build status
-------|-------------
master | [![Build Status](https://travis-ci.org/opensdmx/rsdmx.svg?branch=master)](https://travis-ci.org/opensdmx/rsdmx.svg?branch=master)
0.2 | [![Build Status](https://travis-ci.org/opensdmx/rsdmx.svg?branch=0.2)](https://travis-ci.org/opensdmx/rsdmx.svg?branch=0.2)
0.1 | [![Build Status](https://travis-ci.org/opensdmx/rsdmx.svg?branch=0.1)](https://travis-ci.org/opensdmx/rsdmx.svg?branch=0.1)

<a name="package_credits"/>
#### 3. Credits
***

Did you use ``rsdmx`` in your work?

We would be very grateful if you can add a citation in your published work. By citing ``rsdmx``, beyond acknowledging the work, you contribute to make it more visible and guarantee its growing and sustainability. For this, please use the DOI [![DOI](https://zenodo.org/badge/doi/10.5281/zenodo.10939.png)](http://dx.doi.org/10.5281/zenodo.10939)

Don't forget to [star](https://github.com/opensdmx/rsdmx/star) the project!

<a name="package_development_funding"/>
#### 4. Fundings
***

The [rsdmx](https://github.com/opensdmx/rsdmx) is borned from a volunteer development initiative to facilitate accessing and analyzing SDMX-ML data in R. At this stage, the project offers some functionalities to reach this objective.

Currently, the project is seeking for funding opportunities in order to make the package growing with **new functionalities**, **improvements**, guarantee a **quality maintenance** of the R package and users support, hence ensuring the sustainability of the [rsdmx](https://github.com/opensdmx/rsdmx) project.



