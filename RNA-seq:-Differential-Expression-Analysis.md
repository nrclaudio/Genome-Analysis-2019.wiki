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
library("EnhancedVolcano")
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

    ## How many genes after the first filtering step? [1] 2876

``` r
sig <- resOrdered [ which(abs(resOrdered$log2FoldChange) > 2 | abs(resOrdered$log2FoldChange) < 0.5),]
nrow(sig)
```

    ## [1] How many genes after the second filtering step? 1423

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



### Plot count for the best gene (lowest padj)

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

- What effect and implications has the p-value selection in the expression results?
> In technical terms, a P value is the probability of obtaining an effect (difference in expression between both conditions) at least as extreme as the one in your sample data, assuming the truth of the null hypothesis (no difference in expression between the conditions). Every gene has a p-value and an adjusted p-value associated with its log2FoldChange, choosing a lower p-value will exclude more genes whereas a higher p-value will be less strict with our data and will include more genes. But one should not just increase the pvalue threshold freely since it will increase the chances of doing Type I errors: rejecting the null hypothesis when it is actually true
- What is the q-value and how does it differ from the p-value? Which one should you
use to determine if the result is statistically significant?
> The q-values is de adjusted p-value. We need to adjust the p-value for multiple testing, if we have a 5% chance of Type I error in every gene, if we test thousands of genes, the False Discovery Rate increases fast. There are different ways of correcting the p-value, the Bonferroni correction and the False Discovery Rates correction being the most used ones. To test for significance we should look at the adjusted p-value.
- Do you need any normalization step? What would you normalize against? Does
DESeq do it?
>Yes, I'd normalize by the sequencing depth and RNA composition. Yes, in several steps. 1. Creates a pseudo-reference sample 2. Calculates ratio of each sample to the reference. 3. Calculate the normalization factor for each sample 4. Calculate the normalized count values using the normalization factor
- What would you do to increase the statistical power of your expression analysis?
>As statistical power is inversely correlated with the type II error rate ( 1 - beta), we can increase statistical power by increasing alpha. If we could redo the experiment the mos straightforward way to increase statistical power would be to increase the sample size.