# Illumina reads alignment to the assembly

Because the less accurate nature of long reads, nowadays we mostly follow an hybrid assembly approach. That is, assembling with long reads (in our case PacBio reads) and then correcting the assembly with accurate but less resolutive short reads (in our case Illumina reads). 

As we've seen in [this section](https://github.com/Slakky/stunning-garbanzo/wiki/Genome-assembly:-Read-quality-control), the quality of the Illumina reads according to my criteria is enough to proceed further with the analyses without trimming. 

In order to align the short reads to the assembly I used `bwa-mem`, which needs an indexed `.fasta` file as input. This will create a collection of reads that bwa uses to create the alignment. The command to run bwa-men is the following:

```bash
bwa index \.fasta file\
bwa mem -M -p bwa -t 2 \indexed fasta\ \reads_1\ \reads_2\  > alignment.sam
```
`.sam` alignment files are not compiled and weight a lot, because of this, we need to convert it to `.bam` format, sort it(sort alignments by leftmost coordinates) and then index it again. With that purpose I used `samtools`:

```bash
samtools view -Sb alignment.sam > alignment.bam
samtools sort alignment.bam
```
# Assembly correction with Pilon

As this hybrid assembly approach is broadly used, there are plenty of tools available that can correct an assembly  with some extra alignment information. In my case I used `Pilon` which takes as input the assembled fasta as well as the alignment file generated with the short Illumina reads mapped against this assembly. Pilon uses read alignment analysis to identify inconsistencies between the input genome and the evidence in the reads. It then attempts to make improvements to the input genome.

```bash
pilon --genome assembly.fasta --frags alignment.bam --outoput pilon_output --fix all --threads 2 --changes --verbose
```
