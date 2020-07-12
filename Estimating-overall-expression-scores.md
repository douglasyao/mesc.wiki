Here, we describe how to estimate expression scores from a single tissue/condition from either [individual-level gene expression data](#ind) or [eQTL summary statistics](#sum). In the process, we will also estimate the expression cis-heritability of each gene (using GCTA for individual-level data and and LD score regression for eQTL summary statistics). If your expression panel contains fewer than 1000 samples, we advise estimating expression scores from individual-level data rather than eQTL summary statistics, as they will be less noisy.

Both LD score regression and GCTA are included in the repository. We use a modified version of GCTA `gcta_nr_robust` (coded by Po-Ru Loh) that is more stable for data sets with small sample sizes. This version of GCTA only works on Linux.

We provide expression scores computed from GTEx v8 and eQTLGen (see [here](https://github.com/douglasyao/mesc/wiki/Download-GTEx-v8-expression-scores) to download). 

If you would like to compute expression scores meta-analyzed over multiple tissues/conditions, see [here](https://github.com/douglasyao/mesc/wiki/Estimating-overall-expression-scores-meta-analyzed-across-conditions).

If you would like to compute expression scores for individual gene sets, see [here](https://github.com/douglasyao/mesc/wiki/Estimating-gene-set-expression-scores).

# <a id="ind"></a>Individual-level gene expression data

The following command should be used to estimate expression scores from individual-level gene expression data:

`./run_mesc.py --compute-expscore-indiv --plink-path [PLINK_PATH] --expression-matrix [EXP_MAT] --columns [COLUMNS] --exp-bfile [EXP_BFILE] --geno-bfile [GENO_BFILE] --chr [CHR] --covariates [COVAR] --out [EXPSCORE_PREFIX]`

**Note**: This command will only estimate expression scores for one chromosome at a time, so it must be run for each chromosome separately.  

### Required input 
**1**. `--plink-path [PLINK_PATH]` specifies the path to the [PLINK](http://www.cog-genomics.org/plink/) executable.

**2**. `--expression-matrix [EXP_MAT]` specifies the whitespace-delimited gene-by-sample expression matrix. An example is shown below: 

```
GENE	CHR	GENE_COORD	HG00096	HG00097	HG00099	HG0010
ENSG00000183814	1	226497570	9.324	2.476	2.109	3.237
ENSG00000163207	1	152881021	2.319	1.164	3.214	3.350
ENSG00000228449	1	179070798	0.947	1.207	0.731	0.845
```

The columns correspond to the following data:
1. `GENE`: Gene name
2. `CHR`: Chromosome number of gene
3. `GENE_COORD`: Chromosomal coordinate of gene start or midpoint. Because we take a 1MB region around this point, the exact location isn't too important. 
4. 4th column onwards: Gene expression values with column name corresponding to sample name

The gene expression matrix must contain these columns. To specify these columns by index, set the `--columns [COLUMNS]` argument with 1-based column indices (separated by commas, e.g. `1,2,3,4`) of the four columns in the order listed above. If `--columns` is not set, then MESC will assume that the first three columns of the matrix correspond to the three columns listed above, while the 4th column onward corresponds to expression levels with column names as sample names. 

**3**. `--exp-bfile [EXP_BFILE]` specifies the prefix for the genotype file for the expression samples in PLINK .bed/.bim/.fam format. PLINK will append .bed/.bim/.fam to the file prefix. The sample names in the .fam file must match the sample names in the column header of the gene expression matrix. 

**4**. `--geno-bfile [GENO_BFILE]` specifies the prefix for the genotype file containing samples that are ancestry-matched to the given GWAS of interest in PLINK .bed/.bim/.fam format. PLINK will append .bed/.bim/.fam to the file prefix. We recommend using [1000 Genomes Phase 3](ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20130502) genotypes. 

**5**. `--chr [CHR]` specifies which chromosome to compute expression scores for. 

**6**. `--out [EXPSCORE_PREFIX]` specifies the output file prefix. The chromosome number will be appended to the output name.

#### Optional input
**7**. `--covariates [COVAR]` Gene expression covariates in the same format as input to PLINK [--covar](http://www.cog-genomics.org/plink/1.9/input#covar). Unless covariates are already regressed out of the phenotype, covariates should almost certainly be included.

**8**. `--est-lasso-only` indicates to only estimate eQTL effect sizes using LASSO and expression cis-heritability using REML. Expression scores will not be estimated. Use this option if you plan on meta-analyzing expression scores across multiple tissues/conditions, or if you plan on performing gene set analyses.

**9**. `--tmp [TMP]` indicates the directory to store temporary files (including GRMs for REML computation and cis-region genotype files for each gene). By default, this is set to `/tmp` in the same directory as the MESC files. 

**10**. `--keep [KEEP]` specifies a file with SNP names to include in expression score estimations (one SNP per line). By default, we retain all Hapmap3 SNPs.

# <a id="sum"></a>eQTL summary statistics

**Important**: This analysis should be performed with _all_ cis-eQTL summary statistics (including those that are non-significant). If you run this analysis using only significant cis-eQTL summary statistics, the output will be meaningless. 

The following command should be used to estimate expression scores from eQTL summary statistics:

`./run_mesc.py --compute-expscore-sumstat --eqtl-sumstat [EQTL_SUMSTAT] --columns [COLUMNS] --out [EXPSCORE_PREFIX] `

### Required input 
**1**. `--eqtl-sumstat [EQTL_SUMSTAT]` specifies the whitespace-delimited eQTL summary statistic file. An example is shown below: 

```
GENE	GENE_COORD	SNP	CHR	SNP_COORD	N	Z
FRRS1	100203223	rs10875231	1	100000012	26569	1.5222
FRRS1	100203223	rs6678176	1	100000827	26569	1.5491
FRRS1	100203223	rs78286437	1	100000843	26240	0.5058
...
NMNAT1	10024522	rs1237370	1	10000400	14165	-2.8475
NMNAT1	10024522	rs114880362	1	10000804	1431	0.4713
NMNAT1	10024522	rs60132751	1	10001401	11496	-4.4014
```

The columns correspond to the following data:
1. `GENE`: Gene name
2. `GENE_COORD`: Chromosomal coordinate of gene midpoint. 
3. `SNP`: SNP ID
4. `CHR`: Chromosome number of SNP
5. `SNP_COORD`: Chromosomal coordinate of SNP
6. `N`: Sample size of eQTL study (may differ by SNP)
7. `Z`: eQTL Z-score

The eQTL summary statistic file must contain these columns. To specify these columns by index, set the `--columns [COLUMNS]` argument with 1-based column indices (separated by commas, e.g. `1,2,3,4,5,6,7`) of the seven columns in the order listed above. If `--columns` is not set, then MESC will assume that the first seven columns of the matrix correspond to the seven columns listed above in that exact order.

**Important**: eQTL summary statistic file must be sorted by both chromosome and gene (so that eQTLs for a given gene are in a contiguous block in the file and likewise for eQTLs on a given chromosome). MESC will throw an error if the file is not sorted. 

**2**. `--out [EXPSCORE_PREFIX]` specifies the output file prefix. If the input eQTL summary statistic file contains eQTLs on multiple chromosomes, MESC will automatically split expression scores by chromosome and append the chromosome number to the output file prefix.

## Output files
Both `--compute-expscore-indiv` and `--compute-expscore-sumstat` will output the following five types of files: 

### `.expscore`
This file contains expression scores with the following columns: 
1. `CHR`: Chromosome number
2. `SNP`: SNP ID
3. `BP`: SNP chromosomal position
4. Remaining columns: expression scores stratified across gene bins, with gene bin names as column headers. At the minimum, genes must be stratified into 5 quintiles by the magnitude of their expression cis-heritability (this is done to avoid bias in resulting estimates of overall h2med). Both `--compute-expscore-indiv` and `--compute-expscore-sumstat` will stratify genes into 5 expression cis-heritability bins by default. 

An example is shown below:
```
CHR	SNP	BP	Cis_herit_bin_1	Cis_herit_bin_2	Cis_herit_bin_3	Cis_herit_bin_4	Cis_herit_bin_5
1	rs3094315	752566	0.2045765146	0.8113512919	2.3580475010	0.1907324576	9.4079060546
1	rs3131972	752721	0.2044082364	0.8092119174	2.3432506862	0.1885541655	9.3469416713
1	rs3131969	754182	0.1707590440	0.7641630847	1.7814893639	0.2388102240	7.1041112653
```

### `.gannot`
This gene annotation file contains the following columns:
1. `Gene`: Gene name
2. Remaining columns: 0 or 1 indicating membership in gene bins, with gene bin names as column headers.

An example is shown below: 
```
Gene	Cis_herit_bin_1	Cis_herit_bin_2	Cis_herit_bin_3	Cis_herit_bin_4	Cis_herit_bin_5
MTND1P23	0	1	0	0	0
MTND2P28	1	0	0	0	0
hsa-mir-6723	0	0	1	0	0
```

### `.G`
This file contains the number of genes in each gene category. An example is shown below:
```
4122 4123 4122 4122 4123
```

### `.ave_h2cis`
This file contains the average expression cis-heritability of genes in each gene category. An example is shown below:
```
0.0124 0.0388 0.0686 0.1151 0.2848
```

### `.hsq`
This file is not directly used as input for estimation of h2med, unlike the previous four files. It contains expression cis-heritability estimates for each gene, obtained using GCTA for individual-level gene expression data and LD score regression for eQTL summary statistics. The file contains the following columns: 
1. `Gene`: Gene name
2. `Chrom`: Chromosome number
3. `h2cis`: Expression cis-heritability estimate
4. `h2cis_se`: Standard error of expression cis-heritability estimate
5. `h2cis_p`: P-value of expression cis-heritability estimate being > 0.

An example is shown below:
```
Gene	Chrom	h2cis	h2cis_se	h2cis_p
FRRS1	1	0.01473	0.00368	0.00003
NMNAT1	1	0.02395	0.00684	0.00023
AGL	1	0.03203	0.00523	0.00000
```








