This codebase contains a set of routines and utilities for fitting
surface, atmosphere and instrument models to imaging spectrometer data.
It is written primarily in Python, with JSON format configuration files
and some dependencies on widely-available numerical and scientific
libraries such as scipy, scikit-learn, and numba. It is designed for
maximum flexibility, so that users can swap in and evaluate model
components based on different radiative transfer models (RTMs) and
various statistical descriptions of surface, instrument, and atmosphere.
It can run on individual radiance spectra in text format, or imaging
spectrometer data cubes.

The subdirectories contain:

  - data/ - shared data files
  - docs/ - documentation
  - examples/ - example runs packaged with input data and configuration
    files
  - isofit/ - the main Python codebase, with the top-level program
    isofit.py
  - utils/ - general purpose utilities and routines for the advanced
    user
  - tests/ - unit tests for use by pytest

If you use ISOFIT in your research or production, we ask that you cite
the precursor publication:

> Thompson, David R., Vijay Natraj, Robert O. Green, Mark C. Helmlinger,
> Bo-Cai Gao, and Michael L. Eastwood. "Optimal estimation for imaging
> spectrometer atmospheric correction." Remote Sensing of Environment
> 216 (2018): 355-373.

## Installation Instructions

### From Github

The code repository, development branches, and user community are found
on [GitHub](https://github.com/davidraythompson/isofit). To install:

1.  Download or clone the git repo located at
    <https://github.com/davidraythompson/isofit>.
2.  Install the ISOFIT dependencies using pip

<!-- end list -->

``` sourceCode 
python3 -m pip install scipy
python3 -m pip install numba
python3 -m pip install matplotlib
python3 -m pip install scikit-learn
python3 -m pip install spectral
python3 -m pip install pytest 
python3 -m pip install pep8 
python3 -m pip install xxhash
```

3.  Make sure the isofit/ and utils/ subdirectories are in your Python
    path like
this:

<!-- end list -->

``` sourceCode 
export PYTHONPATH="${PYTHONPATH}:/path/to/isofit/isofit:/path/to/isofit/utils"
```

### From PyPI

Also, the latest release is always hosted on
[PyPI](https://pypi.python.org/pypi/isofit), so if you have
<span class="title-ref">pip</span> installed, you can install ISOFIT
from the command line with

``` sourceCode 
pip install isofit
```

This will install the "isofit" package into your environment as well as
its dependencies.

## Quick Start using MODTRAN 6.0

This quick start presumes that you have an installation of the MODTRAN
6.0 radiative transfer model. This is the preferred radiative transfer
option if available, though we have also included an interface to the
open source LibRadTran RT code. Other open source options and neural
network emulators will be integrated in the future.