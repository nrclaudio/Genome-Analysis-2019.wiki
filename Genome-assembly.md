In order to assemble the _Enterococcus faecium_ genome we are going to first use PacBio long reads (already available and softlinked on the `projectdata` folder). Since we are working with such a relatively small genome, having long reads will allow us to assemble the genome with a low number of contigs. 

We use [Canu](https://canu.readthedocs.io/en/latest/) instead of Celera, which is the assembler used in the original paper. This allow us to skip the previous processing steps of quality check and trimming, since the assembler does that for us. 

This software, unlike others used in this pipeline can take as input a folder where all the reads are located, this makes it easier to run the code, because we can simply write:

```bash
canu -p canu.04-04-2019 -d canu_outdir.04-04-2019 genomeSize=3.1m -pacbio-raw /home/clno2215/stunning-garbanzo/data/genomics/raw_data/*_PacBio_* 
```