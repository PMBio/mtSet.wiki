## Phenotype Simulator

Our software package also includes a command-line simulator that allows to generate phenotypes with a wide range of different genetic architectures. In brief, the simulator assumes a linear-additive model, considering the contribution of a randomly selected (causal) genetic region for the set component, polygenic background effects from all remaining genome-wide variants, a contribution from unmeasured factors and iid observation noise. For a detailed description of the simulation procedure, we refer to the Supplementary Methods. 

The simulator requires as input the genotypes and the relatedness component:

    python simulate_pheno.py --bfile bfile --cfile cfile --pfile pfile

where
* _bfile_ is the name of of the binary bed file (bfile.bed,bfile.bim,bfile.fam are required).
* _cfile_ is the name of the covariance matrix file (cfile.cov,cfile.cov.id are required). If none is specified, the covariance matrix is expected to be in the current folder, having the same filename as the bed file. 
* _pfile_ is the name of the output file (pfile.phe,pfile.region). The file pfile.phe contains the phenotypic values (each sample is saved in one row, each trait in one column). The file pfile.region contains the randomly selected causal region (chromsom, start position, end position). 
If pfile is not specified, the files are saved in the current folder having an automatic generated filename containing the bed filename and the values of all simulation parameters.

By changing the following parameters

_--seed_ (default: 0, int)

_--nTraits_ (default:4, int)

_--windowSize_ (default:1.5e4, int)

_--vTotR_ (default:01, float)

_--nCausalR_ (default=10, int)

_--pCommonR_ (default=0.8, float)

_--vTotBg_ (default=0.4, float)

_--pHidden_ (default=0.6, float)

_--pCommon_ (default=0.8, float)



different genetic architectures can be simulated and, in particular, the simulation experiments of our paper can be reproduced.



