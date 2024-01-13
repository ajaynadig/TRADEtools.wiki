### Overview

TRADE operates on gene-wise summary statistics, and expects inputs to have the following columns:

`log2FoldChange`: The log2FoldChange of mean gene expression
`lfcSE`: The associated standard errors for the log2FoldChange
`pvalue`: The un-adjusted p-values associated with each gene (Optional)

These quantities can be estimated with many different publicly available packages. One of the most popular packages, and the one that we used while developing our method, is [DESeq2](https://bioconductor.org/packages/devel/bioc/vignettes/DESeq2/inst/doc/DESeq2.html). We have run extensive simulations using DESeq2, and aim to do so for other popular packages in the future. 

### Summary statistics QC

For various reasons, differential expression analysis may produce incorrect estimates, such as cases where the DESeq2 model does not converge. While TRADE attempts to remove such log2FoldChanges, you should still visualize log2FoldChanges and remove any clearly incorrect estimates. For example, in cases where all counts are zero for one condition or the other and the log2FoldChange is not defined, DESeq2 outputs large, very noisy estimates that should be removed from the analysis. 

Additionally, calibration of standard errors is crucially important for TRADE analyses. We have validated DESeq2 standard errors via a non-parametric bootstrap analysis, and similar simulations may be appropriate if you choose to use different DE software. Please reach out to me if you conduct such an analysis, so that we can update this wiki for future users. 

### P values

P-values should be provided if you wish to estimate the fraction of differential expression signal that is located in significant genes. Unadjusted p-values should be provided, as TRADE performs both FDR and Bonferroni correction internally.

### Gene names

The rownames of these summary statistics should correspond to gene names; the naming conventions must be identical between summary statistics for bivariate mode. 

### Number of Genes

The number of genes included can potentially affect TRADE output. Just as in other functional genomic analyses, the best choice of gene filtering may vary from project to project. It is crucial, however, that input to TRADE is not filtered based on the magnitude of the log2FoldChange, as this will lead to biased results. 

