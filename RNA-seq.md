# RNA-seq

## Experimental design

I compared the expression level of transcripts between two conditions (Human Serum and BHI). The experiment had 3 biological replicates per condition. The libraries for sequencing were generated using 100 bp paired-end strand-specific protocols.


![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/ED_RNAseq.png)

## Reads quality check and trimming

Before mapping the paired-end Illumina reads to the genome we have to check their quality. To do so, againg, I used FastQC:

Quality score before trimming             |  Adaptor content before trimming
:-------------------------:|:-------------------------:
![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/FastQC_RNA_01.png)  |  ![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/FastQC_RNA_02.png)

It looks like the reads have been already trimmed, but there's some residual universal adaptor content. I'm going to run `Trimmomatic` to get rid of these:

```bash
trimmomatic PE -phred33 pair_1.fastq.gz pair_2.fastq.gz pairedout_pair_1.fq.gz unpairedout_pair_1.fq.gz pairedout_pair_2.fq.gz unpairedout_pair_2.fq.gz ILLUMINACLIP:/sw/apps/bioinfo/trimmomatic/0.36/rackham/adapters/TruSeq3-PE-2.fa:2:25:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36
```
- How many reads have been discarded after trimming?
> Before the trimming the files contained on average 13800000 reads, after the trimming step the files contained on average 13600000 reads
- How can this affect your future analyses and results?
> Decreasing the amount of reads available is going to decrease the coverage, which in turn reduces the amount of data available. But the reads are higher in quality, meaning that we can better trust our results.
- How is the quality of your data after trimming?
> The quality is exactly the same because the reads were already processed before.
- What do the LEADING, TRAILING and SLIDINGWINDOW options do?
>LEADING removes low quality scores (default or user set) from the leading end of the reads. TRAILING does the same but in the trailing end. SLIDINGWINDOW is an average quality score (default or user set) for which trimmomatic will start trimming the read or not, depending if the condition is met.


Then, I ran again FastQC to see if something changed in the reads I got from Trimmomatic:

Quality score after trimming             |  Adaptor content after trimming
:-------------------------:|:-------------------------:
![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/FastQC_RNA_03.png)  |  ![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/FastQC_RNA_04.png)


As depicted in the figures, the overall quality didn't improve probably because the reads were already trimmed, but the adaptor content decreased after trimming. I will use the reads that were already trimmed due to disk space quota. 

## Reads mapping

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

## Reads count

Once we have an alignment file for every condition and biological replicate (remember we had 3 biological replicates per condition), we can count the reads for every transcript. This will allow us to infer the level of expression in both conditions. 

To do so, I ran `HTseq-count`. It takes as input an annotation file and a bam file:

```bash
for i in *_sorted.bam
do
htseq-count $i annotation.gtf -f bam -t CDS > $i.count
done
```
Out of this command I got a tab separated table with the counts for every gene. One table per condition and sample.

- What is the distribution of the counts per gene? Are most genes expressed? How
many counts would indicate that a gene is expressed?
> Drawing conclusions out of the raw counts is completely wrong. The distriution will look like a Poisson curve where most genes are low expressed and only a few are significantly expressed. The number of counts that would indicate expression is not trivial and would depend on the data and its distribution.
