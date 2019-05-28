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

## Antibiotic resistance genes

Being a bacteria that infects humans it's interesting to look for antibiotic resistance genes since we'll need to keep those in mind when developing new drugs. 

There are a lot of databases with the sequences of known antibiotic resistance genes. One example of these databases is `ResFinder`. To find candidate sequences in my assembly I ran [`ABRicate`](https://github.com/tseemann/abricate), which looks for sequences in ResFinder using `BLAST`:

```bash
abricate assembly.fasta
```
The output from ABRicate is a tab separated table containing the antibiotic resistance genes found in the genome:
|                                         |                                   |         |         |              |             |                 |     |        |        |           |          |                                                | 
|-----------------------------------------|-----------------------------------|---------|---------|--------------|-------------|-----------------|-----|--------|--------|-----------|----------|------------------------------------------------| 
| Improved_PilonAssembly_15-05-2019.fasta | NODE_8_length_62897_cov_74.024920 | 26817   | 27314   | dfrG_1       | 1-498/498   | =============== | 0/0 | 100.00 | 100.00 | resfinder | AB205645 | resfinder~~~dfrG_1~~~AB205645 dfrG_1           | 
| Improved_PilonAssembly_15-05-2019.fasta | tig00000001_pilon                 | 743512  | 744990  | msr(C)_1     | 1-1479/1479 | =============== | 0/0 | 100.00 | 98.99  | resfinder | AY004350 | resfinder~~~msr(C)_1~~~AY004350 msr(C)_1       | 
| Improved_PilonAssembly_15-05-2019.fasta | tig00000001_pilon                 | 2471910 | 2472458 | aac(6')-Ii_1 | 1-549/549   | =============== | 0/0 | 100.00 | 99.64  | resfinder | L12710   | resfinder~~~aac(6')-Ii_1~~~L12710 aac(6')-Ii_1 | 
| Improved_PilonAssembly_15-05-2019.fasta | tig00000019_pilon                 | 4980    | 7586    | VanHAX_2     | 1-2607/2607 | =============== | 0/0 | 100.00 | 100.00 | resfinder | M97297   | resfinder~~~VanHAX_2~~~M97297 VanHAX_2         | 
| Improved_PilonAssembly_15-05-2019.fasta | tig00000019_pilon                 | 37402   | 40007   | VanHAX_2     | 1-2607/2607 | ========/====== | 2/3 | 99.92  | 99.89  | resfinder | M97297   | resfinder~~~VanHAX_2~~~M97297 VanHAX_2         | 


