## Running mtSet

Once the preprocessing step has been used to obtain the genetic relatedness matrix, to fit the null model and to identify the genetic regions to be considered in the analysis, the set test can be run by the following analysis script:

     ./mtSet_analyze --bfile bfile --cfile cfile --pfile pfile --nfile nfile --wfile wfile --ffile ffile --minSnps minSnps --start_wnd start_wnd --end_wnd end_wnd --resdir rdir --trait_idx traitIdx

where
* _bfile_ is the base name of of the binary bed file (_bfile_.bed,_bfile_.bim,_bfile_.fam are required).
* _cfile_ is the base name of the covariance matrix file. The script requires the files: _cfile_.cov containing the the genetic relatedness matrix, _cfile_.cov.id containing the corresponding sample identifiers, _cfile_.cov.eval and _cfile.cov.evec containing the eigenvalues and eigenvectors of the matrix. If _cfile_ is not set, the relatedness component is omitted from the model.
* _pfile_ is the base name of the phenotype file. The script requires the file _pfile_.phe containing the phenotype data.
* _nfile_ is the base name of the null model file. The script requires the file _nfile_.p0 containing the optimal null model parameters. If covariates are set, it also requires the file _nfile_.f0.
* _wfile_ is the base name of the file containing the windows to be considered in the set test. The script requires the file _wfile_.wnd.
* _ffile_ is the name of the file containing the covariates. Each covariate is saved in one column.
* _perm_ is the seed used when permuting the genotypes. If the option is not specified then no permutation is considered.
* _start_wnd_ is the index of the start window
* _end_wnd_ is the index of the end window
* _minSnps_ if set only windows containing at least _minSnps_ are considered in the analysis
* _rdir_ is the directory to which the results are exported. The results are exported in the folder _rdir_/_perm_ if a permutation seed has been set, otherwise in the folder _rdir_/test. The output file is named _start_wnd_end_wnd_.res and contains results in the following format: window index, chromosome, start position, stop position, index of startposition, number of SNPs and log likelihood ratio.
* _trait_idx_ can be used to specify a subset of the phenotypes. If more than one phenotype is selected, the phenotypes have to be seperated by commas. For instance _trait_idx_ 3,4 selects the phenotypes saved in the forth and fifth column (indexing starts with zero).

Notice that phenotypes are standardized prior to model fitting.