# A community-wide photo-z framework

**Overview:** LINCC Frameworks is helping Rubin extragalactic science users with photometric redshift (photo-z) infrastructure needs by expanding [RAIL](https://github.com/LSSTDESC/RAIL) and [qp](https://github.com/LSSTDESC/qp), publicly developed toolkits providing end-to-end estimation and stress-testing infrastructure. The initial focus has been to enhance the extensibility of metrics with which to evaluate probabilistic photo-z estimates.

Our long term goal is to ensure that RAIL and qp are usable by a broad community beyond the current scope of the [Dark Energy Science Collaboration (DESC)](https://lsstdesc.org/) in which these codes were initiated.  

***

**Code Repository:**
* RAIL [https://github.com/LSSTDESC/RAIL](https://github.com/LSSTDESC/RAIL)
* qp [https://github.com/LSSTDESC/qp](https://github.com/LSSTDESC/qp)

**Issue Tracker:** Using _GitHub Issues_ for issue tracking.

**Software Documentation:** Currently published to readthedoc.io
* RAIL [https://lsstdescrail.readthedocs.io/en/stable/index.html](https://lsstdescrail.readthedocs.io/en/stable/index.html)
* qp [https://qp.readthedocs.io/en/main/](https://qp.readthedocs.io/en/main/)

**Team Members:** Olivia Lynn, Alex Malz, Drew Oldag, Max West, and [the entire RAIL Team](https://github.com/LSSTDESC/RAIL/graphs/contributors)

**Internal Team Wiki:** To be added.

***

**Current / Recent Efforts:**

LINCC Frameworks' primary focus is expanding the utility of the existing codebase to provide functionality needed by the broader Rubin extragalactic community and to make it easy to use the tools. With that as our guide, we've selected the following projects initially.

* Introduction of new metrics and point estimates - Specifically we've implemented the Brier metric and a risk-based point estimate.

* Code organization - We've worked to clearly delineate the responsibilities of the packages in the ecosystem and reorganized the code as a result. Doing so will make it easier for future users, especially those outside of DESC, to understand how to contribute new pipeline stages, estimation models, and evaluation metrics. 

* Updating usage demos and completing documentation - The set of Jupyter notebooks that were originally created to showcase the use of RAIL and qp have aged and become more challenging to run and maintain. In the interest of developing a broad user base, we're working to flesh out and update the documentation and to create smaller, more stable Jupyter notebook-based demos.

***


**References:**
* [Photometric redshifts for Hyper Suprime-Cam Subaru Strategic Program Data Release 1](https://academic.oup.com/pasj/article/70/SP1/S9/4494086) by Tanaka _et al._ (2018)
* [Approximating Photo- z PDFs for Large Surveys](http://stacks.iop.org/1538-3881/156/i=1/a=35) by Malz & Marshall _et al._ (2018)
* [Evaluation of probabilistic photometric redshift estimation approaches for The Rubin Observatory Legacy Survey of Space and Time (LSST)](https://ui.adsabs.harvard.edu/abs/2020MNRAS.499.1587S/abstract) by Schmidt & Malz _et al._ (2020)