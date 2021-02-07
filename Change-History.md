# **[rsdmx 0.6](https://github.com/opensdmx/rsdmx/issues?milestone=6)**

## **_0.6-0_** | [![CRAN_Status_Badge](https://img.shields.io/badge/CRAN-published-blue.svg)](https://cran.r-project.org/package=rsdmx)

**Corrections**

**Enhancements**

* [#157](https://github.com/opensdmx/rsdmx/issues/157) Switch from RCurl to httr for SDMX requests
* [#162](https://github.com/opensdmx/rsdmx/issues/162) Add Headers options for requests

**Data providers**

* [#164](https://github.com/opensdmx/rsdmx/issues/164) Pacific Data Hub data provider


# **[rsdmx 0.5](https://github.com/opensdmx/rsdmx/issues?milestone=5)**

## **_0.5-13_** | [![CRAN_Status_Badge](https://img.shields.io/badge/CRAN-published-blue.svg)](https://cran.r-project.org/package=rsdmx)

**Corrections**

**Enhancements**
* [#154](https://github.com/opensdmx/rsdmx/issues/154) Issue with as.data.frame with labels=TRUE on Statistics Canada datasets

**Data providers**
* [#156](https://github.com/opensdmx/rsdmx/issues/156) World Bank service provider

## **_0.5-12_** | [![CRAN_Status_Badge](https://img.shields.io/badge/CRAN-published-blue.svg)](https://cran.r-project.org/package=rsdmx)

**Corrections**
* [#149](https://github.com/opensdmx/rsdmx/issues/149) Error with SDMXStructureType validation when validate = TRUE
* [#147](https://github.com/opensdmx/rsdmx/issues/148) Error with SDMXComponents as.data.frame with missing attributes
* [#146](https://github.com/opensdmx/rsdmx/issues/146) Error with SDMXComponents as.data.frame with no concept dimensions
* [#145](https://github.com/opensdmx/rsdmx/issues/145) ConceptSchemes - No parsing of codelist id in case of core representation

**Enhancements**
* [#144](https://github.com/opensdmx/rsdmx/issues/144) Handle SDMX code names AND description
* [#152](https://github.com/opensdmx/rsdmx/issues/152) Add http status code 302 in case of service provider redirecting URLs

**Data providers**
* [#147](https://github.com/opensdmx/rsdmx/issues/147) NCSI Oman Statistics service provider
* [#150](https://github.com/opensdmx/rsdmx/issues/150) UK Data Service - UKDS service provider
* [#151](https://github.com/opensdmx/rsdmx/issues/151) New ILO Service provider

## **_0.5-11_** | [![CRAN_Status_Badge](https://img.shields.io/badge/CRAN-published-blue.svg)](https://cran.r-project.org/package=rsdmx)

**Corrections**
* [#143](https://github.com/opensdmx/rsdmx/issues/143) Generic data parser / as.data.frame(), error when no obs Key values
* [#139](https://github.com/opensdmx/rsdmx/issues/139) Error in curlPerform: embedded nul in string

**Enhancements**
* [#140](https://github.com/opensdmx/rsdmx/issues/140) Manage error status 301 (Moved permanently) to redirect SDMX requests
* [#142](https://github.com/opensdmx/rsdmx/issues/142) Enhance GenericData for observations without Series

**Data providers**
* [#141](https://github.com/opensdmx/rsdmx/issues/141) Lithuania statistics service provider
* [#138](https://github.com/opensdmx/rsdmx/issues/138) Estonian statistics service provider

## **_0.5-10_** | [![CRAN_Status_Badge](https://img.shields.io/badge/CRAN-published-blue.svg)](https://cran.r-project.org/package=rsdmx)

**Corrections**
* [#133](https://github.com/opensdmx/rsdmx/issues/133) Error converting SDMX objects without time series structure to data.frame
* [#132](https://github.com/opensdmx/rsdmx/issues/132) Parsing of MessageGroup fails in listing seriesKeys

## **_0.5-9_** | [![CRAN_Status_Badge](https://img.shields.io/badge/CRAN-published-blue.svg)](https://cran.r-project.org/package=rsdmx)

**Improvements**
* [#129](https://github.com/opensdmx/rsdmx/issues/129) Support of OrganisationSchemes type
* [#128](https://github.com/opensdmx/rsdmx/issues/128) Support of AgencyScheme type
* [#127](https://github.com/opensdmx/rsdmx/issues/127) Support of Agency type

**Corrections**
* [#126](https://github.com/opensdmx/rsdmx/issues/126) readSDMX parsing issues with CANSIM Statistics Canada

**Data providers**
* [#130](https://github.com/opensdmx/rsdmx/issues/130) Update INSEE SDMX endpoint

## **_0.5-8_** | [![CRAN_Status_Badge](https://img.shields.io/badge/CRAN-published-blue.svg)](https://cran.r-project.org/package=rsdmx)

**Improvements**
* [#123](https://github.com/opensdmx/rsdmx/issues/123) Replace invalid XML entities prior to XML parsing
* [#122](https://github.com/opensdmx/rsdmx/issues/122) Allow DSD association if only codelists are provided in DSD
* [#121](https://github.com/opensdmx/rsdmx/issues/121) Allow DSD association when codelists are embedded with dataset

**Corrections**
* [#120](https://github.com/opensdmx/rsdmx/issues/120) Data parsers fail in case of numeric value "," decimal separator 
* [#119](https://github.com/opensdmx/rsdmx/issues/119) Issue with GenericData XML parser when one data dimension

## **_0.5-7_** | [![CRAN_Status_Badge](https://img.shields.io/badge/CRAN-published-blue.svg)](https://cran.r-project.org/package=rsdmx)

**Improvements**
* [#117](https://github.com/opensdmx/rsdmx/issues/117) readSDMX support of new ``providerKey`` optional argument
* [#116](https://github.com/opensdmx/rsdmx/issues/116) Add saveSDMX utility function & readSDMX support for RData
* [#110](https://github.com/opensdmx/rsdmx/issues/110) Make readSDMX explicitly check for a 200 HTTP status + follow redirection by default

**Corrections**
* [#112](https://github.com/opensdmx/rsdmx/issues/112) readSDMX with provider (SDMXServiceProvider object) argument doesn't work

**Data providers**
* [#118](https://github.com/opensdmx/rsdmx/issues/118) Add new UIS2 (UNESCO new API) SDMX service endpoint 
* [#115](https://github.com/opensdmx/rsdmx/issues/115) Add NOMIS UK SDMX Service provider (basic support)
* [#114](https://github.com/opensdmx/rsdmx/issues/114) Add Widukind (International Economics Database) SDMX service provider
* [#113](https://github.com/opensdmx/rsdmx/issues/113) Update ABS.Stats SDMX endpoint
* [#111](https://github.com/opensdmx/rsdmx/issues/111) Update IMF service provider with new endpoint

## **_0.5-6_** | [![CRAN_Status_Badge](https://img.shields.io/badge/CRAN-published-blue.svg)](https://cran.r-project.org/package=rsdmx)

**Corrections**
* [#108](https://github.com/opensdmx/rsdmx/issues/108) Major fix of data enrichement with DSD labels

**Data providers**
* [#106](https://github.com/opensdmx/rsdmx/issues/106) Update INEGI service endpoint (embedded service provider)

## **_0.5-5_** | [![CRAN_Status_Badge](https://img.shields.io/badge/CRAN-published-blue.svg)](https://cran.r-project.org/package=rsdmx)

**Improvements**
* [#104](https://github.com/opensdmx/rsdmx/issues/104) Add capacity to inherit DSD from ``SDMXDataFlows`` object
* [#103](https://github.com/opensdmx/rsdmx/issues/103) Support for ``StructureSpecificTimeSeriesData`` type

**Corrections**
* [#102](https://github.com/opensdmx/rsdmx/issues/102) Enrichment of labels doesn't work in some case
* [#101](https://github.com/opensdmx/rsdmx/issues/101) Fix issues with authority multiple namespaces

**Data providers**
* [#91](https://github.com/opensdmx/rsdmx/issues/91) Complete support for ISTAT provider

## **_0.5-4_** | [![CRAN_Status_Badge](https://img.shields.io/badge/CRAN-published-blue.svg)](https://cran.r-project.org/package=rsdmx)

**Corrections**
* [#96](https://github.com/opensdmx/rsdmx/issues/96) Fix to allow handling EUROSTAT dataflows /datastructures
* [#99](https://github.com/opensdmx/rsdmx/issues/99) Fix SDMXConceptScheme and SDMXDatastructure validation errors (tested with IMF)

**Data providers**
* [#98](https://github.com/opensdmx/rsdmx/issues/98) Add [WBG_WITS](http://wits.worldbank.org/about_wits.html) (World Integrated Trade Solution) provider

**Data testing**
* [#97](https://github.com/opensdmx/rsdmx/issues/97) Test rsdmx on data from Banque de France (without service connector)

## **_0.5-3_** | [![CRAN_Status_Badge](https://img.shields.io/badge/CRAN-published-blue.svg)](https://cran.r-project.org/package=rsdmx)

Fix issue with column names in ``SDMXGenericData`` ``as.data.frame`` method

## **_0.5-2_** | [![CRAN_Status_Badge](https://img.shields.io/badge/CRAN-published-blue.svg)](https://cran.r-project.org/package=rsdmx)

**Improvements**
* [#95](https://github.com/opensdmx/rsdmx/issues/95) Improve management of SDMX-ML namespaces
* [#94](https://github.com/opensdmx/rsdmx/issues/94) Add ``validate`` argument to ``readSDMX`` function, to skip by default SDMX compliance validation
* [#89](https://github.com/opensdmx/rsdmx/issues/89) Enrich SDMXServiceProviders ``data.frame`` with builder/compliant properties
* [#88](https://github.com/opensdmx/rsdmx/issues/89) Improve REST Request builders, providing ``SDMXRequestParams`` object, and make customizable a SDMX request builder: additional ``formatter`` (for post-formatting of ``SDMXRequestParams``), ``handler``; Support of 3 core request builders ``SDMXREST20RequestBuilder``, ``SDMXREST21RequestBuilder``, ``SDMXDotStatRequestBuilder``
* [#84](https://github.com/opensdmx/rsdmx/issues/84) Capacity to enrich SDMX data ``data.frame`` with labels (from DSD)
* [#83](https://github.com/opensdmx/rsdmx/issues/83) Capacity to associate a DSD to an SDMX dataset; Add ``verbose``
parameter to ``readSDMX``
* [#82](https://github.com/opensdmx/rsdmx/issues/82) Add ``as.data.frame`` method for ``SDMXComponents``
* [#77](https://github.com/opensdmx/rsdmx/issues/77) Improve encoding of SDMX data.frame label/description outputs


**Corrections**
* [#86](https://github.com/opensdmx/rsdmx/issues/86) Wrong column names in Generic Data parser output
* [#93](https://github.com/opensdmx/rsdmx/issues/93) Check and remove XML comments

**Data providers**
* [#92](https://github.com/opensdmx/rsdmx/issues/92) Add [IMF](http://sdmxws.imf.org/Gateway/Help.aspx) data provider
* [#91](https://github.com/opensdmx/rsdmx/issues/91) Add [ISTAT](http://sdmx.istat.it/) (Italy) data provider (partial support including dataflows and data.)
* [#90](https://github.com/opensdmx/rsdmx/issues/90) Add [UNDATA](http://data.un.org/WS/rest) data provider (UNSD)
* [#87](https://github.com/opensdmx/rsdmx/issues/87) Add [INEGI](http://www.snieg.mx/opendata/NSIRestService) (Mexico) service provider
* [#82](https://github.com/opensdmx/rsdmx/issues/82) Add [KNOEMA](http://knoema.fr/api/1.0/sdmx) service provider
* Update IMF web-service connector with new [endpoint](http://dataservices.imf.org/REST/SDMX_XML.svc)

**Data testing** (in addition to embedded data providers)
* [US Bureau of Labour Statistics](http://download.bls.gov/pub/time.series/sdmx/)
* [UN World Health Organization (UN-WHO)](http://apps.who.int/gho/indicatorregistry/App_Main/indicator_registry.aspx) SDMX-HD Indicator and Measurement Registry

## **_0.5-1_** | [![CRAN_Status_Badge](https://img.shields.io/badge/CRAN-published-blue.svg)](https://cran.r-project.org/package=rsdmx)

**Improvements**
* [#81](https://github.com/opensdmx/rsdmx/issues/81) Support for ``CrossSectionalData`` message type
* [#76](https://github.com/opensdmx/rsdmx/issues/76) Support for SDMX REST ``dataflow`` resource
* [#72](https://github.com/opensdmx/rsdmx/issues/72) Support for REST web-service ``datastructure`` resource
* [#71](https://github.com/opensdmx/rsdmx/issues/71) ``as.data.frame`` method for available providers
* [#70](https://github.com/opensdmx/rsdmx/issues/70) Add ``scale`` and ``country``for a ``SDMXServiceProvider`` configuration
* [#69](https://github.com/opensdmx/rsdmx/issues/69) Align parameter namings on SDMX web-service specifications
* [#68](https://github.com/opensdmx/rsdmx/issues/68) Standardize SDMX REST request builder (for 'data' resources)

**Corrections**
* [#80](https://github.com/opensdmx/rsdmx/issues/80) Minor bug with multiple namespaces found

**Data providers**
* [#75](https://github.com/opensdmx/rsdmx/issues/75) Add ABS (Australia) service provider
* [#74](https://github.com/opensdmx/rsdmx/issues/74) Add INSEE (France) service provider
* [#73](https://github.com/opensdmx/rsdmx/issues/73) Add NBB (Belgium) service provider
* [#67](https://github.com/opensdmx/rsdmx/issues/67) Add UIS (UNESCO) service provider

**Others**
* [#9](https://github.com/opensdmx/rsdmx/issues/9) Oxygenize R documentation

## **_0.5-0_** | [![CRAN_Status_Badge](https://img.shields.io/badge/CRAN-published-blue.svg)](https://cran.r-project.org/package=rsdmx)

**Improvements**
* [#45](https://github.com/opensdmx/rsdmx/issues/45) Enable default data providers and ``readSDMX`` helper method
* [#65](https://github.com/opensdmx/rsdmx/issues/65) Add as.data.frame method for DataStructures
* [#64](https://github.com/opensdmx/rsdmx/issues/64) SDMXComponents should be optional in DataStructures
* [#63](https://github.com/opensdmx/rsdmx/issues/63) Enable DataStructuresType as valid SDMXStructureType

**Others**
* [#66](https://github.com/opensdmx/rsdmx/issues/66) Make the vignette part of the package build

# **[rsdmx 0.4](https://github.com/opensdmx/rsdmx/issues?milestone=4)**

## **_0.4-7_** | [![CRAN_Status_Badge](https://img.shields.io/badge/CRAN-published-blue.svg)](https://cran.r-project.org/package=rsdmx)

* [#61](https://github.com/opensdmx/rsdmx/issues/61) Update imports for CRAN submission
* [#60](https://github.com/opensdmx/rsdmx/issues/60) Make DataStructure/KeyFamilies SDMXTimeDimension as optional
* [#58](https://github.com/opensdmx/rsdmx/issues/58) Add control to skip utf8 BOM
* [#57](https://github.com/opensdmx/rsdmx/issues/57) Support for ``StructureSpecificData`` message type - enabling data from [Spanish National Statistics Institute](http://www.ine.es/fmi/nsdp.htm)
* [#56](https://github.com/opensdmx/rsdmx/issues/56) Add SOAP response convenience handler in readSDMX - enabling data from the [UN data portal](http://data.un.org/Host.aspx?Content=API)
* [#55](https://github.com/opensdmx/rsdmx/issues/55) Remove internal functions from ``NAMESPACE``
* [#54](https://github.com/opensdmx/rsdmx/issues/54) Add quickstart vignette

## **_0.4-6_** | [![CRAN_Status_Badge](https://img.shields.io/badge/CRAN-published-blue.svg)](https://cran.r-project.org/package=rsdmx)

* [#52](https://github.com/opensdmx/rsdmx/issues/52) Issue with ``nchar`` - Errors with new R-devel
* [#51](https://github.com/opensdmx/rsdmx/issues/50) Add ``SDMXDataStructureDefinition`` support in ``SDMX`` ``2.1`` standard format
* [#50](https://github.com/opensdmx/rsdmx/issues/50) Add ``SDMXFooter`` ``SDMXFooterMessage`` support
* [#47](https://github.com/opensdmx/rsdmx/issues/47) Minor fixs in ``SDMXGenericData`` and ``SDMXCode`` parsers - enabling data from the [Statistics Canada](http://www.statcan.gc.ca/)

## **_0.4-5_** | [![CRAN_Status_Badge](https://img.shields.io/badge/CRAN-published-blue.svg)](https://cran.r-project.org/package=rsdmx)

* [#43](https://github.com/opensdmx/rsdmx/issues/43) Fix the ``GenericData`` parser

## **_0.4-4_** | [![CRAN_Status_Badge](https://img.shields.io/badge/CRAN-published-blue.svg)](https://cran.r-project.org/package=rsdmx)

* [#41](https://github.com/opensdmx/rsdmx/issues/41) Support for SDMX ``UtilityData`` - enabling data from the [Federal Reserve Bank of New York](http://newyorkfed.org)
* [#40](https://github.com/opensdmx/rsdmx/issues/40) Improve SDMX version 1.0 support - enabling data from the [Federal Reserve](http://www.federalreserve.gov)

## **_0.4-3_** | [![CRAN_Status_Badge](https://img.shields.io/badge/CRAN-published-blue.svg)](https://cran.r-project.org/package=rsdmx)

* [#39](https://github.com/opensdmx/rsdmx/issues/39) Error in ``as.data.frame`` method for series with a single attribute
* [#38](https://github.com/opensdmx/rsdmx/issues/38) Enable ``readSDMX`` to work on ``https`` web-resources

## **_0.4-2_** | [![CRAN_Status_Badge](https://img.shields.io/badge/CRAN-published-blue.svg)](https://cran.r-project.org/package=rsdmx)

* [#35](https://github.com/opensdmx/rsdmx/issues/35) Enable reading ECB data (support of SDMXMessageGroup dataset class wrapper to apply correct ``as.data.frame`` method)

## **_0.4-1_** | [![CRAN_Status_Badge](https://img.shields.io/badge/CRAN-published-blue.svg)](https://cran.r-project.org/package=rsdmx)

* [#34](https://github.com/opensdmx/rsdmx/issues/34) Control xml validity of getURL result
* [#33](https://github.com/opensdmx/rsdmx/issues/33) enable SDMX 1.0 version & minor tests
* [#32](https://github.com/opensdmx/rsdmx/issues/32) improve ``CompactData`` as.data.frame method
* [#31](https://github.com/opensdmx/rsdmx/issues/31) improve XML namespaces resolving

# **[rsdmx 0.3](https://github.com/opensdmx/rsdmx/issues?milestone=3&state=closed)**

* [#30](https://github.com/opensdmx/rsdmx/issues/30) Submit package to CRAN
* [#22](https://github.com/opensdmx/rsdmx/issues/22) Support for DataStructureDefinition (DSD)
* [#29](https://github.com/opensdmx/rsdmx/issues/29) Support for key families / data structures
* [#28](https://github.com/opensdmx/rsdmx/issues/28) Support for codelists
* [#27](https://github.com/opensdmx/rsdmx/issues/27) Support for concepts / concept schemes
* [#26](https://github.com/opensdmx/rsdmx/issues/26) Create specific S4 class for MessageGroup type
* [#25](https://github.com/opensdmx/rsdmx/issues/25) Distinguish classes for generic vs. compact data
* [#24](https://github.com/opensdmx/rsdmx/issues/24) Make reusable code to get namespaces
* [#23](https://github.com/opensdmx/rsdmx/issues/23) Add S4 class for structure types & methods
* [#20](https://github.com/opensdmx/rsdmx/issues/20) Add support for serie attributes
* [#18](https://github.com/opensdmx/rsdmx/issues/18) Add package CURL user-agent for SDMX web-service communication
* [#17](https://github.com/opensdmx/rsdmx/issues/17) Add support for dataset observation attributes
* [#15](https://github.com/opensdmx/rsdmx/issues/15) Add 1st support for SDMX 2.1 schema (with tests based Eurostat)
* [#14](https://github.com/opensdmx/rsdmx/pull/14) Add tests for Eurostat data

# **[rsdmx 0.2](https://github.com/opensdmx/rsdmx/issues?milestone=2&state=closed)**

* [#13](https://github.com/opensdmx/rsdmx/issues/13) Support series without observations (absence data)
* [#12](https://github.com/opensdmx/rsdmx/issues/12) Fix ``version.SDMXSchema`` parser function
* [#11](https://github.com/opensdmx/rsdmx/issues/11) Fix ``type.SDMXType`` parser function
* [#10](https://github.com/opensdmx/rsdmx/issues/10) Implement SDMX ``ComplexData`` parser
* [#8](https://github.com/opensdmx/rsdmx/issues/8) Make available R documentation

# **[rsdmx 0.1](https://github.com/opensdmx/rsdmx/issues?milestone=1&state=closed)**

* [#7](https://github.com/opensdmx/rsdmx/issues/7) Set-up a R Unit testing approach with ``testthat``
* [#6](https://github.com/opensdmx/rsdmx/issues/6) ``SDMXDataSet`` ``as.data.frame`` function does not work with data having no NS prefix
* [#5](https://github.com/opensdmx/rsdmx/issues/5) Make ``SDMXType`` aligned with SDMX format types 
* [#4](https://github.com/opensdmx/rsdmx/issues/4) Fix ``VERSION.SDMXSchema`` when multiple SDMX namespaces
* [#3](https://github.com/opensdmx/rsdmx/issues/3) Improve performance of ``as.data.frame`` method for SDMX datasets
* [#2](https://github.com/opensdmx/rsdmx/issues/2) Model/Parse the SDMX-ML HeaderType with a S4 class
* [#1](https://github.com/opensdmx/rsdmx/issues/1) Request for examples with OECD data