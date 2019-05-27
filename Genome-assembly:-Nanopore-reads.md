# Genome assembly with Nanopore and Illumina reads

In order to try to improve my assembly I used Nanopore long reads in conjunction with short paired-end Illumina reads to build another assembly. This time the tool of choice was `SPAdes`. Which is an hybrid assembler that can take long and short reads as input, giving as a result an improved long-read assembly. 

To run SPAdes:

```bash
spades.py -t 2 --nanopore Nanopore.fasta.gz  -1 Illumina_1_clean.fq.gz -2 Illumina_2_clean.fq.gz 
```