# Postprocessing

After having run mtSet, the result files need to be merged and the p-values to be estimated. 
This can be done by the following command:

    ./mtSet_postprocess --resdir resdir --outfile outfile --tol tol

where 
* _resdir_ is a pointer to the folder containing the result files of the analysis
* _outfile_ is the name of the output file.
* _tol_