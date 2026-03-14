## March 6th, 2026
### Overview of the task
Given the ranked list comparing mesenchymal and immunoreactive ovarian cancer subtypes (in which mesenchymal genes have positive scores and immunoreactive genes have negative scores), perform a GSEA preranked analysis using the following parameters:
- [mesenchymal vs. immuno rank file](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk)
- genesets from the [baderlab geneset](http://download.baderlab.org/EM_Genesets/) collection from September 1st, 2025, containing GO biological process, no IEA and pathways
- max geneset size of 200
- min geneset size of 15
- gene set permutation (1000 permuations)
- "no collapse" option was selected

I will use the GSEA software (version 4.4.0).

The questions below are what need to be answered!

#### Explain the reasons for using each of the above parameters.
- Ranked gene list (mesenchymal vs. immunoreactive .rnk)
     - We are able to rank genes by their association with the 2 ovarian cancer subtypes
     - Positive scores are mesenchymal, negative scores are immunoreactive
     - GSEA uses this ranking to determine if genes from certain pathways are near the top or bottom of the list (indicates enrichment in one subtype)
- BaderLab gene sets (GO:BP, no IEA, pathways)
     - Provides curated collection of biological pathways and GO biological processes
     - The no IEA filter removes automatically inferred annotations (this keeps higher confidence annotations supported by experimental evidence)
     - Using an updated Sep 2025 version ensures current pathway information
- Max gene set size = 200
     - Prevents very large and non-specific pathways from dominating the analysis 
     - So we can focus on more specific biological processes!)
- Min gene set size = 15
     - Very small gene sets can produce unstable or unreliable enrichment results, so we should have a lower bound
- Gene set permutation (1000 permutations)
     - Permutation testing generates a null distribution to calculate statistical significance of enrichment scores
     - Using 1000 permutations provides a reliable estimate of significance
- No collapse option
     - This prevents GSEA from converting gene identifiers using a chip annotation file
     - Appropriate as the ranked list already contains gene symbols which match the gene set database


#### What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions:

For the Mesenchymal sub type, the top gene set returned is "HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDBHALLMARK%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION". p-value=0.0, ES=0.86283517, NES=2.5662475, FDR=0.0, leading edge (tags=56%, list=7%, signal=59%) has 0.56*152=85 genes, and top gene is IGDCC3 (score=36.32958).

For the Immunoreactive subtype, the top gene set returned is "HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDBHALLMARK%HALLMARK_INTERFERON_ALPHA_RESPONSE". p-value=0.0, ES=-0.8528943, NES=-2.8623836, FDR=0.0, leading edge (tags=72%, list=8%, signal=78%) has 0.72*82=59 genes, and top gene is PSMB9 (score=-18.359058).

### Reflection
Overall, this exercise was very useful as I now know how to do GSEA which is a crucial component of A2!

