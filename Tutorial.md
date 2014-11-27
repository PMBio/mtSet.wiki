# Tutorial

## Preprocessing

### Computing the Covariance Matrix
The covariance matrix can be pre-computed by using plink, either using the standard plink software or using our python interface to it:


     python preprocess.py --compute_covariance --plink_path plink_path  --bfile bfile --sim_type sim_type --cfile cfile

where
* _plink_path_ (default: plink) is a pointer to the [plink software](https://www.cog-genomics.org/plink2) (Version 1.9 or greater must be installed).
* _bfile_ is the name of of the binary bed file (bfile.bed,bfile.bin,bfile.fam are required).
* _sim_type_ is the type of the similiary matrix being used. Currently, "IBS" (Identity-By-State) and "RRM" (realized relationship matrix) are supported. By default, the RRM kernel is used.
* _cfile_ is the name of the output file. If none is specified, the covariance matrix will be written to bfile.cov in the current folder. If a filename is specified, the suffix .cov is automically added. The identifiers of the individuals are written to the file cfile.cov.id, located in the same folder as the .cov-file.






### Fitting the null model


### Precomputing the windows


