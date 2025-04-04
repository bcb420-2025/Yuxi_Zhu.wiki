# GSEA_original_pub Notes
> A Gene set enrichment analysis: A knowledge-based approach for interpreting genome-wide expression profiles
## 🧠 Key Ideas & Notes  
- this paper is the original publication on GSEA.
- GSEA is a analytical method used for interpreting gene expression data. 
- GSEA specically focus on gene sets and reveals biological pathways in common.
- It is developed to address limitation in focusing on only significantly differentially expressed gene. For example, the case when few gene passing multiple hypothesis testing.
- GSEA also has an inventory of genesets (MSigDB)
- **How does it work?** given a ranked list of some sort L and a pre-defined gene set S, GSEA determines whether the members of S are randomly distributed throughout L or are they mostly concentrated at top or bottum.
 - they will calculate enrichment score (ES) by walking down the list from the top and from the bottum and **ES** represent maximum deviation from zero encountered in the random walk.
- **Leading edge**: subset of S that appears in the L at or before the point where the running sum reaches its maximum deviation from 0. they are the core of a gene set. 
- one insteresting thing: The GSEA can solve the fact that different groups study the same biological system, they tend to get lists of significant genes with low overlap. It can generate more consistent result from 3 different datasets. This could allow for analysis on multiple datasets!!
