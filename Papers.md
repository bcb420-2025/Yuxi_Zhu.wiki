# GSEA_original_pub Notes
> Subramanian, Aravind, Pablo Tamayo, Vamsi K. Mootha, Sayan Mukherjee, Benjamin L. Ebert, Michael A. Gillette, Amanda Paulovich, et al. 2005. “Gene Set Enrichment Analysis: A Knowledge-Based Approach for Interpreting Genome-Wide Expression Profiles.” Proceedings of the National Academy of Sciences 102 (43): 15545–50. https://doi.org/10.1073/pnas.0506580102.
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

# NatureProtocol_EnrichmentMapPipeline Notes
> Reimand, Jüri, Ruth Isserlin, Veronique Voisin, Mike Kucera, Christian Tannus-Lopes, Asha Rostamianfar, Lina Wadi, et al. 2019. “Pathway Enrichment Analysis and Visualization of Omics Data Using g:Profiler, GSEA, Cytoscape and EnrichmentMap.” Nature Protocols 14 (2): 482–517. https://doi.org/10.1038/s41596-018-0103-9.
* side note: I think the first author is a uoft prof. I listened to his presentation in a conference once. And 2nd author of course is the prof for our course :)
## 🧠 Key Ideas & Notes  
* this is a step by step guide to perform pathway enrichment analyssi, visualize and interpret the results. 
* it also contains the step by step guide and troubleshooting guidelines from g:Profiler, Gene Set Enrichment Analysis (GSEA), Cytoscape and EnrichmentMap. (And this saved me!!!! when I was doing by A3 LOL)
* I used this version for A3: [EnrichmentMap_Protocol](https://baderlab.github.io/EnrichmentMap_Protocol/index.html)
* Overall, very clear instruction. If future BCB420 students are reading, I would suggest read this before doing A3. 


