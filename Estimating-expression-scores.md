Here, we describe how to estimate expression scores from either [individual-level gene expression data](#ind) or from [eQTL summary statistics](#sum). We highly recommend estimating expression scores from only individual-level data for small gene expression data sets (<1000 samples).

## <a id="ind"></a>Individual-level gene expression data

The following command should be used to estimate expression scores from individual-level gene expression data:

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
1. `GENE`: Gene name
2. `GENE_SYMBOL`: Gene symbol (can be identical to gene name)
3. `CHR`: Chromosome number of gene
4. `GENE_COORD`: Chromosomal coordinate of gene midpoint. 
5. 5th column onwards: Gene expression values with column name corresponding to sample name

To specify these columns by index, set the `--columns [COLUMNS]` argument with 1-based column indices (separated by commas, e.g. `1,2,3,4,5`) of the five columns in the order listed above. If `--columns` is not set, then MESC will assume that the first four columns of the matrix correspond to the four columns listed above, while the 5th column onward corresponds to expression levels with column names as sample names. 


**3**. `--bfile [BFILE]` specifies the prefix for the genotype file in PLINK .bed/.bim/.fam format. PLINK will append .bed/.bim/.fam to the file prefix. The genotype names in the .fam file must match the sample names in the column header of the gene expression matrix. Alternatively, if the genotypes are split across chromosomes, then `--bfile-chr` can be specified instead of `--bfile`, in which the chromosome number will appended to the end of the file prefix. If the chromosome number is in the middle of the filename, you can tell MESC where to insert the chromosome number by using an @ symbol. Note that this is the same convention as used by [LD Score Regression](https://github.com/bulik/ldsc) for reading files split across chromosomes.

Example 1: `--bfile-chr bfile_prefix` will read bfile_prefix1[.bed/.bim/.fam] ... bfile_prefix22[.bed/.bim/.fam]

Example 2: `--bfile-chr bfile_@_prefix` will read bfile_1_prefix[.bed/.bim/.fam] ... bfile_22_prefix[.bed/.bim/.fam]

**4**. `--out [EXPSCORE_OUT]` specifies the output file prefix. If `--bfile-chr` is specified, then the chromosome number will be appended to the output name.

## <a id="sum"></a>eQTL summary statistics

The following command should be used to estimate expression scores from eQTL summary statistics:

`./run_mesc.py --compute-expscore-sumstat --eqtl-sumstat [EQTL_SUMSTAT] --out [EXPSCORE_OUT] --columns [COLUMNS]`

### Required input 
**1**. `--eqtl-sumstat [EQTL_SUMSTAT]` specifies the whitespace-delimited eQTL summary statistic file. An example is shown below: 

```
GENE	GENE_SYMBOL	GENE_COORD	SNP	CHR	SNP_COORD	N	Z
ENSG00000156869	FRRS1	100203223	rs10875231	1	100000012	26569	1.5222
ENSG00000156869	FRRS1	100203223	rs6678176	1	100000827	26569	1.5491
ENSG00000156869	FRRS1	100203223	rs78286437	1	100000843	26240	0.5058
...
ENSG00000173614	NMNAT1	10024522	rs1237370	1	10000400	14165	-2.8475
ENSG00000173614	NMNAT1	10024522	rs114880362	1	10000804	1431	0.4713
ENSG00000173614	NMNAT1	10024522	rs60132751	1	10001401	11496	-4.4014
```

The columns correspond to the following data:
1. `GENE`: Gene name
2. `GENE_SYMBOL`: Gene symbol (can be identical to gene name)
3. `GENE_COORD`: Chromosomal coordinate of gene midpoint. 
4. `SNP`: SNP ID
5. `CHR`: Chromosome number of SNP
6. `SNP_COORD`: Chromosomal coordinate of SNP
7. `N`: Sample size of eQTL study (may differ by SNP)
8. `Z`: eQTL Z-score

To specify these columns by index, set the `--columns [COLUMNS]` argument with 1-based column indices (separated by commas, e.g. `1,2,3,4,5,6,7,8`) of the eight columns in the order listed above. If `--columns` is not set, then MESC will assume that the first eight columns of the matrix correspond to the eight columns listed above in that exact order.

**Important**: eQTL summary statistic file must be sorted by both chromosome and gene (so that eQTLs for a given gene are in a contiguous block in the file and likewise for eQTLs on a given chromosome). MESC will throw an error if the file is not sorted. 

**2**. `--out [EXPSCORE_OUT]` specifies the output file prefix. If the input eQTL summary statistic file contains eQTLs on multiple chromosomes, MESC will automatically split expression scores by chromosome and append the chromosome number to the output file prefix.
