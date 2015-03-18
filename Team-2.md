# Streamlining VCF data flow

Members:
* Thibaut Jombart (team lead)
* Emmanuel Paradis
* Klaus Schliep
* Jerome Goudet
* _your name goes here_

## Goals
* _goals go here_

## Status

Day 1:
* Reviewed what is available in R for working with VCF files. There is one package (`popgenome`), not very easy to use.
* Feedback sought: how big will your data files be in 5 years from now? 
   + my guess is 10<sup>6</sup> loci, on hundreds to thousands individuals (we are already at 10<sup>5</sup> loci, and sequencing costs keep falling) [jerome]
* Plan next to optimize `geneind` code to reduce memory consumption.
* Plan to interface `hierfstat` with `adegenet`and `pegas` by making use of the class `geneind` and `loci`

Day 2:
* able to read VCF for 1000 Genome project in less than a minute (not including genotype).
* reworking package '5' to load data faster, including ploidy
* now looking into how data can be moved faster and more seamlessly into `hierfstat` from `adegenet`
* Can perhaps also look into being compatible for individual-lacking VCF files? (Such as those from 1001 Arabidopsis genomes)

## Products

* _products go here_