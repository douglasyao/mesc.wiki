Here, we describe how to meta-analyze expression scores across multiple tissues/conditions. 

At the moment, this option is only available for individual-level genotypes and expression values. If you would like to meta-analyze expression scores computed from eQTL summary statistics, please separately meta-analyze eQTL summary statistics (using e.g. inverse variance weighting or your choice of meta-analysis procedure), then [compute expression scores](https://github.com/douglasyao/mesc/wiki/Estimating-overall-expression-scores) from these meta-analyzed eQTL summary statistics as if they come from a single tissue/condition.

## Step 1: Estimate eQTL effect sizes in each individual condition

The following command should be used to estimate eQTL effect sizes in each individual condition: 

`./run_mesc.py --compute-expscore-indiv --plink-path [PLINK_PATH] --expression-matrix [EXP_MAT] --columns [COLUMNS] --exp-bfile [EXP_BFILE] --geno-bfile [GENO_BFILE] --chr [CHR] --out [OUTPUT_PREFIX] --est-lasso-only`

This is the exact same command as used in [Estimation of overall expression scores](https://github.com/douglasyao/mesc/wiki/Estimating-expression-scores), so see that link for a description of all arguments. The only difference is that we set the flag `--est-lasso-only` because we do not need to estimate expression scores, only eQTL effect sizes using LASSO. 

## Step 2: Meta-analyze expression scores across conditions

The following command should be used to meta-analyze expression scores across conditions from the files generated from the previous step:

`./meta_analyze_weights.py --input-prefixes [INPUT_LIST] --bfile [BFILE] --chr [CHR] --out [OUT]`

### Required input
**1**. `--input-prefixes [INPUT_LIST]` is a file containing a list of output prefixes from the previous step. One prefix per line. These prefixes represent the conditions that we aim to meta-analyze over.

**2**. `--bfile [BFILE]` specifies the prefix for the genotype file containing samples that are ancestry-matched to the given GWAS of interest. We recommend using [1000 Genomes Phase 3](ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20130502) genotypes.  

**3**. `--chr [CHR]` specifies the chromosome number.

**4**. `--out [OUT]` specifies the output prefix. The chromosome number will be appended to the output name.

#### Optional input
**5**. `--genes [GENES]` is a file containing a list of genes to retain the analysis. One gene name per line. By default, all genes are retained.

## Step 3: Estimate h2med
See [Estimating h2med](https://github.com/douglasyao/mesc/wiki/Estimating-h2med).