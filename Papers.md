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
* Overall, very clear instruction (I mean its published on nature protocol). If future BCB420 students are reading, I would suggest read this before doing A3. 

# five_pillars_comput_reprod_June2023
>Ziemann, Mark, Pierre Poulain, and Anusuiya Bora. 2023. “The Five Pillars of Computational Reproducibility: Bioinformatics and Beyond.” Briefings in Bioinformatics 24 (6): bbad375. https://doi.org/10.1093/bib/bbad375.
## 🧠 Key Ideas & Notes 
* 5 pillars of reproducible computational research: literate programming, version control & sharing, control over the compute environment, persistent data sharing (data stays available), good documentation
* Reproducibility sounds easy in theory but is hard to actually do in practice.

# Reproducibility_bioinfo_Nature_Oct2021
>Wratten, Laura, Andreas Wilm, and Jonathan Göke. 2021. “Reproducible, Scalable, and Shareable Analysis Pipelines with Bioinformatics Workflow Managers.” Nature Methods 18 (10): 1161–68. https://doi.org/10.1038/s41592-021-01254-9.
## 🧠 Key Ideas & Notes 
* High-throughput tech has exploded, making biomedical data bigger and more complex.
* scalability and reproducibility are now super important for both experiments and computational work.
* Workflow managers were made to deal with helping build and organize pipelines, managing software versions and installs, work across different computing platforms

# RNA_sequencing-the_teenage_years_Nat_Rev_Genetics
>Stark, Rory, Marta Grzelak, and James Hadfield. 2019. “RNA Sequencing: The Teenage Years.” Nature Reviews Genetics 20 (11): 631–56. https://doi.org/10.1038/s41576-019-0150-2.
## 🧠 Key Ideas & Notes 
* RNA-seq has become a must-have tool for studying gene expression and splicing.
* useful figure from the paper to understand the workflow
![Screenshot 2025-04-04 at 2 19 32 PM](https://github.com/user-attachments/assets/7876efc7-0b33-4b25-980e-d64fd360e5a2)

# normalization_methods_Rnaseq
>Evans, Ciaran, Johanna Hardin, and Daniel M Stoebel. 2018. “Selecting Between-Sample RNA-Seq Normalization Methods from the Perspective of Their Assumptions.” Briefings in Bioinformatics 19 (5): 776–92. https://doi.org/10.1093/bib/bbx008.
## 🧠 Key Ideas & Notes 
* main point: pick a normalization method that makes sense for your data and experiment, not just one that’s popular.
- **Normalization is essential**—bad normalization causes false positives.
- No one method works best in all cases; **assumptions matter a lot**.
- Most methods **rely on assumptions** that might not hold.
- no major study showing how well assumptions hold across real datasets.
- Some violations are hard to detect without extra info not always available.

# tmm_normalization.
> Robinson, Mark D, and Alicia Oshlack. 2010. “A Scaling Normalization Method for Differential Expression Analysis of RNA-Seq Data.” Genome Biology 11 (3): R25. https://doi.org/10.1186/gb-2010-11-3-r25.
## 🧠 Key Ideas & Notes 
* To find meaningful gene expression changes, normalization is still super important.
* TMM normalization is a simple and solid way to estimate RNA production levels from RNA-seq data.
* it assumes most genes aren’t differentially expressed—and that works fine in most real-life situations.
* TMM doesn't change the actual RNA-seq data. it just adjusts factors in the model.
* Normalization also helps deal with technical noise that simple library size corrections might miss.
* Remember: read counts depend on expression, gene length, and RNA population composition, so normalization matters a lot.

# EdgeR_DESeq_Nature_Protocol
> Anders, Simon, Davis J McCarthy, Yunshun Chen, Michal Okoniewski, Gordon K Smyth, Wolfgang Huber, and Mark D Robinson. 2013. “Count-Based Differential Expression Analysis of RNA Sequencing Data Using R and Bioconductor.” Nature Protocols 8 (9): 1765–86. https://doi.org/10.1038/nprot.2013.099.
## 🧠 Key Ideas & Notes 
* edgeR’s structure and workflow are similar to the limma package (commonly used for microarrays), DESeq uses a different interface and setup.
* edgeR uses TMM. DESeq uses RLE via a virtual reference library
* edgeR shrinks dispersion estimates toward a trend line (more power, more sensitive to outliers), while DESeq takes the maximum of individual and trended dispersions (more conservative).
* they are overall the same.

# edgeR_updateJan2024
> Chen, Yunshun, Lizhong Chen, Aaron T L Lun, and Pedro L Baldoni. n.d. “edgeR 4.0: Powerful Differential Analysis of Sequencing Data with Expanded Functionality and Improved Support for Small Counts and Larger Datasets.”
## 🧠 Key Ideas & Notes 
* this is the paper for edgeR! with new updates summarized
* edgeR is a pioneer in using NB generalized linear model to model read costs for RNA seq. 
* edgeR 4.0, introduces innovations such as modeling fractional and divided counts, improved dispersion estimation for small counts, and faster performance via C++ implementation.
* it can now support pseudo-bulk single-cell RNA-seq! WOW
* this figure from the paper will be useful for future RNA seq analysis!
![Screenshot 2025-04-04 at 1 56 28 PM](https://github.com/user-attachments/assets/5300a9b6-1e86-41f4-960d-2005f31751a4)

# Geistlinger_ORA_gold_standards
> Geistlinger, Ludwig, Gergely Csaba, Mara Santarelli, Marcel Ramos, Lucas Schiffer, Nitesh Turaga, Charity Law, et al. 2021. “Toward a Gold Standard for Benchmarking Gene Set Enrichment Analysis.” Briefings in Bioinformatics 22 (1): 545–56. https://doi.org/10.1093/bib/bbz158.
## 🧠 Key Ideas & Notes 
* two enrichment methods: 1) ORA 2) GSEA. Unknown which is the best for enrichment analysis
* the paper provide a framework for benchmaking different enrichment methods, implemented in GSEABenchmarkeR package and applies to benchmark 10 existing enrichment methods
* the paper also found we can apply enrichment methods developed for microarray to RNA seq data through some extra modifications.

# Reimand_Nature_Annotation_decay
> Wadi, Lina, Mona Meyer, Joel Weiser, Lincoln D Stein, and Jüri Reimand. 2016. “Impact of Outdated Gene Annotations on Pathway Enrichment Analysis.” Nature Methods 13 (9): 705–6. https://doi.org/10.1038/nmeth.3963.
## 🧠 Key Ideas & Notes 
* this is mentioned in lecture. KEY TAKEAWAY: use the most up to data gene annotations for pathway enrichment analysis. ALWAYS!
