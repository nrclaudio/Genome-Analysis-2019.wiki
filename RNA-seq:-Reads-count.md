# Reads count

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
