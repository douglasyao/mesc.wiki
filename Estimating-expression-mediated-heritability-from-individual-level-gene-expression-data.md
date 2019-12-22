Here, we describe how to estimate expression-mediated heritability (h2med) from GWAS summary statistics and individual-level gene expression data. We highly recommend estimating h2med from individual-level gene expression data (as opposed to eQTL summary statistics) for small gene expression data sets (<1000 samples). This involves two steps:

## Step 1: Compute expression scores

The following command should be used to estimate expression scores:

`./run_mesc.py --compute-expscore-indiv --plink-path [PLINK_PATH] --expression-matrix [EXP_MAT] --bfile [BFILE] --out [EXPSCORE_OUT] --columns [COLUMNS]`

### Required input 
**1**. `--plink-path [PLINK_PATH]` specifies the path to the [PLINK](https://www.cog-genomics.org/plink/) executable.

**2**. `--expression-matrix [EXP_MAT]` specifies the whitespace-delimited gene-by-sample expression matrix that must contain certain gene data. An example is shown below: 

```
GENE	GENE_SYMBOL	CHR	GENE_COORD	HG00096	HG00097	HG00099	HG0010
ENSG00000183814	ENSG00000183814	1	226497570	9.324	2.476	2.109	3.237
ENSG00000163207	ENSG00000163207	1	152881021	2.319	1.164	3.214	3.350
ENSG00000228449	ENSG00000228449	1	179070798	0.947	1.207	0.731	0.845
```

The columns correspond to the following data:
* GENE: Gene name
* GENE_SYMBOL: Gene symbol (can be identical to gene name)
* CHR: Chromosome number of gene
* GENE_COORD: Chromosomal coordinate of gene midpoint. 
* 5th column onwards: Gene expression values with column name corresponding to sample name

To specify these columns by index, set the `--columns [COLUMNS]` argument with 1-based column indices (separated by commas, e.g. `1,2,3,4,5`) of the five columns in the order listed above. If `--columns` is not set, then MESC will assume that the first four columns of the matrix correspond to the four columns listed above, while the 5th column onward corresponds to expression levels with column names as sample names. 


**3**. `--bfile [BFILE]` specifies the prefix for the genotype file in PLINK .bed/.bim/.fam format. PLINK will append .bed/.bim/.fam to the file prefix. The genotype names in the .bim file must match the sample names in the columns of the gene expression matrix. Alternatively, if the genotypes are split across chromosomes, then `--bfile-chr` can be specified instead of `--bfile`, in which the chromosome number will appended to the end of the file prefix. If the chromosome number is in the middle of the filename, you can tell MESC where to insert the chromosome number by using an @ symbol. Note that this is the same convention as used by [LD Score Regression](https://github.com/bulik/ldsc) for reading files split across chromosomes.

Example 1: `--bfile-chr bfile_prefix` will read bfile_prefix1[.bed/.bim/.fam] ... bfile_prefix22[.bed/.bim/.fam]

Example 2: `--bfile-chr bfile_@_prefix` will read bfile_1_prefix[.bed/.bim/.fam] ... bfile_22_prefix[.bed/.bim/.fam]

**4**. `--out [EXPSCORE_OUT]` specifies the output file prefix. If `--bfile-chr` is specified, then the chromosome number will be appended to the output name.


## Step 2: Estimate h2med

The following command should be used to estimate h2med:

`./run_mesc.py --h2med [SUMSTAT_FILE] --exp [EXPSCORE_OUT] --out [OUT]`

### Required input 
**1**. `--h2med [SUMSTAT_FILE]` specifies the GWAS summary statistic file in [.sumstats](https://github.com/bulik/ldsc/wiki/Summary-Statistics-File-Format) file format. We recommend using the `munge_sumstats.py` script (part of [LD Score Regression](https://github.com/bulik/ldsc)) to convert to this format.

**2**. `--exp [EXPSCORE_OUT]` specifies the prefix for expression scores. Alternatively, if expression scores are split across chromosomes, then `--exp-chr` can be specified instead of `--exp` using the same notation as `--bfile-chr` (see above).

**3**. `--out [OUT]` specifies the output prefix. 
