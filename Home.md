Welcome to the MESC wiki. MESC is a tool to estimate disease heritability mediated by assayed gene expression levels (or h2med). MESC involves two steps: 
1. [Estimation of expression scores](https://github.com/douglasyao/mesc/wiki/Estimating-expression-scores). This can be done from individual genotypes and expression data (recommended for small expression panel sample sizes <1000) or alternatively from eQTL summary statistics. We provide expression scores computed from all GTEx v8 samples (download [here](https://github.com/douglasyao/mesc/wiki/Download-GTEx-v8-expression-scores)).

* Expression scores can be meta-analyzed over multiple tissues/conditions. See [Meta-analyzing expression scores](https://github.com/douglasyao/mesc/wiki/Meta-analyzing-expression-scores).

* Expression scores can be computed for individual gene sets, enabling gene set enrichment analysis. See [Gene set expression scores](https://github.com/douglasyao/mesc/wiki/Gene-set-expression-scores).

2. [Estimation of h2med](https://github.com/douglasyao/mesc/wiki/Estimating-h2med). This requires as input the expression scores computed from the previous step, LD scores, and GWAS summary statistics. 

At the moment, MESC is only compatible with Python 2. 

