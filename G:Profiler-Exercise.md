## February 24th, 2026
For this assignment, I need to run a G:Profiler enrichment analysis with the following parameters:
- Data sources: Reactome, Go biologoical process, and Wiki pathways
- Multiple hypothesis testing: Benjamini Hochberg
After running this, I will answer the questions written in the sections below.
### What is the top term returned in each data source?
- GO:BP --> immune system process
- REAC --> immune system
- WP --> TYROBP causal network in microglia

Over here, "top term" means the one with the lowest p-value.

### How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term) How many genes from our query are found in the above genesets?
- GO:BP immune system process has 2871 genes, 291/424 of our queried genes are present in the geneset
- REAC immune system has 2085 genes, 217/335 of our queried genes are present in the geneset
- WP TYROBP causal network in microglia has 60 genes, 27/301 of our queried genes are present in the geneset

### Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?
Yes! Results were changed!

### Which of the 4 ovarian cancer expression subtypes do you think this list represents?
The 4 ovarian cancer expression subtypes are: 1) immunoreactive, 2) differentiated, 3) proliferative, and 4) mesenchymal. It is likely that the list represents an immunoreactive subtype due to top hits like: antigen processing and presentation, alpha-beta T cell activation, immunoregulatory interactions, and more.

### Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?
I was not able to find TFEC annotated by any of the pathways returned by g:profiler.