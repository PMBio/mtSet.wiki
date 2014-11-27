# Tutorial

## Preprocessing

Before getting started, we have to compute the sample-to-sample genetic covariance matrix, assign the markers to windows and estimate the trait-to-trait covariance matrices on the null model.

### Computing the Covariance Matrix
The covariance matrix can be pre-computed by using plink, either using the standard plink software or using our python interface to it:

     python preprocess.py --compute_covariance --plink_path plink_path  --bfile bfile --sim_type sim_type --cfile cfile

where
* _plink_path_ (default: plink) is a pointer to the [plink software](https://www.cog-genomics.org/plink2) (Version 1.9 or greater must be installed).
* _bfile_ is the name of of the binary bed file (bfile.bed,bfile.bim,bfile.fam are required).
* _sim_type_ is the type of the similiary matrix being computed. Currently, "IBS" (Identity-By-State) and "RRM" (realized relationship matrix) are supported. By default, the RRM kernel is used.
* _cfile_ is the name of the output file. If none is specified, the covariance matrix will be written to bfile.cov in the current folder. If a filename is specified, the suffix .cov is automically added. The identifiers of the individuals are written to the file cfile.cov.id, located in the same folder as the .cov-file.

### Fitting the null model
To efficiently apply mtSet, it is neccessary to compute the null model beforehand. This can be done with the following command:

     python preprocess.py --fit_null --bfile bfile --cfile cfile --nfile nfile --pfile pfile

where
* _bfile_ is the name of of the binary bed file (bfile.bed,bfile.bim,bfile.fam are required).
* _cfile_ is the name of the covariance file (cfile.cov).
* _nfile_ is the name of the output file. The estimated parameters are saved in nfile.p0, the trait-to-trait genetic covariance matrix in nfile.cg0 and the trait-to-trait residual covariance matrix in nfile.cn0.
* _pfile_ is the name of the phenotype file. 

### Precomputing the windows
For applying our set test, the markers have to be assigned to windows. We provide a method that splits the genome in windows of fixed sizes:

    python preprocess.py --precompute_windows --bfile bfile --wfile wfile --window_size window_size --plot_windows 

where
* _bfile_ is the name of of the binary bed file (bfile.bim is required).
* _window_size_ is the size of the window (in basepairs). The default value is 100kb.
* _wfile_ is the name of the output file. If not specified, the file is saved as bfile.window_size.wnd in the current folder. Each window is stored in one line having the following format: index, chromosome, start position, stop position, index of startposition and number of SNPs.
* _plot_windows_  if the flag is set, a histogram over the number of markers within a window is generated and saved as wfile.pdf.

### Merging the preprocessing steps

Here, we provided the commands to execute the three preprocessing operations individually. However, it is also possible to combine all three steps in a single command:

    python preprocess.py --compute_covariance --fit_null --precompute_windows ...



