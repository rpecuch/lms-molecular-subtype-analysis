
# Leiomyosarcoma Transcriptomic Subtype Analysis

## Introduction

This repository contains an analysis of LMS samples from The Cancer Genome Atlas (TCGA) Sarcoma project (TCGA-SARC) to investigate whether three previously described transcriptomic subtypes can be reproduced independently of anatomical site of origin. In addition, this analysis aims to identify and characterize transcriptomic signatures associated with the resulting molecular subtypes.

Ultimately, this work seeks to further characterize the molecular heterogeneity of LMS and explore the potential for transcriptome-based molecular classification to inform future clinical studies and patient stratification.

## Environment Setup

### Prerequisites

Before getting started, ensure the following software is installed:

- Git
- RStudio
- R version 4.5.2

### Clone the Repository

Open RStudio and run the below commands in the Terminal.

```bash
git clone <repository-url>
cd <repository-name>
```

### Create and Activate the Environment

If the renv package has not already been installed, run the below command in the RStudio Console.

```R
install.packages("renv")
```

Run the below command in the RStudio Console. The necessary dependencies will be installed in an isolated environment.

```R
renv::restore()
```

## Code Execution

Open the lms_analysis.Rmd file. Select Knit to run all analysis steps, or alternatively execute each code chunk in order.

Note: If using the Knit option, in order to ensure that the correct environment will be used, please first select Knit --> Knit Directory and select "Project Directory".
