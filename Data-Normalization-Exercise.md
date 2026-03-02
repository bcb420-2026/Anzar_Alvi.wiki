## February 2nd, 2026
This journal is to understand more about data normalization. In particular:
- Visualize sample distributions with boxplots and density plots
- Apply appropriate normalization methods for: bulk RNA-seq (e.g., TMM, DESeq2 size factors) and single-cell RNA-seq (library-size scaling + log1p; conceptually)
- Evaluate normalization with diagnostic plots
Here are some notes I took before attempting the exercises:
- Normalization adjusts raw measurements so that samples become comparable by removing unwanted technical effects while preserving true biological signal
- There's both technical and biological variation and it's important to know the difference
- We can use box and density plots to visualize distributions
- There are numerous normalization methods out there

### Exercises
**Exercise 1**
Map the distribution of the samples as a box plot and a density plot using only the raw data.
```
library(GEOquery)
library(readr)
library(edgeR)

# Download + read
getGEOSuppFiles("GSE119732", makeDirectory=TRUE, baseDir="data")
files <- list.files("data/GSE119732", pattern="\\.gz$", full.names=TRUE, recursive=TRUE)
x <- read_tsv(files[1], show_col_types=FALSE)

counts <- as.matrix(x[,-1])
rownames(counts) <- x[[1]]

# RAW DISTRIBUTIONO (BOX AND DENSITY)
boxplot(counts, las=2, main="Raw counts")

plot(density(as.numeric(counts)), main="Raw counts density")
```
Add colours to the plot separating the different variables in the model
```
samples <- colnames(counts)
celltype <- substr(samples, 2, nchar(samples))
cols <- as.numeric(as.factor(celltype))

boxplot(counts, las=2, col=cols, main="Raw counts by celltype")

plot(density(as.numeric(counts)), main="Raw density by celltype")
legend("topright", legend=levels(as.factor(celltype)),
       col=1:length(unique(cols)), lty=1)
```
Filter out lowly expressed genes and re plot the distributions.
```
dge <- DGEList(counts=counts)
keep <- filterByExpr(dge)
dge <- dge[keep,,keep.lib.sizes=FALSE]

boxplot(dge$counts, las=2, col=cols,
        main="Filtered counts")

plot(density(as.numeric(dge$counts)),
     main="Filtered density")
```
**Exercise 2**
Map the distribution of the samples as a box plot and a density plot using only the raw data.
```
getGEOSuppFiles("GSE122380", makeDirectory=TRUE, baseDir="data")
files <- list.files("data/GSE122380", pattern="\\.gz$", full.names=TRUE, recursive=TRUE)
x <- read_tsv(files[1], show_col_types=FALSE)

counts <- as.matrix(x[,-1])
rownames(counts) <- x[[1]]

# CONFIRM ENSMEBL VERSION SUFFIX
head(x[[1]], 20)
sum(grepl("\\.", x[[1]][1:20]))

# RAW DISTRIBUTION # comment back to get the plot
# boxplot(counts, las=2, main="Raw counts")
# plot(density(as.numeric(counts)), main="Raw counts density")
```
Add colours to the plot separating the different variables in the model
```
samples <- colnames(counts)
group <- substr(samples, 1, 1)
cols <- as.numeric(as.factor(group))

# boxplot(counts, las=2, col=cols, # comment back to get the plot
#         main="Raw counts by group")
```
Filter out lowly expressed genes and re plot the distributions.
```
dge <- DGEList(counts=counts)
keep <- filterByExpr(dge)
dge <- dge[keep,,keep.lib.sizes=FALSE]

# boxplot(dge$counts, las=2, col=cols, # comment back to get the plot
#         main="Filtered counts")
```
**Exercise 3**
Yes! You can do:
- Raw counts
- DGEList()
- filterByExpr()
- calcNormFactors(method="TMM")
- cpm()
- plotMDS()