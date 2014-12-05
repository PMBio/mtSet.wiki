# Example Usage

In the following, we give a brief example on how to use mtSet. As a case study, we use the genotypes from the 1000 project (Phase1, 1092 individuals, restricted to chromosome 22)[1] and simulated phenotypes.

All commands can be found in _demos/run_mtSet.sh_.
In the following, we give a short summary of the individual steps.

Go to the bin folder, create the output folder, set the filenames and parameters:

    mkdir out
    BFILE=./../data/1000G_chr22/chrom22_subsample20_maf0.10 #specify here bed basename
    CFILE=./out/chrom22
    PFILE=./out/pheno
    WFILE=./out/windows
    NFILE=./out/null
    WSIZE=30000
    RESDIR=./out/results
    OUTFILE=./out/final

Generating covariance matrix:

    ./../mtSet_preprocess --compute_covariance --bfile $BFILE --cfile $CFILE 

Simulating phenotype:

    ./../mtSet/bin/mtSet_simPheno --bfile $BFILE --cfile $CFILE --pfile $PFILE --chrom 22 --minPos 1640000  --maxPos 17550000

Fitting the null model:

    ./../mtSet/bin/mtSet_preprocess --precompute_windows --fit_null --bfile $BFILE --cfile $CFILE --pfile $PFILE --wfile $WFILE --nfile $NFILE --window_size $WSIZE --plot_windows
 

Running the analysis on the true genotypes:

    ./../mtSet/bin/mtSet_analyze --bfile $BFILE --cfile $CFILE --pfile $PFILE --nfile $NFILE --wfile $WFILE --minSnps 4 --resdir $RESDIR --start_wnd 0 --end_wnd 100

Running the analysis on permuted genotypes:

    for i in `seq 0 10`;
    do
    ./../mtSet/bin/mtSet_analyze --bfile $BFILE --cfile $CFILE --pfile $PFILE --nfile $NFILE --wfile $WFILE --minSnps 4 --resdir $RESDIR --start_wnd 0 --end_wnd 100 --perm $i
    done

Postprocessing:

    ./../mtSet/bin/mtSet_postprocess --resdir $RESDIR --outfile $OUTFILE --manhattan_plot


***
[1]: Genomes Project, C. et al. An integrated map of genetic variation from 1,092 human genomes. _Nature_ **491**, 56-65 (2012).