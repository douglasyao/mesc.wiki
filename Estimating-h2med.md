Here, we describe how to estimate expression-mediated heritability (h2med) from expression scores (estimated in the [previous step](https://github.com/douglasyao/mesc/wiki/Estimating-overall-expression-scores)) and GWAS summary statistics. The following command should be used to estimate h2med:

`./run_mesc.py --h2med [SUMSTAT_FILE] --exp [EXPSCORE_PREFIX] --out [OUT]`

**Important**: This analysis should be run using _all_ GWAS summary statistics (including SNPs that are non-significant). If you run this analysis using only genome-wide significant GWAS summary statistics, the output will be meaningless.

### Required input 
**1**. `--h2med [SUMSTAT_FILE]` specifies the GWAS summary statistic file in [.sumstats](https://github.com/bulik/ldsc/wiki/Summary-Statistics-File-Format) file format. We recommend using the `munge_sumstats.py` script (part of [LD Score Regression](https://github.com/bulik/ldsc)) to convert summary statistics to this format.

**2**. `--exp [EXPSCORE_PREFIX]` specifies the prefix for expression scores (which will be identical to the output prefix used when estimating expression scores in the previous step). Alternatively, if expression scores are split across chromosomes, then `--exp-chr` can be specified instead of `--exp`, in which chromosome number will be appended to the end of the file prefix. If the chromosome number is in the middle of the filename, you can tell MESC where to insert the chromosome number by using an @ symbol. This is the same convention as used by LD score regression for reading files split across chromosomes. 

Example 1: `--exp-chr expscore_prefix` will read expscore_prefix.1[.expscore.gz/.gannot.gz/.G/.ave_h2cis] ... expscore_prefix.22[.expscore.gz/.gannot.gz/.G/.ave_h2cis]

Example 2: `--exp-chr expscore_@_prefix` will read expscore_1_prefix[.expscore.gz/.gannot.gz/.G/.ave_h2cis] ... expscore_22_prefix[.expscore.gz/.gannot.gz/.G/.ave_h2cis]

**3**. `--out [OUT]` specifies the output prefix. 

#### Optional input

**4**. `--batch-size [BATCH_SIZE]` specifies the number of gene sets to read and analyze at a time. Default 100. Increasing this number will reduce running time but increase memory usage.

**5**. `--ref-ld [REF_LD]` specifies LD scores to include in the analysis. By default, MESC will use LD scores computed from 1000 Genomes Phase 3 stratified over a modified version of the baselineLD model v2.0 (https://data.broadinstitute.org/alkesgroup/LDSCORE/). This is included in the `/data` folder. To specify LD scores split across 22 chromosomes, use `--ref-ld-chr [REF_LD_CHR]` instead.

**6**. `--w-ld [W_LD]` specifies LD scores with sum r^2 taken over all SNPs included in the regression, used to weigh the regression. By default, MESC will use LD scores computed from 1000 Genomes Phase 3 (https://data.broadinstitute.org/alkesgroup/LDSCORE/). This is included in the `/data` folder. To specify LD scores split across 22 chromosomes, use `--w-ld-chr [W_LD_CHR]` instead.

**7**. `--frqfile [FRQFILE]`. If specifying your own `--ref-ld` or `--ref-ld-chr`, then .frq files (indicating the MAF of all SNPs used to compute LD scores) must be supplied. By default, MESC will use .frq files computed from 1000 Genomes Phase 3. This is included in the `/data` folder. To specify .frq files split across 22 chromosomes, use `--frqfile-chr [FRQFILE_CHR]`.


## Output files
`--h2med` will output the following two files:

### `.all.h2med`
This file contains overall h2med estimates with the following 5 columns:
1. `Quantity`: Name of quantity (either `h2med`, `h2nonmed`, or `h2`)
2. `Estimate`: Estimate of quantity
3. `SE(Estimate)`: Standard error of estimate of quantity
4. `Estimate_over_h2`: Quantity divided by total `h2`
5. `SE(Estimate_over_h2)`: Standard error of quantity divided by total `h2`

An example is shown below:
```
Quantity	Estimate	SE(Estimate)	Estimate_over_h2	SE(Estimate_over_h2)
h2med	0.0077	0.0044	0.2577	0.1522
h2nonmed	0.0223	0.0059	0.7422	0.1522
h2	0.0301	0.004	1.0	0.0
```

### `.categories.h2med`
This file contains h2med estimates partitioned over gene categories with the following 13 columns:
1. `Gene_category`: Name of gene category
2. `Num_genes`: Number of genes in gene category
3. `Prop_genes`: Proportion of genes in gene category
4. `Ave_h2cis`: Average h2cis of genes in gene category
5. `h2med`: h2med estimate for gene category
6. `SE(h2med)`: Standard error of h2med estimate for gene category
7. `h2med_over_h2med(tot)`: Proportion of total h2med explained by gene category
8. `SE(h2med_over_h2med(tot))`: Standard error of proportion of total h2med explained by gene category
9. `h2med_enrichment`: h2med enrichment (defined as (proportion of total h2med explained by gene category)/(proportion of genes in gene category))
10. `SE(h2med_enrichment)`: Standard error of h2med enrichment
11. `h2med_enrichment_pvalue`: P-value for h2med enrichment > 1
12. `Coefficient`: Estimate of pi coefficient for gene category (see manuscript for description)
13. `SE(Coefficient)`: Standard error of estimate of pi coefficient for gene category

An example is shown below: 
```
Gene_category	Num_genes	Prop_genes	Ave_h2cis	h2med	SE(h2med)	h2med_over_h2med(tot)	SE(h2med_over_h2med(tot))	h2med_enrichment	SE(h2med_enrichment)	h2med_enrichment_pvalue	Coefficient	SE(Coefficient)
h2cis_bin_1	3314	0.2003	0.01244	-0.001489	0.0030729	-0.1918	0.4436	-0.9575	2.2144	0.316690	-8.987e-06	1.855e-05
h2cis_bin_2	3282	0.1998	0.03884	 0.004427	0.0038507	 0.5705	0.4884	 2.8545	2.4438	0.413046	 8.581e-06	7.464e-06
h2cis_bin_3	3280	0.1998	0.06862	 0.004100	0.0024496	 0.5283	0.3577	 2.6440	1.7901	0.272993	 4.499e-06	2.688e-06
h2cis_bin_4	3282	0.1998	0.11520	 0.002570	0.0022582	 0.3312	0.2447	 1.6574	1.2246	0.594724	 1.680e-06	1.476e-06
h2cis_bin_5	3282	0.1998	0.28486	-0.001851	0.0007664	-0.2386	0.1699	-1.1938	0.8501	0.005891	-4.886e-07	2.022e-07
```
