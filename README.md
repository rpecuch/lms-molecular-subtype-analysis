
# Leiomyosarcoma Transcriptomic Subtype Analysis

## Introduction

This repository contains an analysis of LMS samples from The Cancer Genome Atlas (TCGA) Sarcoma project (TCGA-SARC) to investigate whether these three previously described transcriptomic subtypes can be reproduced independently of anatomical site of origin. In addition, this analysis aims to identify and characterize transcriptomic signatures associated with the resulting molecular subtypes.

Ultimately, this work seeks to further characterize the molecular heterogeneity of LMS and explore the potential for transcriptome-based molecular classification to inform future clinical studies and patient stratification.

## Environment Setup

### Prerequisites

Before getting started, ensure the following software is installed:

- Git
- RStudio
- Conda

### Clone the Repository

```bash
git clone <repository-url>
cd <repository-name>
```

### Create and Activate the Environment

```bash
conda env create -f environment.yml
conda activate lms-analysis
which R
```
*The final command displays the path to the R executable that needs to be copied to use in the next section. On Windows, "where" should be used in place of "which"

## Code Execution

To ensure that the activated conda environment is used when code is executed, please ensure all below steps are followed.

1. Open the lms_analysis.Rmd file from within RStudio.
2. Navigate to Tools → Global Options → General → R version → Change
3. Select the R executable located inside your Conda environment
3. Restart RStudio.
4. Select Knit to run all analysis steps, or alternatively execute each code chunk in order.
