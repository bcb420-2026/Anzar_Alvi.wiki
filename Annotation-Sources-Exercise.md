## February 20th, 2026

I decided to pick the [MSigDB](https://www.gsea-msigdb.org/gsea/msigdb) annotation dataset for this assignment.

### 1. What sort of data is it? What sort of information does it offer us?
The Molecular Signatures Database (MSigDB) is composed of a collection of gene sets used to annotate genes that have biological meaning. Instead of focusing on individual genes, MSigDB is able to group genes into sets by similar biological characteristics. These sets include biological pathways, disease states, cellular processes, regulatory motifs, immune cell activity, and experimentally derived gene expression signatures.

MSigDB utilizes both gene sets from multiple sources, but also its own curated collections. Usually, people will use MSigDB for gene set enrichment analysis (GSEA). This makes it easy for researchers to interpret large gene lists in terms of biological function, pathway activity, or disease relevance.

### 2. When and where was it published? Was it published?
MSigDB is a very well-published resource with lots of citations. It was initially introduced with the Gene Set Enrichment Analysis (GSEA) method in 2005 in _Proceedings of the National Academy of Sciences (PNAS)_. Since 2005, there have been many updates and additions to the database (e.g., related to bioinformatics, methods in molecular biology, and some recent releases with expanded gene annotations).

I have linked 3 citations below. They are just a few examples of publications related to MSigDB.

[Subramanian et al. (2005)](https://www.pnas.org/doi/10.1073/pnas.0506580102): This paper introduced GSEA and an early concept for MSigDB.

[Liberzon et al. (2011)](https://academic.oup.com/bioinformatics/article/27/12/1739/257711): This paper describes the development of MSigDB with further expansions, improved gene set curations, and thousands of annotated gene sets.

[Liberzon et al. (2015)](https://www.sciencedirect.com/science/article/pii/S2405471215002185): This paper introduced Hallmark gene sets (high quality biological signatures very widely used in enrichment analysis).

### 3. Is this annotation set updated regularly or is it a static source?
MSigDB is not a static source. It is updated somewhat regularly with new releases (including additional gene sets, updated annotations, and revised mappings to external databases).

### 4. Where can I find this data? (link to the download web address or ftp site or publication where it can be found)
The data from MSigDB can be both accessed and downloaded using the main GSEA MSigDB website [here](https://www.gsea-msigdb.org/gsea/msigdb). The data can be downloaded under the "Downloads" tab.

### 5. How is the data formatted and released? Does it exist in some sort of standard file format?
MSigDB gene sets are usually in Gene Matrix Transposed (GMT) format. This is a pretty standard format that enrichment analysis tools use. Each row in the data corresponds to one gene set. The columns include the gene set name, a short description of the gene set, and a list of genes belonging to that set. 

Additionally, MSigDB data can be also be available in formats such as .json, .xml. and .tsv (depending on the user's download option and the release of the data).

### 6. What identifiers are associated with these annotations?
Primarily, HGNC gene symbols and Entrez Gene identifiers are used to represent human genes in MSigDB. Sometimes, there may be mappings to other common identifiers like Ensembl and UniProt.