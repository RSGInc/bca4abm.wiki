  - Install [Anaconda Python 2.7](https://www.continuum.io/downloads). It is easier to install Anaconda Python 2.7 then to build up your own Python install + the scientific computing libraries required by bca4abm.  Anaconda comes with:
    - [numpy](http://numpy.org) - matrix library  
    - [pandas](http://pandas.pydata.org) - data table library  
    - [pyyaml](http://pyyaml.org/wiki/PyYAML)  
    - [tables](http://www.pytables.org/) which requires [h5py](http://www.h5py.org/) which requires [cython] 
 (http://cython.org/)
    * [numexpr](https://github.com/pydata/numexpr)
  - Create and Activate an Anaconda environment (basically a Python install just for this project)
    - Run ```conda create -n bca4abmtest python=2.7```
    - Run ```activate bca4abmtest``` to make this Python environment active.  You can re-use the environment on a later date by re-activating it.  
  - Get and install other required libraries, which can be found on the [Python Package Index](https://pypi.python.org/pypi).  Run the following command on the activated conda Python environment: `pip install <packagename>` for each package.
    - [orca](https://synthicity.github.io/orca) - the application orchestration tool (i.e. the module runner)
    - [toolz](http://toolz.readthedocs.org/en/latest)
    - [zbox](https://github.com/jiffyclub/zbox)
    - [openmatrix](https://pypi.python.org/pypi/OpenMatrix/0.2.3) - OMX library
  - Get and install the bca4abm package
    - Clone the repo to your machine
    - Change directory to the bca4abm repository folder
    - Install as a package in the activated conda environment with ``python setup.py develop``