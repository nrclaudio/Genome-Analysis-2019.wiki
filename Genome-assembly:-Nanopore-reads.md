# Genome assembly with Nanopore and Illumina reads

In order to try to improve my assembly I used Nanopore long reads in conjunction with short paired-end Illumina reads to build another assembly. This time the tool of choice was `SPAdes`. Which is an hybrid assembler that can take long and short reads as input, giving as a result an improved long-read assembly. 

To run SPAdes:

```bash
spades.py -t 2 --nanopore Nanopore.fasta.gz  -1 Illumina_1_clean.fq.gz -2 Illumina_2_clean.fq.gz 
```

# Nanopore assembly evaluation

By repeating the same evaluation procedure as in the Canu assembly (running `Quast`), I got these results for the Nanopore assembly:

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
| # contigs (>= 0 bp)         | 7              | 54           | 
| # contigs (>= 1000 bp)      | 7              | 16           | 
| # contigs (>= 5000 bp)      | 7              | 13           | 
| # contigs (>= 10000 bp)     | 6              | 10           | 
| # contigs (>= 25000 bp)     | 5              | 9           | 
| # contigs (>= 50000 bp)     | 4              | 8           | 
| Total length (>= 0 bp)      | 3168410        | 3140603     | 
| Total length (>= 1000 bp)   | 3168410        | 3133879     | 
| Total length (>= 5000 bp)   | 3168410        | 3125776     | 
| Total length (>= 10000 bp)  | 3159100        | 3105991     | 
| Total length (>= 25000 bp)  | 3141846        | 3093608     | 
| Total length (>= 50000 bp)  | 3109423        | 3062274     | 
| # contigs                   | 7              | 18           | 
| Largest contig              | 2765010        | 986763     | 
| Total length                | 3168410        | 3135284      | 
| Reference length            | 2765010        | 3168410     | 
| GC (%)                      | 37.70          | 37.67       | 
| Reference GC (%)            | -              | 37.70       | 
| N50                         | 2765010        | 840748     | 
| NG50                        | 2765010        | 840748     | 
| N75                         | -              | 266941     | 
| NG75                        | -              | 266941     | 
| L50                         | 1              | 2           | 
| LG50                        | -             | 2           | 
| L75                         | 1              | 4           | 
| LG75                        | -              | 4           | 
| # misassemblies             | -              | 5           | 
| # misassembled contigs      | -              | 2           | 
| Misassembled contigs length | -              | 279324     | 
| # local misassemblies       | -              | 0           | 
| # unaligned mis. contigs    | -              | 0           | 
| # unaligned contigs         | -              | 1 + 1 part  | 
| Unaligned length            | -              | 6126           | 
| Genome fraction (%)         | -              | 98.44      | 
| Duplication ratio           | -              | 1.003        | 
| # N's per 100 kbp           | -              | 0.00        | 
| # mismatches per 100 kbp    | -              | 30.89        | 
| # indels per 100 kbp        | -              | 4.94        | 
| Largest alignment           | -              | 986343     | 
| Total aligned length        | -              | 3128738     | 
| NA50                        | -              | 840748     | 
| NGA50                       | -              | 840748     | 
| NA75                        | -              | 201456      | 
| NGA75                       | -              | 201456      | 
| LA50                        | -              | 2           | 
| LGA50                       | -              | 2           | 
| LA75                        | -              | 4           | 
| LGA75                       | -              | 4           | 

* **N50** is the length for which the collection of all contigs of that length or longer covers at least half an assembly.

* **NG50** is the length for which the collection of all contigs of that length or longer covers at least half the reference genome.

* **N75** and **NG75** are defined similarly to N50 but with 75 % instead of 50 %.

* **L50 (L75, LG50, LG75)** is the number of contigs equal to or longer than N50 (N75, NG50, NG75). In other words, L50, for example, is the minimal number of contigs that cover half the assembly.

We can see that the main difference is that while I got 18 contigs out of my assembler, the paper assembly has 7 contigs. I have eleven additional contigs. It seems like the SPAdes assembly has resulted in a more scattered assembly,  probably due to the high number of mismatches (30,21%) that have hardened the assembly graph resolving for SPAdes.

### Cummulative length plot
![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/Quast_NP_01.png)

### GC content plot
![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/Quast_NP_02.png)


Taking a look at the alignment report:

***

### Icarus plot

![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/Quast_NP_03.png)

Even though the assembly is not as good as we'd have wished, the usability of it resides on the possible reconstruction of the 6th plasmid. As it's seen on the above plot, the 6th plasmid was successfully reconstructed with the SPAdes assembly.

***
### MUMmer plot
![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/Quast_Pilon_04.png)

It seems like the misassemblis and rearrangements haven't changed compared to the previous assembly.  