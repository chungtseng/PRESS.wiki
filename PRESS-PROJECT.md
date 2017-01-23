# Welcome to the PRESS wiki!
### 1. Project Background 
### 2. Questions
### 3. Data Analysis 
1. The input is the count matrices of RNA SEQ data after alignment and normalization with htseq-count. This function counts how many reads match to gene regions(Union of all its exons). In order to check for alternate splicing, each exon can be viewed as a feature.The count matrix contains many cells with zeros. There are three modes for [htseq-count](http://www-huber.embl.de/HTSeq/doc/count.html). In order to remove or drop the low expression genes. I will apply a filtering rule on those genes, based on the summary statistics, I will filter out expression values lower than the first expression quantile. 
`summary(Press.blood$expr_sum)`  
`# > summary(Press.blood$expr_sum)`  
`# Min.   1st Qu.    Median      Mean   3rd Qu.      Max. `  
`# 8.1     146.8     883.3    6760.0    4589.0 1394000.0 `  
`summary(Press.skin$expr_sum)`  
`# > summary(Press.skin$expr_sum)`  
`# Min.   1st Qu.    Median      Mean   3rd Qu.      Max. `  
`# 5.4      89.2     481.3    3135.0    1800.0 1946000.0 `  
 

2. How to compare with the control ? How the control is designed ? How the expression data is performed, UHRNA1-Batch2
UHRNA2-Batch2, also what does RNAmix1 and RNAmix2 mean, for example in this data. How to utilize it. 


