## Running mtSet

Once the genetic relatedness matrix, the splitting

     ./mtSet_analyze --bfile $BFILE --cfile $CFILE --pfile $PFILE --nfile $NFILE --wfile $WFILE --minSnps 4 --outdir $OUTDIR --start_wnd 0 --end_wnd 5

where
* _bfile_ is the base name of of the binary bed file (bfile.bed,bfile.bim,bfile.fam are required).
* _cfile_ is the base name of the covariance matrix file. The script requires the files: cfile.cov, containing the the genetic relatedness matrix and cfile.cov.id, containing the corresponding sample identifiers.
* _pfile_ is the base name of the phenotype file. The script requires the files nfile.phe containing the phenotype data.
* _nfile_ is the base name of the null model file. The script requires the files nfile.p0 containing the optimal null model parameters.
* _wfile_ is the base name of the file containing the windows to be considered in the set test. The script requires the file wfile.wnd.
* outfile Each window is stored in one line having the following format: index, chromosome, start position, stop position, index of startposition and number of SNPs.
* _plot_windows_  if the flag is set, a histogram over the number of markers within a window is generated and saved as wfile.pdf.

### Merging the preprocessing steps

Here, we provided the commands to execute the three preprocessing operations individually. However, it is also possible to combine all three steps in a single command:

    ./mtSet_preprocess --compute_covariance --fit_null --precompute_windows ...