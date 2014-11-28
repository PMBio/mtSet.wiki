## Running mtSet

Once the preprocessing step has been used to obtain the genetic relatedness matrix, to fit the null model and to identify the genetic regions to consider in the analysis, the set test can be run by the following analysis script:

     ./mtSet_analyze --bfile _bfile_ --cfile _cfile_ --pfile _pfile_ --nfile _nfile_--wfile _wfile_ --minSnps _minSnps_ -- --start_wnd _start_wnd_ --end_wnd _end_wnd_ outdir _odir_

where
* _bfile_ is the base name of of the binary bed file (bfile.bed,bfile.bim,bfile.fam are required).
* _cfile_ is the base name of the covariance matrix file. The script requires the files: cfile.cov, containing the the genetic relatedness matrix and cfile.cov.id, containing the corresponding sample identifiers.
* _pfile_ is the base name of the phenotype file. The script requires the files nfile.phe containing the phenotype data.
* _nfile_ is the base name of the null model file. The script requires the files nfile.p0 containing the optimal null model parameters.
* _wfile_ is the base name of the file containing the windows to be considered in the set test. The script requires the file wfile.wnd.
* _perm_ is the seed used when permuting the genotypes. If the option is not specified then no permutation is considered.
* _start_wnd_ is the index of the start window
* _end_wnd_ is the index of the end window
* _minSnps_ if set only windows containing at least _minSnps_ are considered in the analysis
* _odir_ is the directory where results are exported. The results are exported in the folder _odir_/_perm_ if a permutation seed has been set, otherwise in the folder _odir_/test. The output file is named _start_wnd__end_wnd_.res and contains results in the following format: window index, chromosome, start position, stop position, index of startposition, number of SNPs and log likelihood ratio.
* _plot_windows_ if the flag is set, a histogram over the number of markers within a window is generated and saved as wfile.pdf.