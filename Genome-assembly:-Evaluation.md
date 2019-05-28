# Assembly evaluation

In order to know if my assembly has enough quality to proceed with it, I'm going to use `QUAST`. Quast is a pipeline program that uses several third party scripts to generally evaluate the quality of an assembly. I'd expect to ge at least a smaller number of contigs. 

To run Quast:
```bash
quast.py assembly.fasta -R reference.fasta -o output_idr
```
>Reference used: [Enterococcus faecium](https://www.ncbi.nlm.nih.gov/genome/?term=Enterococcus+faecium+DO).

Out of Quast you get a lot of files. The most interesting ones are the main report, the alignment report, and the MUMmer plot. 

Taking a look at the main report of the analysis of both assemblies:

|                             |                |             | 
|-----------------------------|----------------|-------------| 
| Assembly                    | Paper assembly | My assembly | 
| # contigs (>= 0 bp)         | 7              | 8           | 
| # contigs (>= 1000 bp)      | 7              | 8           | 
| # contigs (>= 5000 bp)      | 7              | 8           | 
| # contigs (>= 10000 bp)     | 6              | 7           | 
| # contigs (>= 25000 bp)     | 5              | 5           | 
| # contigs (>= 50000 bp)     | 4              | 2           | 
| Total length (>= 0 bp)      | 3168410        | 3136314     | 
| Total length (>= 1000 bp)   | 3168410        | 3136314     | 
| Total length (>= 5000 bp)   | 3168410        | 3136314     | 
| Total length (>= 10000 bp)  | 3159100        | 3128014     | 
| Total length (>= 25000 bp)  | 3141846        | 3103592     | 
| Total length (>= 50000 bp)  | 3109423        | 2992679     | 
| # contigs                   | 7              | 8           | 
| Largest contig              | 2765010        | 2773702     | 
| Total length                | 3168410        | 3136314     | 
| Reference length            | 2765010        | 3168410     | 
| GC (%)                      | 37.70          | 37.79       | 
| Reference GC (%)            | -              | 37.70       | 
| N50                         | 2765010        | 2773702     | 
| NG50                        | 2765010        | 2773702     | 
| N75                         | -              | 2773702     | 
| NG75                        | -              | 2773702     | 
| L50                         | 1              | 1           | 
| LG50                        | -             | 1           | 
| L75                         | 1              | 1           | 
| LG75                        | -              | 1           | 
| # misassemblies             | -              | 7           | 
| # misassembled contigs      | -              | 5           | 
| Misassembled contigs length | -              | 3052985     | 
| # local misassemblies       | -              | 0           | 
| # unaligned mis. contigs    | -              | 0           | 
| # unaligned contigs         | -              | 0 + 0 part  | 
| Unaligned length            | -              | 0           | 
| Genome fraction (%)         | -              | 98.119       | 
| Duplication ratio           | -              | 1.009        | 
| # N's per 100 kbp           | -              | 0.00        | 
| # mismatches per 100 kbp    | -              | 3.89        | 
| # indels per 100 kbp        | -              | 4.21        | 
| Largest alignment           | -              | 2195416     | 
| Total aligned length        | -              | 3136310     | 
| NA50                        | -              | 2195416     | 
| NGA50                       | -              | 2195416     | 
| NA75                        | -              | 578286      | 
| NGA75                       | -              | 578286      | 
| LA50                        | -              | 1           | 
| LGA50                       | -              | 1           | 
| LA75                        | -              | 2           | 
| LGA75                       | -              | 2           | 

* **N50** is the length for which the collection of all contigs of that length or longer covers at least half an assembly.

* **NG50** is the length for which the collection of all contigs of that length or longer covers at least half the reference genome.

* **N75** and **NG75** are defined similarly to N50 but with 75 % instead of 50 %.

* **L50 (L75, LG50, LG75)** is the number of contigs equal to or longer than N50 (N75, NG50, NG75). In other words, L50, for example, is the minimal number of contigs that cover half the assembly.

We can see that the main difference is that while I got 8 contigs out of my assembler, the paper assembly has 7 contigs. The authors of the paper were able to reconstruct the main chromosome with one large contig (I was able as well) and the rest of the contigs corresponded to the other plasmids this bacteria has. I have one additional contig, probably due to an increased number of gaps in the assembly that `Canu` was not able to resolve. Moreover, while the author's assembly has 4 contigs bigger than 50000 bp, I have only 2. The reasons behind this phenomena can be multiple:

* I used `Canu` while the authors used `Celera`.
* The decision of not trimming my Illumina reads might have affected the overall assembly, although that's unlikely since the rest of my colleagues got the same number of contigs even after trimming the reads.
* The options I used to run `Canu` or `Pilon` were not strict enough with the processing, hence I lost precision. 

I've covered 98% percent of the reference genome length (3,16 Mb) with this assembly. The duplication ratio (1) is what we would've expected from a prokaryotic organism with a single copy genome (haploid). The number of indels and mismatches is reasonably low. N50 and L50 values are good as well and almost identical between my assembly and the author's. N50 is 2773702, which is the length of the largest contig, which covers more than half of the whole genome. In consequence, the L50 value is 1. 

### Cummulative length plot
![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/Quast_Pilon_01.png)

### GC content plot
![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/Quast_Pilon_02.png)


Taking a look at the alignment report:

***

### Icarus plot

![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/Quast_Pilon_03.png)

As we can see on the plot, the worst part of my assembly is the one corresponding to the plasmids, where we can find some misassembled blocks. Even though those are not present on the paper's assembly, that's possibly because they were able to correct the assembly with the contigs from another assembler (`SPADes`) and gap closing PCRs. Nonetheless the results are quite promising since I can reconstruct the whole chromosome as well as 5 more plasmids, the 6th plasmid needs a little bit more of manual handling [future reference]().

| Reference genome                                                           | My assembly       | 
|----------------------------------------------------------------------------|-------------------| 
| CP014529.1_Enterococcus_faecium_strain_E745__complete_genome               | tig00000001_pilon | 
| CP014529.1_Enterococcus_faecium_strain_E745__complete_genome               | tig00000001_pilon | 
| CP014531.1_Enterococcus_faecium_strain_E745_plasmid_pl2__complete_sequence | tig00000019_pilon | 
| CP014531.1_Enterococcus_faecium_strain_E745_plasmid_pl2__complete_sequence | tig00000019_pilon | 
| CP014534.1_Enterococcus_faecium_strain_E745_plasmid_pl5__complete_sequence | tig00000020_pilon | 
| CP014533.1_Enterococcus_faecium_strain_E745_plasmid_pl4__complete_sequence | tig00000025_pilon | 
| CP014535.1_Enterococcus_faecium_strain_E745_plasmid_pl6__complete_sequence | tig00000027_pilon | 
| CP014532.1_Enterococcus_faecium_strain_E745_plasmid_pl3__complete_sequence | tig00000029_pilon | 
| CP014532.1_Enterococcus_faecium_strain_E745_plasmid_pl3__complete_sequence | tig00000029_pilon | 
| CP014532.1_Enterococcus_faecium_strain_E745_plasmid_pl3__complete_sequence | tig00000029_pilon | 
| CP014530.1_Enterococcus_faecium_strain_E745_plasmid_pl1__complete_sequence | tig00000464_pilon | 
| CP014534.1_Enterococcus_faecium_strain_E745_plasmid_pl5__complete_sequence | tig00000464_pilon | 
| CP014530.1_Enterococcus_faecium_strain_E745_plasmid_pl1__complete_sequence | tig00000464_pilon | 
| CP014530.1_Enterococcus_faecium_strain_E745_plasmid_pl1__complete_sequence | tig00000465_pilon | 
| CP014530.1_Enterococcus_faecium_strain_E745_plasmid_pl1__complete_sequence | tig00000465_pilon | 

The identification of the plasmids was successful after the assembly (which was one of the extra analyses proposed), although as I said earlier and as is depicted on the following results, the 6th plasmid it's not been fully reconstructed (less than 50%):

* **Complete genome** (total length: 2765010 bp, maximal covered length: 2765010 bp)

* **Plasmid 1** (total length: 223688 bp, maximal covered length: 213065 bp)

* **Plasmid 2** (total length: 9310 bp, maximal covered length: 9310 bp)

* **Plasmid 3** (total length: 32423 bp, maximal covered length: 32423 bp)

* **Plasmid 4** (total length: 17254 bp, maximal covered length: 12280 bp)

* **Plasmid 5** (total length: 55167 bp, maximal covered length: 50452 bp)

* **Plasmid 6** (total length: 65558 bp, maximal covered length: 26288 bp)

***
### MUMmer plot
![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/Quast_Pilon_04.png)

There are two major missalignments (top left and right corners) between my assembly and the paper's. The first one is expected since we are assembling a circular genome and the assembler might have taken the origin from a different position than in the author's assembly. The other event is more worrying but it's something we already knew from the previous reports, my plasmids are not properly assembled according to the reference assembly (top right corner). 

# Synteny analysis

Although Synteny is usually carried out in different species to look at conservation of homologous genes and gene order, I did a synteny analysis using `ACT` to do the analysis between my assembly and the paper's assembly. I expected to see something similar to what I've already confirmed with the previous dotplot. 

![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/act_chromosome-chromosome-annotated.png)

As seen on the comparison there is one major inversion on the main chromosome. This is due to -as stated above- the different interpretation of origin between the assemblers because of the circularity of the genome. 

