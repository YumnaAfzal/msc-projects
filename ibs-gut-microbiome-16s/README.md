# Gut Microbial Diversity in IBS (16S rRNA V3-V4)

Reanalysis of public stool microbiome data to compare IBS patients with non-IBS controls, separately by sex.

## Data
NCBI BioProject [PRJNA981704](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA981704) (Pecyna et al., 2023, [doi:10.3390/ijms241310424](https://doi.org/10.3390/ijms241310424)).
40 samples: female IBS, female control, male IBS, male control (10 each).

## Methods
- mothur MiSeq SOP in Galaxy: quality filtering, SILVA alignment, chimera removal, classification, 97% OTUs
- R (phyloseq, vegan): Shannon diversity with Wilcoxon test; Bray-Curtis PCoA, PERMANOVA and betadisper
- MEGA: maximum-likelihood tree of the 50 most abundant OTUs (Kimura G+I, 100 bootstraps)

## Results
| Comparison | Shannon (Wilcoxon p) | PERMANOVA R² | PERMANOVA p |
|---|---|---|---|
| Female IBS vs female control | 0.393 | 0.074 | 0.043 |
| Male IBS vs male control | 0.164 | 0.059 | 0.268 |
| Male IBS vs female IBS | 0.436 | 0.056 | 0.352 |

Alpha diversity did not differ significantly. Community composition differed modestly between female IBS and control samples.

![PCoA of Bray-Curtis dissimilarity between samples](pcoa.png)

The groups overlap considerably, even where the female comparison was statistically significant.

## Phylogenetic analysis
![Maximum-likelihood tree of the 50 most abundant OTUs](phylogenetic-tree.png)

The 50 most abundant OTUs clustered mainly by phylum, not by IBS status or sex. Colours show the sample group of each representative sequence, not OTUs unique to that group.

## Limitations
Small groups (n=10). The female result is borderline and not corrected for multiple comparisons. Rarefaction curves did not fully plateau.
