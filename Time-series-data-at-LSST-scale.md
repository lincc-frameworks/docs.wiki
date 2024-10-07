# Time series data at LSST scale

**Overview:** Given the duration and cadence of [Vera C. Rubin LSST](https://www.lsst.org/about), the survey will generate a vast amount of time series information capturing the variability of various objects. Scientists will need flexible and highly scalable tools to store and analyze O(Billions) of time series. The LINCC Frameworks team is enabling analysis of the analysis of time series data through the [LSDB framework](https://github.com/lincc-frameworks/docs/wiki/LSDB) by incorporating nested data frames using the [nested-pandas](https://github.com/lincc-frameworks/nested-pandas) and [nested-dask](https://github.com/lincc-frameworks/nested-dask) libraries. This approach allows for efficient and scalable evaluation of algorithms on time domain data through built-in fitting and analysis methods as well as support for user-provided algorithms.

In short term we are working on two main goals of the project:

* Enable ease of access to TimeSeries objects in LSST
* Enable efficient and scalable evaluation of algorithm on time-domain data

***

**Code Repository:**
* LSDB [https://github.com/astronomy-commons/lsdb](https://github.com/astronomy-commons/lsdb)
* Nested-Pandas [https://github.com/lincc-frameworks/nested-pandas](https://github.com/lincc-frameworks/nested-pandas)
* Nested-Dask [https://github.com/lincc-frameworks/nested-dask](https://github.com/lincc-frameworks/nested-dask)
* TAPE [https://github.com/lincc-frameworks/tape](https://github.com/lincc-frameworks/tape) - Deprecated

**Team Members:** Wilson Beebe, Doug Branton, Neven Caplar, Mi Dai, Konstantin Malanchev