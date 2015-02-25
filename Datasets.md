## genetic marker data

#### Cattle breed microsatellites
* name: microbov
* source: package [adegenet](http://adegenet.r-forge.r-project.org/)
* size: 704 genotypes, 30 markers, 373 alleles

Here is some reproducible code to access the data:
```r
library(adegenet)
data(microbov)
microbov
```