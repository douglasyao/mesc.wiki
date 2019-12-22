Here, we describe how to estimate expression-mediated heritability (h2med) from GWAS summary statistics and eQTL summary statistics. We highly recommend estimating h2med from individual-level gene expression data (as opposed to eQTL summary statistics) for small gene expression data sets (<1000 samples). 

## Step 1: Compute expression scores

The following command should be used to estimate expression scores:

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
* GENE: Gene name
* GENE_SYMBOL: Gene symbol (can be identical to gene name)
* GENE_COORD: Chromosomal coordinate of gene midpoint. 
* SNP: SNP ID
* CHR: Chromosome number of SNP
* SNP_COORD: Chromosomal coordinate of SNP
* N: Sample size of eQTL study (may differ by SNP)
* Z: eQTL Z-score

To specify these columns by index, set the `--columns [COLUMNS]` argument with 1-based column indices (separated by commas, e.g. `1,2,3,4,5,6,7,8`) of the eight columns in the order listed above. If `--columns` is not set, then MESC will assume that the first eight columns of the matrix correspond to the eight columns listed above in that exact order.

**Important**: eQTL summary statistic file must be sorted by both chromosome and gene (so that eQTLs for a given gene are in a contiguous block in the file and likewise for eQTLs on a given chromosome). MESC will throw an error if the file is not sorted. 


**2**. `--out [EXPSCORE_OUT]` specifies the output file prefix. If the input eQTL summary statistic file contains eQTLs on multiple chromosomes, MESC will automatically split expression scores by chromosome and append the chromosome number to the output file prefix.


## Step 2: Estimate h2med

The following command should be used to estimate h2med:

`./run_mesc.py --h2med [SUMSTAT_FILE] --exp-chr [EXPSCORE_OUT] --out [OUT]`

### Required input 
**1**. `--h2med [SUMSTAT_FILE]` specifies the GWAS summary statistic file in [.sumstats](https://github.com/bulik/ldsc/wiki/Summary-Statistics-File-Format) file format. We recommend using the `munge_sumstats.py` script (part of [LD Score Regression](https://github.com/bulik/ldsc)) to convert to this format.

**2**. `--exp-chr [EXPSCORE_OUT]` specifies the prefix for expression scores split across chromosomes.

**3**. `--out [OUT]` specifies the output prefix. 

