# Antibiotic resistance genes

**Enterococcus faecium** is hazardous to humans. Hence, doctors and scientists have always tried to kill it using different drugs, such antibiotics. The most popular and used one is Vancomycin, although it's pretty aggressive with the patient it is pretty effective. Recently a new   **E. faecium** strain has arisen in the hospitals, E745. This new strain is known to be vancomycin resistant, but are there any other antibiotic resistance genes we should worry about?

In order to find out I ran ABRicate, a program specifically designed to BLAST sequences against different antibiotic resistance genes databases. In my case I ran the program with the default database, ResFinder, using my assembly as input:

```bash
abricate assembly.fasta
```

* dfrG_1 - 6th plasmid (Trimethoprim resistance gene)
* msr(C)_1 - main chromosome (Macrolide-Lincosamide-StreptograminB resistance gene)
* aac(6')-Ii_1 - main chromosome (Aminoglycosides family resistance gene)
* VanHAX - 2nd plasmid (Vancomycin resistance genes)

We already knew the bacteria was Vancomycin resistance so it's reassuring to know that it shows in the results. The Aminoglycoside resistance gene was probably acquired through HGT but it's not increasing the fitness of the bacteria since it is Gram-positive and this kind of antibiotics only affect Gram-negative bacteria.