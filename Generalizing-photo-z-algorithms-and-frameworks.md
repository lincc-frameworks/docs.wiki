# Generalizing photo-z algorithms and frameworks

**Overview:** LINCC-Frameworks is helping with photometric redshift (photo-z) estimation by expanding [RAIL](https://github.com/LSSTDESC/RAIL) and [qp](https://github.com/LSSTDESC/qp). The initial focus to build out statistical metrics for evaluation of photo-z model output, and ensure that system is extensible beyond the currently implemented models and metrics. 

Our long term goal is to ensure that RAIL and qp is usable by a broad community beyond the current scope of the Dark Energy Science Collaboration - [DESC](https://lsstdesc.org/).  

***

**Code Repository:** [https://github.com/LSSTDESC](https://github.com/LSSTDESC)
* RAIL [https://github.com/LSSTDESC/RAIL](https://github.com/LSSTDESC/RAIL)
* qp [https://github.com/LSSTDESC/qp](https://github.com/LSSTDESC/qp)

**Issue Tracker:** Using _GitHub Issues_ for issue tracking.

**Software Documentation:** Currently published to readthedoc.io
* RAIL [https://lsstdescrail.readthedocs.io/en/stable/index.html](https://lsstdescrail.readthedocs.io/en/stable/index.html)
* qp [https://qp.readthedocs.io/en/main/](https://qp.readthedocs.io/en/main/)

**Team Members:** Eric Charles, Olivia Lynn, Alex Malz, Drew Oldag, Sam Schmidt (Please expand this list as appropriate)

**Internal Team Wiki:** To be added.

***

**Current / Recent Efforts:**

LINCC-Frameworks primary focus is expanding the utility of the exist codebase to make it easy for the DESC community and others to use the tools. With that as our guide, we've selected the following projects initially.

* Introduction of new metrics - Specifically we've implemented the Brier metric.

* Code organization - We've worked to clearly delineate the responsibilities of the packages in the ecosystem, and organized the code as a result. Doing so will make it easier for future users, especially those outside of DESC, to understand where to introduce new pipeline stages, estimation models, or metrics. 

* Updated and introducing usable examples - The set of Jupyter notebooks that were originally created to showcase the use of RAIL and qp have aged and are become more challenging to run and maintain. In the interest of developing a broad user base, we're working to update the documentation, and create smaller, more stable Jupyter notebook-based examples.

***


**References:**
* [Evaluation of probabilistic photometric redshift estimation approaches for The Rubin Observatory Legacy Survey of Space and Time (LSST)](https://ui.adsabs.harvard.edu/abs/2020MNRAS.499.1587S/abstract) by Schmidt _et. al._ (2018)