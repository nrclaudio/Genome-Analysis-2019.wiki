# Genome Annotation

Once I had the genome finally assembled I proceeded to do structural / functional annotation. In order to do so, I used `Prokka`, which is a program specific for prokaryotic genomes. 

To run Prokka:

```bash
prokka Assembly.fasta --outdir /path/to/prokka_annotation/
```

Prokka has two different outputs, we have the general report:

** tmRNA: 1
** tRNA: 70
** rRNA: 18
** CDS: 3044

And the annotation files in different formats: `.gbk` and `.gff` being the most important and used ones. Although the amount of predicted CDS in my annotation is lower than the one in the paper's, it is a reasonable results. Reason for that is that my assembly is not exactly the same as theirs. There might be missing parts on my assembly that might have reduced the number of predicted CDS. 



