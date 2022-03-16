Welcome to the MESC wiki. MESC is a tool to estimate disease heritability mediated by assayed gene expression levels (or h2med). **At the moment, MESC is only compatible with Python 2 and must be run on linux**. MESC involves two steps: 

**1. Estimation of expression scores.** This can be done from individual genotypes and expression data (recommended for small expression panel sample sizes <1000) or alternatively from eQTL summary statistics. There are three types of expression scores you might be interested in estimating:

* [Estimation of overall expression scores](https://github.com/douglasyao/mesc/wiki/Estimating-overall-expression-scores). Select this option if you would like to estimate total heritability mediated by gene expression levels in a single tissue/condition.

* [Estimation of overall expression scores meta-analyzed across conditions](https://github.com/douglasyao/mesc/wiki/Estimating-overall-expression-scores-meta-analyzed-across-conditions). Select this option if you would like to estimate total heritability mediated by gene expression levels meta-analyzed across multiple tissues/conditions. Mediated heritability estimates tend to be downwardly biased with small expression panel sample sizes (<500 samples), so this option can ameliorate sample-size dependent downward biases if the total number of samples combining across tissues/conditions is large enough (note that if samples are common across tissues/conditions, this assumes that noise across tissues/conditions is mostly independent). 

* [Estimation of gene set expression scores](https://github.com/douglasyao/mesc/wiki/Estimating-gene-set-expression-scores). Select this option if you would like to estimate h2med enrichment of individual gene sets, enabling gene set enrichment analysis for complex traits. Gene set expression scores can be computed within a single tissue/condition or meta-analyzed across multiple tissues/conditions as above.

We provide expression scores computed from all GTEx v8 (https://gtexportal.org/home/) and eQTLGen samples (https://www.eqtlgen.org/) (download [here](https://github.com/douglasyao/mesc/wiki/Download-expression-scores)).


**2**. [**Estimation of h2med**](https://github.com/douglasyao/mesc/wiki/Estimating-h2med). This requires as input the expression scores computed from the previous step, LD scores (provided in the Github repository), and GWAS summary statistics. 
 

