# Example Usage

In the following, we give a brief example on how to use mtSet. As a case study, we use the genotypes from the 1000 project (Phase1, 1092 individuals, restricted to chromosome 22)[1] and simulated phenotypes.

All commands can be found in _demos_. The commands for getting the data only can be run using the file _demos/get_data.sh_.
ALl steps concerning the data analysis are executed when running the script _demos/run_mtSet.sh_.
_demos/run_all.sh_ runs both the scripts consecutively.
In the following, we give a short summary of the individual steps.

Download genotype data

    wget http://www.ebi.ac.uk/~casale/1000G_chr22.zip
    mkdir ./../data
    unzip 1000G_chr22.zip -d ./../data
    rm 1000G_chr22.zip

Go to the bin folder, create the output folder, set the filenames and parameters:

    mkdir out
    BFILE=./../data/1000G_chr22/chrom22
    CFILE=./out/chrom22
    PFILE=./out/pheno
    WFILE=./out/windows
    NFILE=./out/null
    WSIZE=10000
    OUTDIR=./out/results
    OUTFILE=./out/final

Generating covariance matrix:

    ./mtSet_preprocess --compute_covariance --bfile $BFILE --cfile $CFILE 

Simulating phenotype:

    ./mtSet_simPheno --bfile $BFILE --cfile $CFILE --pfile $PFILE

Fitting the null model:

    ./mtSet_preprocess --precompute_windows --fit_null --bfile $BFILE --cfile $CFILE --pfile $PFILE --wfile $WFILE --nfile $NFILE --window_size $WSIZE --plot_windows 

Running the analysis on the true genotypes:

    ./mtSet_analyze --bfile $BFILE --cfile $CFILE --pfile $PFILE --nfile $NFILE --wfile $WFILE --minSnps 4 --outdir $OUTDIR --start_wnd 0 --end_wnd 5
    ./mtSet_analyze --bfile $BFILE --cfile $CFILE --pfile $PFILE --nfile $NFILE --wfile $WFILE --minSnps 4 --outdir $OUTDIR --start_wnd 5 --end_wnd 10

Running the analysis on permuted genotypes:

    for i in `seq 0 1`;
    do
    ./mtSet_analyze --bfile $BFILE --cfile $CFILE --pfile $PFILE --nfile $NFILE --wfile $WFILE --minSnps 4 --outdir $OUTDIR --start_wnd 0 --end_wnd 5 --perm $i
    ./mtSet_analyze --bfile $BFILE --cfile $CFILE --pfile $PFILE --nfile $NFILE --wfile $WFILE --minSnps 4 --outdir $OUTDIR --start_wnd 5 --end_wnd 10 --perm $i
    done

Postprocessing:

    ./mtSet_postprocess --resdir $OUTDIR --outfile $OUTFILE 


***
[1]: Genomes Project, C. et al. An integrated map of genetic variation from 1,092 human genomes. _Nature_ **491**, 56-65 (2012).