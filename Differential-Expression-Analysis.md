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
counts = read.delim("~/MScBioinformatics/Period4/GA/stunning-garbanzo/results/transcriptomics/Counts/htseq_all_sample_count.tsv", header=F, row.names=1)
numc <- sapply(counts, is.factor)
counts[numc] <- lapply(counts[numc], function(x) as.numeric(as.character(x)))
counts <- na.omit(counts)
colnames(counts) = c("BH1", "SR1", "BH2", "SR2", "BH3", "SR3")
my.design <- data.frame(
  row.names = colnames( counts ),
  condition = c( "BH", "Serum", "BH", "Serum","BH", "Serum"),
  libType = c( "paired-end", "paired-end","paired-end","paired-end","paired-end","paired-end" )
)
conds <- factor(my.design$condition)
dds <- DESeqDataSetFromMatrix(countData = counts, colData = my.design, design = ~ condition)
featureData <- data.frame(gene=rownames(counts))
mcols(dds) <- DataFrame(mcols(dds), featureData)
```

### Pre-Filtering for reads with at least 10 counts

``` r
keep <- rowSums(counts(dds)) >= 10
dds <- dds[keep,]
```

### Refactor control and BH

``` r
dds$condition <- relevel(dds$condition, ref = "BH")
```

### Differential Expression analysis

``` r
dds <- DESeq(dds)
res <- results(dds, filterFun = ihw)
resOrdered <- res[order(res$log2FoldChange),]
nrow(resOrdered)
```

    ## [1] 2876

``` r
sig <- resOrdered [ which(abs(resOrdered$log2FoldChange) > 2 | abs(resOrdered$log2FoldChange) < 0.5),]
nrow(sig)
```

    ## [1] 1423

``` r
sig <- sig[ order(sig$log2FoldChange), ]
sig <- as.data.frame(sig)
head(sig, n=20)
```

    ##                    baseMean log2FoldChange      lfcSE       stat
    ## lacS            1638.962049      -6.080947 0.15354316 -39.604153
    ## lacC_2         17765.286875      -6.077151 0.10126980 -60.009511
    ## acpA_1         27510.049555      -5.735188 0.08669277 -66.155320
    ## FECAFAII_00647     5.042866      -5.700085 1.48047427  -3.850175
    ## fabD           33794.828691      -5.687958 0.07255449 -78.395665
    ## fruA_2         16009.424588      -5.529040 0.06297316 -87.799950
    ## fabG_1         36871.926568      -5.510325 0.06876219 -80.135975
    ## glcR_1         10899.966075      -5.455889 0.07468160 -73.055321
    ## fabZ_1         17430.916336      -5.341620 0.09592476 -55.685516
    ## treP_3          4560.956875      -5.332867 0.20732638 -25.722087
    ## fabF           40078.004307      -5.305763 0.07541511 -70.354119
    ## accB           23920.366352      -5.248234 0.08461292 -62.026398
    ## cfiB_1         55265.272318      -5.241347 0.05974841 -87.723621
    ## yvdD            3660.282261      -4.996069 0.09551315 -52.307654
    ## FECAFAII_00431     2.986054      -4.951950 1.56196749  -3.170329
    ## ahpC            5944.660440      -4.938552 0.08495169 -58.133651
    ## accD           27612.323614      -4.891192 0.07110562 -68.787692
    ## accA           27625.880605      -4.889962 0.07873164 -62.109231
    ## ddc            10063.062885      -4.816560 0.06338142 -75.993250
    ## yfmO_2            20.329069      -4.802612 0.81833360  -5.868770
    ##                       pvalue          padj weight
    ## lacS            0.000000e+00  0.000000e+00      1
    ## lacC_2          0.000000e+00  0.000000e+00      1
    ## acpA_1          0.000000e+00  0.000000e+00      1
    ## FECAFAII_00647  1.180334e-04  1.719677e-04      1
    ## fabD            0.000000e+00  0.000000e+00      1
    ## fruA_2          0.000000e+00  0.000000e+00      1
    ## fabG_1          0.000000e+00  0.000000e+00      1
    ## glcR_1          0.000000e+00  0.000000e+00      1
    ## fabZ_1          0.000000e+00  0.000000e+00      1
    ## treP_3         6.618631e-146 4.553871e-145      1
    ## fabF            0.000000e+00  0.000000e+00      1
    ## accB            0.000000e+00  0.000000e+00      1
    ## cfiB_1          0.000000e+00  0.000000e+00      1
    ## yvdD            0.000000e+00  0.000000e+00      1
    ## FECAFAII_00431  1.522666e-03  2.099323e-03      1
    ## ahpC            0.000000e+00  0.000000e+00      1
    ## accD            0.000000e+00  0.000000e+00      1
    ## accA            0.000000e+00  0.000000e+00      1
    ## ddc             0.000000e+00  0.000000e+00      1
    ## yfmO_2          4.390400e-09  7.449435e-09      1

### Top 50 results

``` r
n = 50
topResults <- rbind( resOrdered[ abs(resOrdered[,'log2FoldChange']) > 2, ][1:n,], 
                     resOrdered[ abs(resOrdered[,'log2FoldChange']) < 0.5, ][n:1,] )
topResults[c(1:5,(2*n-4):(2*n)), c('baseMean','log2FoldChange','padj')]
```

    ## log2 fold change (MLE): condition Serum vs BH 
    ##  
    ## DataFrame with 10 rows and 3 columns
    ##                        baseMean     log2FoldChange                 padj
    ##                       <numeric>          <numeric>            <numeric>
    ## lacS           1638.96204922891  -6.08094684074269                    0
    ## lacC_2         17765.2868754275  -6.07715136483351                    0
    ## acpA_1         27510.0495552995  -5.73518810450816                    0
    ## FECAFAII_00647 5.04286606118532  -5.70008504491402 0.000171967674466086
    ## fabD           33794.8286912533  -5.68795779564647                    0
    ## FECAFAII_01305 1461.48840111202 -0.493895221475464 1.91154244907492e-09
    ## gatA_3         252.748714294768 -0.494341898421819 0.000287961055009789
    ## FECAFAII_02823 104.068094443419 -0.494484445231963   0.0330573939142789
    ## ebgA           202.533713528896 -0.495078558451828   0.0025183309269841
    ## nagA           12188.5352057524 -0.498635453417903 1.60965021893617e-20

### Volcano plot

``` r
EnhancedVolcano(res,
    lab = rownames(res),
    x = 'log2FoldChange',
    y = 'padj',
    xlim=c(-6,6),
    xlab = bquote(~Log[2]~ 'fold change'),
    ylab = bquote(~-Log[10]~adjusted~italic(P)),
    pCutoff = 0.001,
    FCcutoff = 2,
    transcriptLabSize = 1,
    colAlpha = 1,
    cutoffLineType = 'blank',
    cutoffLineCol = 'black',
    legend=c('NS','Log2 FC','Adjusted p-value',
      'Adjusted p-value & Log2 FC'),
    legendPosition = 'bottom',
    legendLabSize = 10,
    legendIconSize = 3.0,
    hline = c(0.001, 10e-60, 10e-120, 10e-240, 10e-480),
    hlineCol = c('grey0', 'grey25','grey50','grey75', 'grey100'),
    hlineType = 'longdash',
    hlineWidth = 0.8,
    gridlines.major = FALSE,
    gridlines.minor = FALSE)
```

    ## Warning: One or more P values is 0. Converting to minimum possible value...

![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/unnamed-chunk-7-1.png)<!-- -->

### Plot log fold change vs mean expression for all genes, red = p \< 0.05

``` r
plotMA(dds, main='DESeq2: BH vs Serum', ylim=c(-10,10), alpha = 0.01)
```

![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/plotMA-1.png)<!-- -->

### PCA

``` r
rld <- rlogTransformation(dds)
plotPCA(rld, intgroup="condition")
```

![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/plotPCA-1.png)<!-- -->

### Effects of transformations on the variance

``` r
ntd <- normTransform(dds)
meanSdPlot(assay(ntd))
```

![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/unnamed-chunk-8-1.png)<!-- -->

``` r
meanSdPlot(assay(rld))
```

![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/unnamed-chunk-8-2.png)<!-- -->

### Plot count for the best gene (lowest pval)

``` r
plotCounts(dds, gene=which.min(resOrdered$padj), intgroup='condition', pch = 19 )
```

![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/plotCounts-1.png)<!-- -->

### Top genes normalized counts heatmap

``` r
topVarGenes <- head(order(rowVars(assay(rld)), decreasing=TRUE), 35)
heatmap.2(assay(rld)[topVarGenes,], 
trace = "none", dendrogram="both", margins=c(5, 10),
col=colorRampPalette(rev(brewer.pal(9, "RdBu")))(255))
```

![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/heatmap-1.png)<!-- -->

``` r
# hmcol <- brewer.pal(11,'RdBu')
# nCounts <- counts(dds, normalized=TRUE)
# heatmap(as.matrix(nCounts[ row.names(topResults), ]), Rowv = NA, col = hmcol, mar = c(8,2))
```

### Heatmap of the count matrix

``` r
select <- order(rowMeans(counts(dds,normalized=TRUE)),
                decreasing=TRUE)[1:20]
pheatmap(assay(rld)[select,], cluster_rows=FALSE, show_rownames=FALSE,
         cluster_cols=FALSE)
```

![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/unnamed-chunk-9-1.png)<!-- -->

``` r
pheatmap(assay(ntd)[select,], cluster_rows=FALSE, show_rownames=FALSE,
         cluster_cols=FALSE)
```

![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/unnamed-chunk-9-2.png)<!-- -->

### Sample-to-sample euclidian distance plot

``` r
sampleDists <- dist(t(assay(rld)))
sampleDistMatrix <- as.matrix( sampleDists )
colours <- colorRampPalette(rev(brewer.pal(9, "Blues")))(255)
heatmap.2(sampleDistMatrix, trace="none", col=colours)
```

![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/pheatmap-1.png)<!-- -->

### ¿How many genes have a padj value smaller than 0.001?

``` r
filterL2FCG2L05 <- (abs(resOrdered$log2FoldChange) > 2) | (abs(resOrdered$log2FoldChange) < 0.5)
filtered_res <- resOrdered[filterL2FCG2L05,]
sum(filtered_res$padj < 0.001, na.rm=TRUE)
```

    ## [1] 802
