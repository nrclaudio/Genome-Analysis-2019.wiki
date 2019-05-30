# Genome assembly overview

My assembly has:

* 3,17 Mbp
* 8 contigs
* 8 gaps (being 0,46% of the genome's length)
* N50 = 2773702
* 3044 CDS

![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/genomeassemblyOV.png)

As we can see on the figure, the main chromosome and the plasmids were reconstructed successfully. Four antibiotic resistance genes were found and were properly located on the genome as well.

# Gene expression

As seen on the corresponding section, only 20 genes were differentially expressed (log2FC > 2) and found to be significant (padj < 0.01). Out of these 20 genes I'd like to pinpoint the following genes that have less expression levels on Serum (meaning they are essential for growth in this media):

* purA
* pyrF
* pyrC
* manZ_5
* dgaR_5
* purH
* carB
* dacA
* clsA_2
* ldtA
* tkt

There are three major biological relevant processes in this list: carbohydrate metabolism, DNA biosynthesis and cell membrane physics.

When it comes to the carbohydrate metabolism manZ_5 encode for a protein that may be part of the glucose uptake system, explaining why this bacteria can grow in such a nutrient poor media. Even if there's little sugar content in blood, the essentiality of this gene for its growth is telling us that it plays an important role on its survival. 

purA and purH are genes responsible in the biosynthesis of purines. Purines are not only involved in DNA biosynthesis but also in ATP anabolism, it's reasonable to think that these genes are essential to grow in such harsh conditions. These genes together with pyrF and pyrC also contribute, as said previously, to DNA biosynthesis, seem to hint towards an increased transcription or growth rate in this medium. 

Finally, clsA_2 and lyt_A are genes responsible for the cell membrane physical properties, which may contribute to an increased fitness of the bacteria in this media.

# Final thoughts

Finding essential genes is an important step in finding new drug targets to reduce fitness of a given organism. In this case I have proven through a bioinformatic analysis that the genes previously mentioned may constitute a good starting point for future experimental research in _Enterococcus faecium_. 