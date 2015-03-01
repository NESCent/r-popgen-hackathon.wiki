The goal of this page is to discuss ways to code population genetic data. Below is a table of the currently available classes to store population genetic data and their strengths and weaknesses.

Class (package) | Strengths | Weaknesses
--- | --- | ---
**DNAbin** (ape) | stores all sets of sequences (aligned or not) | less compact than 2-bit coding (but by a factor 4 at most) |
| | uses matrices (aligned) or lists so usual R's commands (`names`, `rownames`, `[`, `[[`, `$`) can be used | |
| | many `as.DNAbin` methods in ape (inc. from BioConductor) | |
| | efficient functions in ape (`dist.dna`, `seg.sites`, `base.freq`, `read.FASTA`) and in pegas (`haplotype`) | |
**loci** (pegas) | low memory usage | not really appropriate for some analyses (e.g., multivariate analyses)
| | all levels of ploidy and any number of alleles | |
| | genotypes can be phased | |
| | any kind of individual data can be associated in the data frame | |
| | efficient to compute genotype and allele frequencies | |
**genind** (adegenet) | stores allelic frequencies; ideal for multivariate analyses | requires more memory |
| | additional slots for individula data | less efficient to compute frequencies |
**genpop** (adegenet) | equivalent to genind at group level; ideal for multivariate analysis | requires more memory |
**genlight (adegenet) ** | stores binary SNPs using bit-level coding; very memory efficient | more computationally intensive to handle; less functionalities |
**other** | | |
**other** | | |



Possible lines of action:

- improve the efficiency of `loci2genind` and `genind2loci` in pegas
- explain, in the targeted vignette, why it's useful to have different classes