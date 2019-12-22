Here, we describe how to estimate expression-mediated heritability (h2med) from expression scores (estimated in the [previous step](https://github.com/douglasyao/mesc/wiki/Estimating-expression-scores)) and GWAS summary statistics. The following command should be used to estimate h2med:

`./run_mesc.py --h2med [SUMSTAT_FILE] --exp [EXPSCORE_OUT] --out [OUT]`

### Required input 
**1**. `--h2med [SUMSTAT_FILE]` specifies the GWAS summary statistic file in [.sumstats](https://github.com/bulik/ldsc/wiki/Summary-Statistics-File-Format) file format. We recommend using the `munge_sumstats.py` script (part of [LD Score Regression](https://github.com/bulik/ldsc)) to convert to this format.

**2**. `--exp [EXPSCORE_OUT]` specifies the prefix for expression scores (which will be identical to the output prefix used when estimating expression scores in the previous step). Alternatively, if expression scores are split across chromosomes, then `--exp-chr` can be specified instead of `--exp`.

**3**. `--out [OUT]` specifies the output prefix. 
