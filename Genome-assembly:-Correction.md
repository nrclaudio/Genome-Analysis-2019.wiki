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

If, instead, we take a look at the GC content and adaptor content of the reads, we can see that both contents are consistent between the pairs of reads.

GC content pair 1             |  GC content pair 2
:-------------------------:|:-------------------------:
![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/FastQ_Illumina_01-2.png)  |  ![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/FastQ_Illumina_02-2.png)

Adaptor content pair 1             |  Adaptor content pair 2
:-------------------------:|:-------------------------:
![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/FastQ_Illumina_01-3.png)  |  ![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/FastQ_Illumina_02-3.png)

This, and the fact that the quality scores (first two plots) didn't drop too much, I decided not to trim my reads and use them as they are.