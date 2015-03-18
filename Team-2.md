# Streamlining VCF data flow

Members:
* Thibaut Jombart (team lead)
* Emmanuel Paradis
* Klaus Schliep
* Jerome Goudet
* Nik Grunwald
* _your name goes here_

## Goals
* _goals go here_

## Status

* Reviewed what is available in R for working with VCF files. There is one package (`popgenome`), not very easy to use.
* Feedback sought: how big will your data files be in 5 years from now? 
   + my guess is `r 10^6` loci, on hundreds to thousands individuals (we are already at `r 10^5` loci, and sequencing costs keep falling) [jerome]
 
* Plan next to optimize `geneind` code to reduce memory consumption.
* Plan to interface `hierfstat`with `adegenet`and `pegas` by making use of the class `geneind` and `loci`


## Products

* _products go here_