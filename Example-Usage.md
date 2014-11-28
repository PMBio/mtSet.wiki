# Example Usage

In the following, we give a brief example on how to use mtSet. As a case study, we use the genotypes from the 1000 project (Phase1, 1092 individuals, restricted to chromosome 22)[1] and simulated phenotypes.
The genotypes can be found in _data/1000G_chrom22_.

Go to the bin folder and create the output folder:

    mkdir out

Generating covariance matrix:

    ./mtSet_preprocess --compute_covariance --bfile ./../data/1000G_chr22/chrom22 --cfile out/chrom22 --sim_type RRM

Simulating phenotype:

    python simulate_pheno.py --bfile data/1000G_chr22/chrom22 --cfile out/chrom22 --pfile out/pheno.sim

Fitting the null model:

    python preprocess.py --fit_null --bfile data/1000G_chr22/chrom22 --cfile out/chrom22 --pfile out/pheno.sim.phe --nfile out/null.sim

a


***
[1]: Genomes Project, C. et al. An integrated map of genetic variation from 1,092 human genomes. _Nature_ **491**, 56-65 (2012).