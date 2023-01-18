# Time series data at LSST scale

**Overview:** Given the duration and cadence of Rubin LSST, the survey will generate a vast amount of time series information capturing the variability of various objects. Scientists will need flexible and highly scalable tools to store and analyze O(Billions) of time series. Ideally we would like to provide a single unified interface, similar to [RAIL’s approach for photo-zs](https://github.com/LSSTDESC/RAIL), that allows scientists to fit and analyze time series using a variety of methods. This would include implementation of different optimizers, ability to ingest different time series formats, and a set of metrics for comparing model performance (e.g. AIC or Bayes factors).

As initial effort we are developing libraries and codes that enable efficient querying of LSST data and evaluation of time-domain functions. We are also working on expanding existing codes to be compatible with LSST data (by e.g., adding support for multi-band data). 

***

**Code Repository:**
* lsstseries [https://github.com/lincc-frameworks/lsstseries](https://github.com/lincc-frameworks/lsstseries)
* Astropy - multiband periodogram [https://github.com/astropy/astropy/pull/14016p](https://github.com/astropy/astropy/pull/14016)

**Issue Tracker:** Using [GitHub Issues](https://github.com/lincc-frameworks/lsstseries/issues) for issue tracking.

**Team Members:** Doug Branton, Carl Christofferson, Neven Caplar



