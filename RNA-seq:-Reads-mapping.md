# Reads mapping

In order to count the transcripts for every gene, we need to get an alignment file first. To get that, I aligned the Illumina paired-end 100bp reads from the RNA-seq experiment to the assembled genome using `bowtie2`. As an experienced bioinformatician I ran `samtools` on the same command to transform the `.sam` file to `.bam` format and save some space. 

```bash
bowtie2 -x index_file -1 pair_1.fastq.gz -2 pair_2.fastq.gz -S alignment.sam
samtools view -Sb alignment.sam > alignment.bam
samtools sort alignment.bam
samtools index alignment.bam
rm alignment.sam
```
-What percentage of your reads map back to your contigs? Why do you think that
is?
> 94.23% overall alignment rate to the contigs. It is a pretty high alignment rate, due to the simplicity of the genome and the size of it. 
- What potential issues can cause mRNA reads not to map properly to gene in the
chromosome? Do you expect this to differ between prokaryotic and eukaryotic
projects?
>Mapping problems between mRNA reads and the genome can either underestimate or overestimate the read counts of a given gene, hence affecting the differential expression analysis afterwards. This problem is more accused in eukaryotes than in prokaryotes because of the differences in RNA processing and intron and exon contents. 
- Do you see big differences between replicates?
>There are currently no major differences in the mapping of the three biological replicates. This doesn't give us major information since the problems might come once we've done the differential expression analysis. 
