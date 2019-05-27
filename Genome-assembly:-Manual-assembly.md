# Manual assembly

Having both assemblies, I corrected my first assembly (the one done with PacBio and Illumina reads) with the corresponding 6th plasmid sequence from SPAdes. To do so, I just manually switched the contig corresponding to the 6th plasmid in the PacBio assembly for the 6th plasmid's contig from SPAdes (NODE_8).  

After doing so I ran Quast again to check if the quality of my assembly was any better than before:

![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/Quast_BEST_01.png)

* **Complete genome** (total length: 2765010 bp, maximal covered length: 2765010 bp)

* **Plasmid 1** (total length: 223688 bp, maximal covered length: 213065 bp)

* **Plasmid 2** (total length: 9310 bp, maximal covered length: 9310 bp)

* **Plasmid 3** (total length: 32423 bp, maximal covered length: 32423 bp)

* **Plasmid 4** (total length: 17254 bp, maximal covered length: 12280 bp)

* **Plasmid 5** (total length: 55167 bp, maximal covered length: 50452 bp)

* **Plasmid 6** (total length: 65558 bp, maximal covered length: **62897** bp)

As I expected, the 6th plasmid was fully recovered after the manual assembly. 