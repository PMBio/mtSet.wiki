# Postprocessing

After having run mtSet, the result files need to be merged and the p-values to be estimated. 
This can be done by the following command:

    ./mtSet_postprocess --resdir resdir --outfile outfile --tol tol

where 
* _resdir_ is a pointer to the folder containing the result files of the analysis
* _outfile_ is the prefix of the two output files. outfile.perm lists the test statistics (first column) and p-values (second column) of the permutated windows. outfile.test contains the (index, chromosome, start position, stop position, SNP index, number of SNPs, test statistics and p-value) of each window. Each window is saved in one row.
* _tol_