# Canu assembly with PacBio reads

In order to assemble the _Enterococcus faecium_ genome we are going to first use PacBio long reads (already available and softlinked on the `projectdata` folder). Since we are working with such a relatively small genome, having long reads will allow us to assemble the genome with a low number of contigs. 

We use [Canu](https://canu.readthedocs.io/en/latest/) instead of Celera, which is the assembler used in the original paper. This allow us to skip the previous processing steps of quality check and trimming, since the assembler does that for us. 

This software, unlike others used in this pipeline can take as input a folder where all the reads are located, this makes it easier to run the code, because we can simply run:

```bash
canu -p canu.04-04-2019 -d canu_outdir.04-04-2019 genomeSize=3.1m -pacbio-raw /home/clno2215/stunning-garbanzo/data/genomics/raw_data/*_PacBio_* 
```

```bash
canu genomeSize=3.1m -pacbio-raw PacBio.fq.gz 
```
The output of the program will be located in the `canu.04-04-2019`, as specified on the command. If we take a look at the most relevant output files from `Canu`:

-canu.04-04-2019.contigs.fasta 
-canu.04-04-2019.contigs.gfa 
-canu.04-04-2019.contigs.layout 
-canu.04-04-2019.contigs.layout.tigInfo 
-canu.04-04-2019.correctedReads.fasta.gz 
-canu.04-04-2019.trimmedReads.fasta.gz 
-canu.04-04-2019.unassembled.fasta 

If we inspect `canu.04-04-2019.contigs.layout.tigInfo`, we will get useful information about our assembly:

```bash
cat canu.04-04-2019.contigs.layout.tigInfo | tr "\\t" ","  > canu.04-04-2019.contigs.layout.tigInfo.csv
```

|#tigID|tigLen                       |coordType|covStat                                      |coverage|tigClass|sugRept|sugCirc|numChildren|
|------|-----------------------------|---------|---------------------------------------------|--------|--------|-------|-------|-----------|
|1     |2773595                      |ungapped |3547.40                                      |36.21   |contig  |no     |yes    |12040      |
|19    |40016                        |ungapped |47.43                                        |28.58   |contig  |no     |yes    |143        |
|20    |44600                        |ungapped |117.06                                       |10.52   |contig  |no     |no     |64         |
|25    |12415                        |ungapped |13.89                                        |4.50    |contig  |no     |no     |7          |
|27    |26279                        |ungapped |63.11                                        |5.99    |contig  |no     |no     |19         |
|29    |11988                        |ungapped |18.16                                        |6.46    |contig  |no     |no     |11         |
|86    |7860                         |ungapped |0.00                                         |1.00    |unassm  |no     |no     |1          |
|87    |7338                         |ungapped |0.00                                         |1.00    |unassm  |no     |no     |1          |
|88    |7628                         |ungapped |0.00                                         |1.00    |unassm  |no     |no     |1          |

As we can see we got a large contig (#tigID = 1) with high coverage. This probably corresponds to the whole bacterial chromosome, while the other contigs, smaller and with less coverage, correspond to the different plasmids of the bacteria.

The chromosome is already circularised (as shown in the column sugCirc) so my initial idea of running `circlator` is discarded at this moment. The coverage seems good enough to keep the chromosome but we have a bunch of contigs with low coverage.

Now we can use the short length Illumina reads to correct the assembly. 

# Assembly correction with Illumina short reads

Because the less accurate nature of long reads, nowadays we mostly follow an hybrid assembly approach. That is assembling with long reads (in our case PacBio reads) and then correcting the assembly with accurate but less resolutive short reads (in our case Illumina reads). 

But first we need to make sure that our reads have enough quality to proceed with the analysis (adapter content, GC content, length...), all this parameters would jeopardise our assembly.

## FastQC quality check

The command used to run FastQC is pretty simple and straightforward

```bash
fastqc *_Illumina_* -o /path/to/results/
```

- What is the structure of a FASTQ file?
> FASTQ stands for FASTA QUALITY and as its name suggests it contains information about the sequences (nucleotides) as well as the quality assigned to every nucleotide. The quality will vary depending on the sequencer and method used since those use different base calling algorithms and procedures that can lead to errors
- How is the quality of the data stored in the FASTQ files? How are paired reads
identified?
> The data is stored as ASCII characters. These characters can be translated into a number using either of the two quality scores available: phred33 or phred64. Paired end reads are identified in the identifier section of every sequence. In this string we can find information about the sequencing itself (flowcell, run etc.). If a read corresponds to a read pair (paired end reads) the header will contain either a 1 or a 2 at the end, specifying that the read is the first or second pair. 

- How is the quality of your data?

If we take a look at the output of FastQC:

**Per base quality scores**

![Pair reads 1](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/FastQ_Illumina_01.png) 
![Pair reads 2](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/FastQ_Illumina_02.png)

Both figures are showing quantiles referring to the distribution of the quality scores per base. We can see how on the second figure (representing the the second pair of the reads) the quality scores at the end have more deviation (represented by bigger quantiles), meaning there is a lot of variability between the read's quality. This will probably be due to the sequencing technology used with Illumina sequencers: sequencing by synthesis. As the nucleotides are incorporated to the molecule, some molecules in the flowcell will fail to incorporate those. This will create out-synced molecules that at the end of the sequencing run will receive a faded or less intense light signal and therefore can be miss-called. 

If, instead, we take a look at the GC content and adaptor content of the reads, we can see that both contents are consistent between the pairs of reads. Moreover there seems to be no adaptors on the reads, which means they've probably been already trimmed.

GC content pair 1             |  GC content pair 2
:-------------------------:|:-------------------------:
![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/FastQ_Illumina_01-2.png)  |  ![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/FastQ_Illumina_02-2.png)

Adaptor content pair 1             |  Adaptor content pair 2
:-------------------------:|:-------------------------:
![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/FastQ_Illumina_01-3.png)  |  ![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/FastQ_Illumina_02-3.png)

This, and the fact that the quality scores (first two plots) didn't drop too much, I decided not to trim my reads and use them as they are.

# Illumina reads alignment to the assembly

Because the less accurate nature of long reads, nowadays we mostly follow an hybrid assembly approach. That is, assembling with long reads (in our case PacBio reads) and then correcting the assembly with accurate but less resolutive short reads (in our case Illumina reads). 

As we've seen in [this section](https://github.com/Slakky/stunning-garbanzo/wiki/Genome-assembly:-Read-quality-control), the quality of the Illumina reads according to my criteria is enough to proceed further with the analyses without trimming. 

In order to align the short reads to the assembly I used `bwa-mem`, which needs an indexed `.fasta` file as input. This will create a collection of reads that bwa uses to create the alignment. The command to run bwa-men is the following:

```bash
bwa index \.fasta file\
bwa mem -M -p bwa -t 2 \indexed fasta\ \reads_1\ \reads_2\  > alignment.sam
```

```bash
bwa mem -M -p bwa -t 2 assembly_indx.fasta Illumina_1.fq.gz Illumina_2.fq.gz
```
`.sam` alignment files are not compiled and weight a lot, because of this, we need to convert it to `.bam` format, sort it(sort alignments by leftmost coordinates) and then index it again. With that purpose I used `samtools`:

```bash
samtools view -Sb alignment.sam > alignment.bam
samtools sort alignment.bam
```


-What is the structure of a SAM file, and how does it relate to a BAM file?
> A SAM file is an alignment file containing coordinates for every sequence of length N of DNA that aligns to the reference. It also contains some additional information related to the quality of the alignment. On the other hand, a BAM file is the binary compressed binary representation of the SAM file. 

# Assembly correction with Pilon

As this hybrid assembly approach is broadly used, there are plenty of tools available that can correct an assembly  with some extra alignment information. In my case I used `Pilon` which takes as input the assembled fasta as well as the alignment file generated with the short Illumina reads mapped against this assembly. Pilon uses read alignment analysis to identify inconsistencies between the input genome and the evidence in the reads. It then attempts to make improvements to the input genome.

```bash
pilon --genome assembly.fasta --frags alignment.bam --outoput pilon_output --fix all --threads 2 --changes --verbose
```
One of the output files from `Pilon` is a file with all the changes made by Pilon to the original assembly. Most of the changes are single nucleotide changes, but there are some larger indel or block substitution events and some gap filling (Pilon does not tell us which one is exactly). 

* Single nucleotide changes:

* * tig00000001:47144 tig00000001_pilon:47144 . A


* Bigger events:

* * tig00000019:27756-28038 tig00000019_pilon:27757-28039 GTGTAAACCTTTCTGTTACTCTT [...]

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

It seems like the misassemblies and rearrangements haven't changed compared to the previous assembly. 

# Manual assembly

Having both assemblies, I corrected my first assembly (the one done with PacBio and Illumina reads) with the corresponding 6th plasmid sequence from SPAdes. To do so, I just manually switched the contig corresponding to the 6th plasmid in the PacBio assembly for the 6th plasmid's contig from SPAdes (NODE_8).  

After doing so I ran Quast again to check if the quality of my assembly was any better than before:


|                                   | 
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
| LGA75                       | -              | 2           | |-----------------------------------| 
| Improved_PilonAssembly_15-05-2019 | 
| 8                                 | 
| 8                                 | 
| 8                                 | 
| 7                                 | 
| 5                                 | 
| 3                                 | 
| 3172924                           | 
| 3172924                           | 
| 3172924                           | 
| 3164624                           | 
| 3140202                           | 
| 3055576                           | 
| 8                                 | 
| 2773702                           | 
| 3172924                           | 
| 3168410                           | 
| 37.71                             | 
| 37.70                             | 
| 2773702                           | 
| 2773702                           | 
| 2773702                           | 
| 2773702                           | 
| 1                                 | 
| 1                                 | 
| 1                                 | 
| 1                                 | 
| 7                                 | 
| 5                                 | 
| 3052985                           | 
| 0                                 | 
| 0                                 | 
| 0 + 0 part                        | 
| 0                                 | 
| 99275                             | 
| 1009                              | 
| 0.00                              | 
| 3.85                              | 
| 4.07                              | 
| 2195416                           | 
| 3172920                           | 
| 2195416                           | 
| 2195416                           | 
| 578286                            | 
| 578286                            | 
| 1                                 | 
| 1                                 | 
| 2                                 | 
| 2                                 | 
