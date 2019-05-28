# Differential expression analysis

### Loading needed libraries

``` r
library("DESeq2")
library("IHW")
library('ggplot2')
library('regionReport')
library("RColorBrewer") 
library("pheatmap")
library("vsn")
library("gplots")
library("genefilter")
library(EnhancedVolcano)
```

### Tidying up the data

``` r
counts = read.delim("~/MScBioinformatics/Period4/GA/stunning-garbanzo/results/transcriptomics/Tn-seq/HTseq/htseq_all_sample_count.tsv", row.names=1)
numc <- sapply(counts, is.factor)
counts[numc] <- lapply(counts[numc], function(x) as.numeric(as.character(x)))
counts <- na.omit(counts)
colnames(counts) = c("BH1", "BH2", "BH3", "HS1", "HS2", "HS3")
keep <- c("BH1", "BH2", "BH3", "HS1", "HS2", "HS3")
keptcounts <- counts[keep]
my.keptdesign <- data.frame(
  row.names = colnames( keptcounts ),
  condition = c( "BH", "BH", "BH", "HS","HS", "HS"),
  libType = c( "paired-end", "paired-end","paired-end","paired-end","paired-end","paired-end")
)
keptconds <- factor(my.keptdesign$condition)
keptdds <- DESeqDataSetFromMatrix(countData = keptcounts, colData = my.keptdesign, design = ~ condition)
keptfeatureData <- data.frame(gene=rownames(keptcounts))
mcols(keptdds) <- DataFrame(mcols(keptdds), keptfeatureData)
```

### Refactor control and BH

``` r
keptdds$condition <- relevel(keptdds$condition, ref = "BH")
```

### Differential Expression analysis

``` r
keptdds <- DESeq(keptdds)
keptres <- results(keptdds, filterFun = ihw)
keptresOrdered <- keptres[order(keptres$log2FoldChange),]
keptresOrdered <- na.omit(keptresOrdered)
```

### Top 30 results

``` r
n = 30
kepttopResults <-keptresOrdered[1:n,]
kepttopResults
```

    ## log2 fold change (MLE): condition HS vs BH 
    ## Wald test p-value: condition HS vs BH 
    ## DataFrame with 30 rows and 7 columns
    ##                        baseMean    log2FoldChange            lfcSE
    ##                       <numeric>         <numeric>        <numeric>
    ## purA           2298.58859657763 -14.8053050932691 1.22622230729897
    ## pyrF           300.756498595836 -11.8712277000409 1.61921805122412
    ## carB           213.160407265805 -11.3745640767257 1.93497633956393
    ## FECAFAII_02817  140.40874415292 -10.7722065796517 2.71807666613686
    ## FECAFAII_01379 110.890973385706  -10.431721937141 2.48033318018717
    ## ...                         ...               ...              ...
    ## manZ_8         46.7364777343563  -9.1850885765986 3.65226992671024
    ## FECAFAII_02283 45.9789576613902 -9.16160006552104 3.15814753731609
    ## FECAFAII_01423  45.282812538381 -9.13951048842104 3.66926023240283
    ## FECAFAII_02359 45.1444444127442 -9.13514798807175 3.66867822730273
    ## thiD           44.7656311306017  -9.1229904539882 3.69071877704897
    ##                             stat               pvalue                 padj
    ##                        <numeric>            <numeric>            <numeric>
    ## purA           -12.0739159654347 1.45063311017942e-33  5.9149565067566e-31
    ## pyrF           -7.33145711355323 2.27663681408449e-13 6.18865773961967e-11
    ## carB           -5.87839956704021 4.14252019394635e-09 8.44556304540812e-07
    ## FECAFAII_02817 -3.96317245714851 7.39603135559959e-05  0.00634890902156997
    ## FECAFAII_01379 -4.20577445823379 2.60189616112496e-05  0.00282912842586321
    ## ...                          ...                  ...                  ...
    ## manZ_8         -2.51489861398936   0.0119066618630986    0.200260026876027
    ## FECAFAII_02283  -2.9009411236395  0.00372043774006288    0.105215657897355
    ## FECAFAII_01423 -2.49083191421285   0.0127444395994419    0.208326746371558
    ## FECAFAII_02359 -2.49003794338978   0.0127729458229036    0.208326746371558
    ## thiD           -2.47187363901044   0.0134407014949472    0.214042028935727
    ##                   weight
    ##                <numeric>
    ## purA                   1
    ## pyrF                   1
    ## carB                   1
    ## FECAFAII_02817         1
    ## FECAFAII_01379         1
    ## ...                  ...
    ## manZ_8                 1
    ## FECAFAII_02283         1
    ## FECAFAII_01423         1
    ## FECAFAII_02359         1
    ## thiD                   1

### Plot log fold change vs mean expression for all genes, red = p \< 0.05

``` r
plotMA(keptresOrdered, main='DESeq2: BH vs HSerum', ylim=c(-10,10), alpha = 0.05)
```

![](HSvsBH_files/figure-gfm/plotMA-1.png)<!-- -->

### PCA

``` r
keptrld <- rlogTransformation(keptdds, blind=TRUE)
```

    ## -- note: fitType='parametric', but the dispersion trend was not well captured by the
    ##    function: y = a/x + b, and a local regression fit was automatically substituted.
    ##    specify fitType='local' or 'mean' to avoid this message next time.

``` r
plotPCA(keptrld)
```

![](HSvsBH_files/figure-gfm/plotPCA-1.png)<!-- -->

### Effects of transformations on the variance

``` r
keptntd <- normTransform(keptdds)
meanSdPlot(assay(keptntd))
```

![](HSvsBH_files/figure-gfm/unnamed-chunk-6-1.png)<!-- -->

``` r
meanSdPlot(assay(keptrld))
```

![](HSvsBH_files/figure-gfm/unnamed-chunk-6-2.png)<!-- -->

### Plot count for the best gene (lowest pval)

``` r
plotCounts(keptdds, gene=which.min(keptresOrdered$padj), intgroup='condition', pch = 19 )
```

![](HSvsBH_files/figure-gfm/plotCounts-1.png)<!-- -->

### Top genes normalized counts heatmap

``` r
kepttopVarGenes <- head(order(rowVars(assay(keptrld)), decreasing=TRUE), 35)
heatmap.2(assay(keptrld)[kepttopVarGenes,], 
trace = "none", dendrogram="both", margins=c(5, 10), labRow = rownames(kepttopVarGenes), 
col=colorRampPalette(rev(brewer.pal(9, "RdBu")))(255))
```

![](HSvsBH_files/figure-gfm/heatmap-1.png)<!-- -->

``` r
# hmcol <- brewer.pal(11,'RdBu')
# nCounts <- counts(dds, normalized=TRUE)
# heatmap(as.matrix(nCounts[ row.names(topResults), ]), Rowv = NA, col = hmcol, mar = c(8,2))
```

### Heatmap of the count matrix

``` r
select <- order(rowMeans(counts(keptdds,normalized=TRUE)),
                decreasing=TRUE)[1:20]
pheatmap(assay(keptrld)[select,], cluster_rows=FALSE, show_rownames=FALSE,
         cluster_cols=FALSE)
```

![](HSvsBH_files/figure-gfm/unnamed-chunk-7-1.png)<!-- -->

``` r
pheatmap(assay(keptntd)[select,], cluster_rows=FALSE, show_rownames=FALSE,
         cluster_cols=FALSE)
```

![](HSvsBH_files/figure-gfm/unnamed-chunk-7-2.png)<!-- -->

### Sample-to-sample euclidian distance plot

``` r
sampleDists <- dist(t(assay(keptrld)))
sampleDistMatrix <- as.matrix( sampleDists )
colours <- colorRampPalette(rev(brewer.pal(9, "Blues")))(255)
heatmap.2(sampleDistMatrix, trace="none", col=colours)
```

![](HSvsBH_files/figure-gfm/pheatmap-1.png)<!-- -->

### ¿How many genes have a padj value smaller than 0.01?
``` r
sum(keptresOrdered$padj < 0.01, na.rm=TRUE)
```
````
20
````