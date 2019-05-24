In order to know if my assembly has enough quality to proceed with it, I'm going to use `QUAST`. Quast is a pipeline program that uses several third party scripts to generally evaluate the quality of an assembly. I'd expect to ge at least a smaller number of contigs.

To run Quast:
```bash
quast.py assembly.fasta -R reference.fasta -o output_idr
```
>Reference used: [Enterococcus faecium](https://www.ncbi.nlm.nih.gov/genome/?term=Enterococcus+faecium+DO).

Out of Quast you get a lot of files. The most interesting ones are the main report, the alignment report, and the MUMmer plot. 

Taking a look at the main report:

|                  |                                | 
|------------------|--------------------------------| 
| Genome fraction (%)      | 98.119                         | 
| Duplication ratio        | 1.009                          | 
| # N's per 100 kbp        | 0.00                           | 
| # mismatches per 100 kbp | 3.89                           | 
| # indels per 100 kbp     | 4.21                           | 
| Largest alignment        | 2195416                        | 
| Total aligned length     | 3136310                        | 
| # contigs        | 8                              | 
| Largest contig   | 2773702                        | 
| Total length     | 3136314                        | 
| Reference length | 3168410                        | 
| GC (%)           | 37.79                          | 
| Reference GC (%) | 37.70                          | 
| N50              | 2773702                        | 
| NG50             | 2773702                        | 
| N75              | 2773702                        | 
| NG75             | 2773702                        | 
| L50              | 1                              | 
| LG50             | 1                              | 
| L75              | 1                              | 
| LG75             | 1                              | 
| LG75             | 1                              | 
| LG75             | 1                              | 
| LG75             | 1                              | 


* **N50** is the length for which the collection of all contigs of that length or longer covers at least half an assembly.

* **NG50** is the length for which the collection of all contigs of that length or longer covers at least half the reference genome.

* **N75** and **NG75** are defined similarly to N50 but with 75 % instead of 50 %.

* **L50 (L75, LG50, LG75)** is the number of contigs equal to or longer than N50 (N75, NG50, NG75). In other words, L50, for example, is the minimal number of contigs that cover half the assembly.

I've covered 98% percent of the reference genome length (3,16 Mb) with this assembly. The duplication ratio (1) is what we would've expected from a prokaryotic organism with a single copy genome (haploid). 

## Cummulative length plot
![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/Quast_Pilon_01.png)

### GC content plot
![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/Quast_Pilon_02.png)

Taking a look at the alignment report:

***

### Icarus plot

![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/Quast_Pilon_03.png)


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

***
### MUMmer plot
![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/Quast_Pilon_04.png)



One of the extra analyses proposed on the lab manual is to assemble the Nanopore and Illumina reads with `SPAdes`.  Spades is an hybrid assembly, meaning that it can take as input a combination of long and short reads. Why are we doing this? 