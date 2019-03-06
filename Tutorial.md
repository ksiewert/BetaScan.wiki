This page will walk you through how to use BetaScan, starting with vcf files and ending with Beta Scores. It uses the toolkit [glactools](https://grenaud.github.io/glactools/) to generate BetaScan format from vcfs. If you already have your data in BetaScan format, then you can skip the steps which use glactools.

The first decision you must make is if you are going to use an outgroup sequence. An outgroup sequence can be useful for two things:

1) **Calling ancestral alleles.** An ancestral allele is the older nucleotide at a position (the one that was in the population before the mutation caused a polymorphism at that basepair). This is how the Beta1 statistic using an outgroup.
2) **Calling substitutions.** Substitutions are positions at which the nucleotide in the outgroup (e.g. chimpanzee) is different than the nucleotide in your species of interest (e.g. human). Doing both this and (1) is how the Beta2 statistic uses an outgroup.

Using an outgroup sequence to do (1) improves power a good amount, while using it to do (2) improves power slightly. So if you do have an outgroup available, we recommend using it, but if not then you will still be well equipped for a genome-wide scan for balancing selection.

The sections below walk through how to generate BetaScores for two situations: no outgroup (Beta1* statistic), or using an outgroup either to call ancestral alleles (Beta1 statistic), or using the outgroup to call both ancestral alleles and substitutions (Beta2 statistic).

## Running BetaScan with no outgroup
If no outgroup is available, then we only need vcfs from your species of interest. As an example, we will use chromosome 6 from the 1000 genomes project, which contains the MHC region. The MHC contains many variants thought to be under balancing selection, so it's a good positive control.

We first obtain the 1000 genomes data. We need two files for glactools: the fasta file (human_g1k_v37.fasta.fai) which contains the reference genome, and the genotypes for the individuals (ALL.chr6.integrated_phase1_v3.20101123.snps_indels_svs.genotypes.vcf.gz). We then run these files through glactools vcfm2acf to convert them to acf format. This operation can take a few hours. Finally, we use glactools acf2betascan to convert from acf format to betascan. 
```
wget ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/human_g1k_v37.fasta.fai
wget ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20130502/ALL.chr6.phase3_shapeit2_mvncall_integrated_v5a.20130502.genotypes.vcf.gz
glactools vcfm2acf --onlyGT --fai human_g1k_v37.fasta.fai ALL.chr6.phase3_shapeit2_mvncall_integrated_v5a.20130502.genotypes.vcf.gz > 1kg_chr6.acf.gz
glactools acf2betascan --fold 1kg_chr6.acf.gz > 1kg_chr6.beta.txt

```

Or alternatively, the above commands all in one line. This allows you to generate betascan format without having intermediate files saved on your computer:
```
glactools vcfm2acf --onlyGT --fai <( wget -q -O /dev/stdout
ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/human_g1k_v37.fasta.fai
) <(wget -q -O /dev/stdout
ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/phase1/analysis_results/integrated_call_sets/ALL.chr6.integrated_phase1_v3.20101123.snps_indels_svs.genotypes.vcf.gz)
|  glactools acf2betascan --fold > 1kg_chr6.beta.txt

```
Now, we have a BetaScan formatted file. If we look at the top of this file, it looks like this:
```
63854	1	5008
63979	334	5008
63980	354	5008
73938	8	5008
86839	3	5008
```
This section covers basepairs 63854-86839 of chr6. Allele frequencies range from singletons to SNPs of frequency 354/5008. There are 5008 haploid genomes (i.e. 2504 diploids) in the vcf file at these positions. You'll notice that in this file all frequencies are the minor allele frequency (the frequency of the less common allele). This is because Beta1 uses a folded/minor allele site frequency spectrum.

We next want to run BetaScan. This will take a few minutes on a typical machine.
```
python BetaScan.py -i 1kg_chr6.beta.txt -fold -o 1kg_chr6.betascores.txt
```
The head of the output looks like:
```
Position	Beta1*
63854	-0.010156
63979	0.058091
63980	0.059494
73938	0.0
86839	0.0

```
The first column is the positions and the second column is the Beta1* scores. You'll notice that some of the scores are 0.0. This is because there are no SNPs within 500bp (the default window size on either side of the core SNP). If you sort the file by Beta Score, you'll see that the top scoring SNP is at position 32530754. This SNP is in the MHC region, which is reassuring.

For more details on running BetaScan see [the input format section of the wiki](https://github.com/ksiewert/BetaScan/wiki/Input-Format) and [the output section of the wiki](https://github.com/ksiewert/BetaScan/wiki/Output).

## Using an outgroup
We first obtain the 1000 genomes data as before. To call ancestral alleles we also need to have outgroup information. To do this glactools uses an epo file, which gives information about variant states in primate outgroups.
```
wget ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/human_g1k_v37.fasta.fai
wget https://sid.erda.dk/share_redirect/f2hHSEpl8w -O all.epo.gz
wget https://sid.erda.dk/share_redirect/et5TpffnmS -O all.epo.gz.tbi
wget ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20130502/ALL.chr6.phase3_shapeit2_mvncall_integrated_v5a.20130502.genotypes.vcf.gz
```
Next, we use these files to generate BetaScan format. The --useanc flag will cause glactools to use the chimpanzee information from the epo file to call ancestral/derived alleles and substitutions.
``` 
glactools vcfm2acf --onlyGT --epo all.epo.gz --fai human_g1k_v37.fasta.fai ALL.chr6.phase3_shapeit2_mvncall_integrated_v5a.20130502.genotypes.vcf.gz > 1kg_chr6.acf.gz
glactools acf2betascan --epo all.epo.gz --useanc 1kg_chr6.acf.gz > 1kg_chr6.beta.gz
```
Finally, to run BetaScan. If you want to use the Beta1 statistic, which does not use substitutions the command is:
```
python BetaScan.py -i 1kg_chr6.beta.txt -o 1kg_chr6.betascores.txt
```
If you want to use the Beta2 statistic:
```
python BetaScan.py -i 1kg_chr6.beta.txt -o 1kg_chr6.betascores.txt -B2 -theta 12.5
```
Here, 12.5 is an estimate of speciation time between human and chimpanzee (in coalescent units...see [Usage](https://github.com/ksiewert/BetaScan/wiki/Usage) for more info). This estimate was obtained using [the BALLET software](http://www.personal.psu.edu/mxd60/ballet.html). If you have an estimate of speciation time from a different source, you can use that. Unless the estimate of speciation time you use is wildly off, Beta scores should be fairly unaffected.


This tutorial covers only Beta scans with very few modifications to default parameters. We recommend looking into the -thetaMap and -std options if you want to standardize Beta (i.e. divide by the standard deviation). We also highly recommend changing the window size using the -w flag if your species has a different recombination rate than humans. For more information on these options and guidance on their values, see [the Usage page of the wiki](https://github.com/ksiewert/BetaScan/wiki/Usage).
