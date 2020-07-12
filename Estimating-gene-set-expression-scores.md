Here, we describe how to estimate expression scores for individual gene sets. These expression scores can then be used to compute h2med enrichment for the corresponding gene sets, which can be used to prioritize disease-relevant gene sets. Gene set expression scores can be computed from [individual-level gene expression data](#ind) or from [eQTL summary statistics](#sum). 

This page also describes how to meta-analyze gene set expression scores over multiple tissues/conditions from individual-level gene expression data. If you would like to meta-analyze gene set expression scores over multiple tissues/conditions from eQTL summary statistics, please separately meta-analyze eQTL summary statistics (using e.g. inverse variance weighting or your choice of meta-analysis procedure), then compute gene set expression scores from this set of meta-analyzed eQTL summary statistics as if they come from a single tissue/condition.

**Important**: We do not recommend running this analysis with gene set with fewer than 200 genes, as this will result in very large standard errors. Also, before running this analysis, please check that your disease of interest has significantly nonzero total h2med, otherwise h2med enrichment estimates will be meaningless.

# <a id="ind"></a>Individual-level gene expression data

Here, we describe how to estimate expression scores from individual-level gene expression data, as well as how to meta-analyze these expression scores over multiple tissues/conditions.

## Step 1. Estimate eQTL effect sizes

The following command should be used to estimate eQTL effect sizes: 

`./run_mesc.py --compute-expscore-indiv --plink-path [PLINK_PATH] --expression-matrix [EXP_MAT] --columns [COLUMNS] --exp-bfile [EXP_BFILE] --geno-bfile [GENO_BFILE] --chr [CHR] --out [OUTPUT_PREFIX] --est-lasso-only`

This is the exact same command as used in [Estimation of overall expression scores](https://github.com/douglasyao/mesc/wiki/Estimating-overall-expression-scores), so see that link for a description of all arguments. The only difference is that we set the flag `--est-lasso-only` because we do not need to estimate expression scores for individual tissues/conditions, only eQTL effect sizes using LASSO.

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

# <a id="sum"></a>eQTL summary statistics

The following command should be used to estimate gene set expression scores from eQTL summary statistics: 

`./run_mesc.py --compute-expscore-sumstat --eqtl-sumstat [EQTL_SUMSTAT] --columns [COLUMNS] --gene-sets [GENE_SETS] --out [EXPSCORE_PREFIX] `

This is the exact same command as used in [Estimation of overall expression scores](https://github.com/douglasyao/mesc/wiki/Estimating-overall-expression-scores), so see that link for a description of all arguments. The only difference here is that we specify an additional argument `--gene-sets [GENE_SETS]` containing gene sets. One gene set per line. The first column is the gene set name, while the remaining columns are gene names. For example:

```
GO_POSITIVE_REGULATION_OF_KINASE_ACTIVITY	ABL1	LRP8	PSEN1	TGFB3 ...
GO_NEURON_DEVELOPMENT	IGSF9	TSPO	LINGO4	KERA ...
GO_REGULATION_OF_CELL_ACTIVATION	PTPN2	GSN	TICAM1	DUSP22 ...
```




