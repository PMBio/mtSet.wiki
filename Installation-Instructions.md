# Installation Instructions


## Requirements

mtSet requires Python 2.7 with scipy, h5py, numpy, pylab.

We suggest also installing [Plink 1.9](https://www.cog-genomics.org/plink2), which is used by mtSet to efficiently calculate the genetic relatedness matrix from bed genotype files. If Plink 1.9 is not found, mtSet uses a slower python implementation to calculate the relatedness matrix.

## Installation

The repository can be cloned using git

    git clone https://github.com/PMBio/mtSet.git
    
mtSet can be run from the command line using the scripts in _mtSet_/_bin_ in a portable manner as shown in the [tutorial](https://github.com/PMBio/mtSet/wiki/Tutorial).

mtSet can be also installed by using the _setup.py_ file.

## Operating system

mtSet has been tested on Mac Os X and Linux. If you have any trouble installing it, please contact us.

## How to use mtSet

Please find instructions and examples in the [tutorial](https://github.com/PMBio/mtSet/wiki/Tutorial).