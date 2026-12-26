# TungstenLab - Integrative Phage Biology

In the TungstenLab, we study bacteriophages and their interaction with their bacterial hosts aiming to uncover their molecular strategies to take control over the host cell. For this, we combine bioinformatics and machine learning with biochemistry and microbiology. We develop computational tools, pipelines and ML models and make those accessible through web servers for research questions in broad microbiology and specialized phage biology. We mostly work with omics data focussing on transcriptomics as well as genomes and proteomes.

### The PhageExpressionAtlas

Bacteriophages and their infections of their bacterial hosts are often studied using time-resolved dual RNA-sequencing. We curated publicly available datasets with a reproducible workflow and provide these uniformly processed datasets in the PhageExpressionAtlas for interactive and visual exploration as well as for download. In our [paper](https://doi.org/10.1093/nargab/lqag097), we use this fairly large collection of datasets to describe general trends of phage infections and to investigate the expression of host-encoded phage defense and anti-defense systems in response to infection unravelling phage-specific and conserved expression patterns of these systems - in sync with the underlying biology, for instance, activation.

We are continuously expanding the PhageExpressionAtlas including visualization options as well as integrating increasingly more datasets. Please reach out to [us](mailto:maik.wolfram-schauerte@uni-tuebingen.de), should you miss any features or would like to contribute.

### PhageGAP

A remarkable challenge in phage biology is the functional annotation of phage proteins, we even structure-based homology can only annotate in average 50% of the proteins per phage. We wondered how we can still generate biological hypotheses on protein function in the absence of homology evidence. We therefore developed PhageGAP, a machine learning model predicting protein function among 89 curated classes based on protein language model embeddings. PhageGAP outperforms current homology baselines and we make our model publicly accessible through the [PhageGAP Web Server](https://phagegap.app), integrating prediction and visual exploration for hypothesis generation for experimental follow-up. We continuously develop these models and welcome any feedback and ideas.

### Computational pipelines

Computational pipelines are the fundamental basis for us to collect, process and curate biological (especially omics) data in large scale. Also, we built pipelines to extract more information out of transcriptomic and proteome data complementary or building upon our work on the PhageExpressionAtlas and PhageGAP. Our pipelines are written in Nextflow.

### Services & collaboration

We apply our knowledge to questions in phage biology and beyond and are therefore always interested in collaborations. For instance, we collaborate on transcriptomics with cancer researchers as well as pharmacists with regard to their specific model systems. 

We welcome inquiries for collaborations and offer bioinformatics services. 

### Want to join us?

For any positions or inquiries regarding research projects as interns or thesis students, please check out the [lab's website](https://tungsten-lab.com).
