# Example Usage

In the following, we give a brief example on how to use mtSet. As a case study, we use the genotypes from the 1000 project (Phase1, 1092 individuals, restricted to chromosome 22)[1] and simulated phenotypes.
The genotypes can be found in _data/1000G_chrom22_.

Go to the bin folder and create the output folder:

    mkdir out

Generating covariance matrix:

    ./mtSet_preprocess --compute_covariance --bfile ./../data/1000G_chr22/chrom22 --cfile out/chrom22 --sim_type RRM

Simulating phenotype:

    ./mtSet_simPheno --bfile ./../data/1000G_chr22/chrom22 --cfile out/chrom22 --pfile out/pheno

Fitting the null model:

    ./mtSet_preprocess --fit_null --bfile data/1000G_chr22/chrom22 --cfile out/chrom22 --pfile out/pheno.sim.phe --nfile out/null.sim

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