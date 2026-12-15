# Enhancers transcriptomics

Scripts and analysis notes for characterizing enhancer and promoter activity in the *Drosophila melanogaster* genome. The repository includes an analysis of overlaps between DNase-hypersensitive sites (DHSs), STARR-seq peaks, and promoter regions, as well as a script for strand-specific transcription analysis.

The scripts depend on input files, precomputed overlaps, and R objects from earlier analysis steps. They are research scripts rather than a standalone, end-to-end pipeline.

## Repository contents

| File | Purpose |
| --- | --- |
| `Overlapping_STARR_TSS.R` | Prepares DHS and promoter regions, reads precomputed BEDTools overlaps with STARR-seq peaks, and creates PCA plots showing overlap status. |
| `OLD_Bidirectional_analysis.R` | Legacy analysis of plus- and minus-strand transcription, including bidirectional DHS classification and comparisons between GFP and KD conditions. |
| `Annex_2_Duplicates_elimination.pdf` | Supporting analysis notes on duplicate removal. |
| `Annex_3_EdgeR_DE_analysis.pdf` | Supporting EdgeR differential-expression analysis. |
| `Annex_5_DESeq2_DE_analysis.pdf` | Supporting DESeq2 differential-expression analysis. |
| `Annex_7_Characterization.pdf` | Supporting characterization analysis. |
| `Annex_8_Overlapping_STARR_TSS.pdf` | Supporting STARR-seq, DHS, and TSS overlap analysis. |

## Requirements

- R
- `ggplot2` for plotting in `Overlapping_STARR_TSS.R`
- BEDTools to generate the overlap files read by `Overlapping_STARR_TSS.R`
- The relevant *Drosophila melanogaster* genome annotation and coordinate files

`OLD_Bidirectional_analysis.R` uses base R functions. Package and tool versions are not pinned in the repository.

## Inputs and setup

The analysis inputs are not included. The scripts also contain machine-specific paths that must be updated for your environment.

### `Overlapping_STARR_TSS.R`

This script expects objects and files from earlier workflow steps:

- An R object named `full`, with row names representing genomic intervals and a `final` classification column.
- PCA results named `pca_res` and `prop_var`.
- A precomputed DHS-to-STARR overlap file named `DHS_STARR_intersect.bed`.
- A GTF annotation file named `fly_sorted.gtf`.
- A precomputed TSS/STARR/DHS overlap file named `TSS_STARR_DHS.bed`.

The script writes intermediate BED files for DHS and promoter regions. It uses BEDTools overlap results that must be generated before those results are read into R. The paths in the script currently point to a local `ProjectX` directory and need to be changed.

The promoter intervals are estimated from exons adjacent to start codons in the GTF annotation. Confirm that the annotation, chromosome names, and coordinate conventions match the STARR-seq and DHS files.

### `OLD_Bidirectional_analysis.R`

This script expects `EM.plus.tab` and `EM.minus.tab` in the configured working directory. It uses fixed column names and sample labels for the NF4T and QLAA GFP/KD comparisons, and writes `NF4T_BD.txt` and `QLAA_BD.txt`.

## Running the scripts

`Overlapping_STARR_TSS.R` is not self-contained: the repository does not include the earlier PCA workflow that creates `full`, `pca_res`, and `prop_var`. Run it in an R session after creating those objects, supplying the required overlap files, and updating the paths.

After configuring its working directory and supplying `EM.plus.tab` and `EM.minus.tab`, run the legacy analysis with:

```r
source("OLD_Bidirectional_analysis.R")
```

Review the sample labels, input formats, thresholds, and genomic coordinate assumptions before using either script with new data.

## Outputs

`Overlapping_STARR_TSS.R` writes intermediate BED files and creates PCA plots for STARR-seq overlap and promoter overlap.

`OLD_Bidirectional_analysis.R` writes `NF4T_BD.txt` and `QLAA_BD.txt`, containing the condition-specific bidirectional transcription results.

## Reproducibility and scope

The repository does not include the underlying expression data, genomic annotation, precomputed overlap files, or all upstream analysis steps. Record the genome build, annotation release, input provenance, software versions, and any changes to paths or thresholds used for each analysis.

The PDF annexes provide supporting analysis documentation, but the scripts still require their source data and upstream workflow objects.

## Citation and license

No associated publication or citation is identified in the repository files. Add the relevant citation if these scripts support a publication or dataset.

The repository does not include a `LICENSE` file, so reuse and redistribution terms are unspecified. Add a license that reflects the authors’ intent before inviting reuse.
