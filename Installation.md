## Install Dependencies
  1. [Anaconda Python 2.7](https://www.continuum.io/downloads) - it is easier to install Anaconda Python 2.7 then to build up your own Python install + the scientific computing libraries required by bca4abm.  Anaconda comes with:
* [numpy](http://numpy.org) - matrix library
* [pandas](http://pandas.pydata.org) - data table library
* [pyyaml](http://pyyaml.org/wiki/PyYAML)
* [tables](http://www.pytables.org/) which requires [h5py](http://www.h5py.org/) which requires [cython](http://cython.org/)
* [numexpr](https://github.com/pydata/numexpr)
  2. Pip install the remaining libraries, which can be found on the [Python Package Index](https://pypi.python.org/pypi).  To pip install, run the following command on the command line: `pip install <packagename>`
* [orca](https://synthicity.github.io/orca) - the application orchestration tool (i.e. the module runner)
* [toolz](http://toolz.readthedocs.org/en/latest)
* [zbox](https://github.com/jiffyclub/zbox)
* [openmatrix](https://pypi.python.org/pypi/OpenMatrix/0.2.3) - OMX library

## Clone the bca4abm repo to your machine
  - https://github.com/RSGInc/bca4abm.git

## Install bca4abm as a package
These steps needs to be done after making any revisions to the source code
  - Open a command line window in the example folder
  - install with ``python setup.py develop``
    - or 
  - Set the PYPATH variable in install_bca4abm.bat to the Anaconda install
  - Run [install_bca4abm.bat](https://github.com/RSGInc/bca4abm/blob/master/example_abm/install_bca4abm.bat)
