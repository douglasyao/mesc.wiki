Welcome to the MESC wiki. MESC is a tool to estimate disease heritability mediated by assayed gene expression levels (or h2med). MESC involves two steps: 
1. [Estimation of expression scores](https://github.com/douglasyao/mesc/wiki/Estimating-expression-scores). This can be done from individual genotypes and expression data (recommended for small expression panel sample sizes <1000) or alternatively from eQTL summary statistics. TODO: Allow for estimation of expression scores partitioned over gene sets.
2. [Estimation of h2med](https://github.com/douglasyao/mesc/wiki/Estimating-h2med). This requires as input the expression scores computed from the previous step, LD scores (provided in the `data/` folder in the repository), and GWAS summary statistics. 

