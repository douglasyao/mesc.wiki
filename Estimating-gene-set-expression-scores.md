Here, we describe how to estimate expression scores for individual gene sets. These expression scores can then be used to compute h2med enrichment for the corresponding gene sets, which can be used to prioritize disease-relevant gene sets. This page also describes how to meta-analyze gene set expression scores over multiple tissues/conditions.

At the moment, this analysis is only available for individual-level genotypes and expression data (and not eQTL summary statistics). We do not recommend running this analysis with gene set with fewer than 200 genes, as this will result in very large standard errors. We also recommend only estimating gene set h2med enrichment for diseases with significantly nonzero total h2med, as h2med enrichment estimates are meaningless if h2med is 0. 

## Step 1. Estimate eQTL effect sizes

The following command should be used to estimate eQTL effect sizes: 

`./run_mesc.py --compute-expscore-indiv --plink-path [PLINK_PATH] --expression-matrix [EXP_MAT] --columns [COLUMNS] --exp-bfile [EXP_BFILE] --geno-bfile [GENO_BFILE] --chr [CHR] --out [OUTPUT_PREFIX] --est-lasso-only`

This is the exact same command as used in [Estimation of overall expression scores](https://github.com/douglasyao/mesc/wiki/Estimating-overall-expression-scores), so see that link for a description of all arguments. The only difference is that we set the flag `--est-lasso-only` because we do not need to estimate expression scores, only eQTL effect sizes using LASSO. 

If the user wishes to meta-analyze gene set expression scores over multiple tissues, then the above command should be run for each individual tissue/condition.

## Step 2. Estimate gene set expression scores

The following command should be used to estimate gene set expression scores from the files generated in the previous step:

`./gene_set_analysis.py --input-prefix [INPUT_PREFIX] --gene-sets [GENE_SETS] --bfile [BFILE] --chr [CHR]  --out [OUT]`

### Required input
**1**. `--input-prefix [INPUT_PREFIX]` specifies the output prefix used in the previous step. If meta-analyzing over multiple tissues, then `--input-prefix-meta [INPUT_PREFIX_META]` should be specified instead, which points to a file containing a list of output prefixes from the previous step. One prefix per line. These prefixes represent the conditions that we aim to meta-analyze over. 

**2**. `--gene-sets [GENE_SETS]` is a file containing gene sets. One gene set per line. The first column is the gene set name, while the remaining columns are gene names. For example:

```
GO_POSITIVE_REGULATION_OF_KINASE_ACTIVITY	ABL1	LRP8	PSEN1	TGFB3 ...
GO_NEURON_DEVELOPMENT	IGSF9	TSPO	LINGO4	KERA ...
GO_REGULATION_OF_CELL_ACTIVATION	PTPN2	GSN	TICAM1	DUSP22 ...
```

**3**. `--bfile [BFILE]` specifies the prefix for the genotype file containing samples that are ancestry-matched to the given GWAS of interest. We recommend using [1000 Genomes Phase 3](ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20130502) genotypes.  

**4**. `--chr [CHR]` specifies the chromosome number.

**5**. `--out [OUT]` specifies the output prefix. The chromosome number will be appended to the output name.

#### Optional input
**6**. `--genes [GENES]` is a file containing a list of genes to retain the analysis. One gene name per line. By default, all genes are retained.

**7**. `--batch-size [BATCH_SIZE]` indicates to analyze gene sets in batches of input size. Useful to save memory if many gene sets are present.

## Step 3: Estimate h2med
See [Estimating h2med](https://github.com/douglasyao/mesc/wiki/Estimating-h2med).





