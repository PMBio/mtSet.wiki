# Tutorial

## Preprocessing

### Computing the Covariance Matrix
The covariance matrix can be pre-computed by using plink, either using the standard plink software or using our python interface to it:

     python preprocess.py --compute_covariance --plink_path plink_path  --bfile bfile --sim_type sim_type --cfile cfile

where
* _plink_path_ (default: plink) is a pointer to the [plink software](https://www.cog-genomics.org/plink2) (Version 1.9 or greater must be installed).
* _bfile_ is the name of of the binary bed file (bfile.bed,bfile.bim,bfile.fam are required).
* _sim_type_ is the type of the similiary matrix being computed. Currently, "IBS" (Identity-By-State) and "RRM" (realized relationship matrix) are supported. By default, the RRM kernel is used.
* _cfile_ is the name of the output file. If none is specified, the covariance matrix will be written to bfile.cov in the current folder. If a filename is specified, the suffix .cov is automically added. The identifiers of the individuals are written to the file cfile.cov.id, located in the same folder as the .cov-file.

### Fitting the null model


### Precomputing the windows
For applying our set test, the markers have to be assigned to windows. We provide a method that splits the genome in windows of fixed sizes:

    python preprocess.py --precompute_windows --bfile bfile --wfile wfile --window_size window_size --plot_windows plot_windows 

where
* _bfile_ is the name of of the binary bed file (bfile.bim is required).
* _window_size_ is the size of the window (in basepairs). The default value is 100kb.
* _wfile_ is the name of the output matrix. If not specified, the file is saved as bfile.window_size.wnd in the current folder. Each window is stored in one line having the following format:

| Index        | Chromosome          | Start Position   | Stop Position   | Index of Startposition  |   Number of SNPs |
| ------------- |:-------------:| :-------------:| :-------------: |:-------------:| :-------------:|

