# Time series data at LSST scale

**Overview:** Given the duration and cadence of [Vera C. Rubin LSST](https://www.lsst.org/about), the survey will generate a vast amount of time series information capturing the variability of various objects. Scientists will need flexible and highly scalable tools to store and analyze O(Billions) of time series. The Time series Analysis and Processing Engine (TAPE) is a framework for distributed time series analysis which enables the user to scale their algorithm to LSST data sizes. It allows for efficient and scalable evaluation of algorithms on time domain data through built-in fitting and analysis methods as well as support for user-provided algorithms. TAPE supports ingestion of multiple time series formats, enabling easy access to both LSST time series objects and data from other astronomical surveys.

In short term we are working on two main goals of the project:

* Enable ease of access to TimeSeries objects in LSST
* Enable efficient and scalable evaluation of algorithm on time-domain data

***

**Code Repository:**
* TAPE [https://github.com/lincc-frameworks/tape](https://github.com/lincc-frameworks/tape)

**Issue Tracker:** Using [GitHub Issues](https://github.com/lincc-frameworks/tape/issues) for issue tracking.

**Team Members:** Wilson Beebe, Doug Branton, Neven Caplar, Mi Dai, Konstantin Malanchev