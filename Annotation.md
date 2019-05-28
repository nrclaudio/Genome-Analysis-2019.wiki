# Genome Annotation

Once I had the genome finally assembled I proceeded to do structural / functional annotation. In order to do so, I used `Prokka`, which is a program specific for prokaryotic genomes. 

To run Prokka:

```bash
prokka Assembly.fasta --outdir /path/to/prokka_annotation/
```

Prokka has two different outputs, we have the general report:

* tmRNA: 1
* tRNA: 70
* rRNA: 18
* CDS: 3044

And the annotation files in different formats: `.gbk` and `.gff` being the most important and used ones. Although the amount of predicted CDS in my annotation is lower than the one in the paper's, it is a reasonable results. Reason for that is that my assembly is not exactly the same as theirs. There might be missing parts on my assembly that might have reduced the number of predicted CDS. 

- What types of features are detected by the software? Which ones are more reliable
a priori?
>tmRNA, tRNA, rRNA and CDS. In my opinion the more reliable predictions are the universally conserved RNA genes (tRNAs and rRNAs). 
- Why is more difficult to do the functional annotation in eukaryotic genomes?
>Because eukaryotic genomes have introns and exons, alternative splicing etc.
- How many genes are annotated as ‘hypothetical protein’? Why is that so? How
would you tackle that problem?
>I don't know how many, but I know that the annotation program is going to recall for hypothetical protein whenever it finds an open reading frame, if this ORF is not proven to express in vivo and characterised it won't be on the databases available. I would try to tackle the problem by doing a domain homology search. Although sequence identity won't prove causality it can lead us towards the right direction. 
