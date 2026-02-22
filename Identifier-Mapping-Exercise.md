## January 29th, 2026

### Quick overview
I went through the identifier mapping exercise linked [here](https://bcb420-2026.github.io/Example_Student/id_mapping/what-is-identifier-mapping.html). Chapter 6 of this tutorial are some exercises I need to complete, but first, I want to take some notes from chapters 1-5 and highlight the most important things I learned.
- Identifier mapping is translating between different ways of naming the same biological entity
- We can fetch GEO supplementary files to obtain realistic identifiers
- Identifiers can be messy!
     - version suffixes
     - one-to-many mappings
     - annotation drift
     - *The best practice is to keep the stable ID as the key and add symbols as annotation columns
- The workflow (i.e., step-by-step) for the biomaRt R package is as follows: choose a mart → choose a dataset → discover files/attributes → query with getBM() → merge back into your matrix
- Caching the mappings are a good idea (I didn't know this...)
- `dplyr` is a good package to use to merge the mappings back into your data

### Worked example

<u>Would the mapping of these identifiers have been different if we used a different version of Ensembl?<u>

It is possible for the mappings to be different yet, but probably only for a minority of the IDs. Usually, across releases, the "stable" part of the Ensembl IDs (e.g., `ENSG00000108821`) persists, but the version suffix can change slightly. For reproducible mapping, it's always best to pin the Ensembl release.

### Chapter 6 exercises (completed after completing the worked examples)

**6.1 Exercise 1 (GSE119732)**
- Extract the first 20 IDs
```
asjdlksa
```
**6.2 Exercise 2 (GSE122380)**


**6.3 Exercise 3**

