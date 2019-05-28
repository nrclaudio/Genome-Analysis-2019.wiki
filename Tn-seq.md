# Tn-seq

## Experimental design

I compared the expression level of a _mariner_ transposon mutant library. The experiment had 3 biological replicates per condition (Heat Inactivated Human Serum and BHI). The libraries for sequencing were generated using 50 bp single-end protocols.

![](https://github.com/Slakky/stunning-garbanzo/blob/master/images_github/ED_Tnseq.png)
## Analysis

The analysis with the Tn-seq data is the same as with the RNA-seq data as we are dealing with mRNA reads. The only difference is that when running trimmomatic I used the `-SE` flag since the reads are single-end instead of paired-end reads. The command for bowtie2 also changes because we are using single-end libraries:

```bash
for file in `ls single_end.fastq.gz | sed 's/.fastq.gz//'`; do
    trimmomatic SE ${file}.fastq.gz out_{file}_trimmed.fastq.gz -phred33 ILLUMINACLIP:/sw/apps/bioinfo/trimmomatic/0.36/rackham/adapters/TruSeq3-SE.fa:2:25:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:25
    bowtie2 -x index_assembly -U out_{file}_trimmed.fastq.gz -p 2  | samtools sort -o out_{file}.bam
    samtools index alignment_{file}.bam
done
```

After this we can run HTseq-count to get the counts per gene the same way as with the RNA-seq data. After that we will get a tab separated table with the read counts for every gene for every replicate and condition.

