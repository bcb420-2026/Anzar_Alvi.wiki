## January 8th, 2026

### What is Docker?

Before the first lecture, the only thing anybody has told me about Docker is that it is "excruciatingly painful to deal with". That being said, [this](https://www.youtube.com/watch?v=Ud7Npgi6x8E) YouTube video made learning Docker less painful.

Here are the steps I took to complete this homework assignment:
- First, I downloaded Docker Desktop and was able to go to the Docker Hub to retrieve "risserlin/bcb420-base-image:winter2026-arm64" (arm64 because I have an M3 Macbook Pro)
- Then what I did was I created my own Docker image built from this course base docker image and I added additional libraries to the image (DESeq2, pheatmap, and enrichplot)
- I did that by having a Dockerfile with the following instructions:
```
FROM risserlin/bcb420-base-image:winter2026-arm64

RUN R -e "if (!requireNamespace('BiocManager', quietly=TRUE)) install.packages('BiocManager', repos='https://cloud.r-project.org'); \
          BiocManager::install(c('DESeq2','enrichplot'), ask=FALSE, update=FALSE); \
          install.packages('pheatmap', repos='https://cloud.r-project.org')"
```
- Then, I created a container with my Docker image that achieved the following task:
create a 5 by 10 matrix of random integers
define column names as cond1, cond2, cond3, cond4, cond5, ctrl1, ctrl2, ctrl3, ctrl4, ctrl5
define row names as gene1, gene2, gene3 ...
compute the fold change for each gene.
- This command was used:
```
docker run --rm -it \ 
  -v "$PWD":/work \ 
  -w /work \ 
  anzarlv/bcb420-docker \ 
  R -e "rmarkdown::render('docker-test.Rmd')
```
- In the hw_docker folder in my repo, you will see an R markdown file that does this
- I then pushed my Docker file and this R notebook to the repo (you will see this under the hw_docker folder)
- An html file is also there (because the R markdown file will render an html R notebook as was asked to be done for the assignment)