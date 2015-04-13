## Overview

_pychecktiff_ can validate a TIFF file either from a buffer or from a path.
Error and warning messages are returned if anything suspicious is detected.
_pycheckjpeg_ can be used as a standalone command-line tool and as a python library.

## Development

The latest stable release of _pychecktiff_ is version 1.0.0.
The development version is the latest available commit of the _master_ branch.

## Dependencies

_pycheckjpeg_ has been tested on Ubuntu 14.04 LTS and comes with the following package dependencies:

* __python-dev__
* __libtiff5-dev__

## Installation

Open a terminal and type the following commands:

    python setup.py build
    sudo python setup.py install