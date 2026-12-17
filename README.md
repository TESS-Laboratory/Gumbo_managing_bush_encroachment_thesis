

# Project overview

This repository supports research on managing bush encroachment on a holistically 
managed rangeland in a semi-arid African savanna, conducted in partnership with Shangani Holistic
as part of the Oppenheimer Programme in African Landscape Systems (OPALS; https://opals-exeter.org/). 

This study assessed how targeted bush-encroachment management interventions impacted 
woody plant densities across life-history stages and the cascading effects on grass
productivity and community composition.

The repository contains raw and processed data, analysis scripts, and output figures.

A static version of this repo is available at: (https://doi.org/10.5281/zenodo.22797687)

Contact: Tapiwa Gumbo (tg488@exeter.ac.uk) and/or Andrew Cunliffe (a.cunliffe@exeter.ac.uk)

Use of this code is licensed under Licence: GNU GPL v3

---


## **Repository contents**

## Scripts

|Script |   Description |
|---|---|
| `Scripts/scripts01_taxonomic_harmonisation.R` | Taxonomic harmonisation for grasses and woody plants using the World Flora Online backbone. |
| `Scripts/scripts02_qaqc_grasses.R` | Quality assurance and quality control for grass survey data. |
| `Scripts/scripts03_qaqc_woody.R` | Quality assurance and quality control for woody plant survey data. |
| `Scripts/scripts04_analysis.R` | Statistical analysis and figure generation for woody plants and grasses.|

<<<<<<< HEAD
### Data

Input data are split into *DATA/Raw/* (original field data, never edited) and *DATA/Processed/* (files created by the scripts or by data cleaning).

=======

### Data

Input data are split into *DATA/Raw/* (original field data, never edited) and *DATA/Processed/* (files created by the scripts or by data cleaning).

>>>>>>> 9503e81aa97353edce97a0903e77201a3bc73204
| File | Description |
|------|-------------|
| *DATA/Raw/March2026/Grasses2426OG.csv* | Grass survey data (2024 and 2026), as entered, before cleaning and taxonomic harmonisation. |
| *DATA/Raw/March2026/WOODYP2426OG.csv* | Woody plant survey data (2024 and 2026), as entered, before cleaning and taxonomic harmonisation. |
| *DATA/Raw/SHR_DPM_height_biomass_calibration_2025.csv* | Disc pasture meter settling heights and harvested dry grass biomass (April 2025), used to calibrate grass biomass estimates. |
| *DATA/Raw/Coordinates/Coordinates GEODE+garmin/Coordinates SHR.xlsx* | Approximate plot locations recorded with a handheld Garmin GPS (see the *Readme.txt* in the same folder). |
| *DATA/Raw/WFO_Backbone/classification.csv*  | World Flora Online taxonomic backbone needed by *01_taxonomic_harmonisation.R*. The WFO backbone Version 2025-12 was downloaded from www.worldfloraonline.org/downloadData on 13/01/2026. Due to its size, the file is excluded from GitHub and must be downloaded separately and placed in WFO_Backbone/ within the project directory.  |
| *DATA/Processed/March2026/Grasses2426Updated1.csv* | Cleaned grass survey data (2024 and 2026), output of *02_qaqc_grasses.R*. |
| *DATA/Processed/March2026/WOODYP2426.csv* | Cleaned woody plant survey data (2024 and 2026), output of *03_qaqc_woody.R*. |
| *DATA/Processed/GEODE_Subplot_area.csv* | Subplot areas calculated from high-precision Geode GNSS coordinates of the subplot corners. |
| *DATA/Processed/Harmonised Taxonomisation/Harmonised_WPspp26.csv* | Woody plant species names harmonised against the World Flora Online backbone, output of *01_taxonomic_harmonisation.R*. |
| *DATA/Processed/Harmonised Taxonomisation/Harmonised2026b_GRspp.csv* | Grass species names harmonised against the World Flora Online backbone, output of *01_taxonomic_harmonisation.R*. |

## Outputs
|File |    Description |
|:---|:---|
| `Outputs/` |    Figures generated from analysis script. | 

---

## **Getting started**

   Clone this repository and review the project overview and repository structure before running the analysis.

## 1. Cloning the repository:
a.From terminal

  git clone https://github.com/TESS-Laboratory/Gumbo_et_al_managing_bush_encroachment_thesis.git

b.From RStudio

   File → New Project → Version Control → Git
   Paste the repository URL: https://github.com/TESS-Laboratory/Gumbo_et_al_managing_bush_encroachment_thesis
   Choose a local directory → Create Project

## 2. Setting up the R environment

This project uses *renv* to ensure reproducibility. 

**Install the pinned package versions:**

*renv::restore()*

**If renv is not yet installed:**

   *install.packages("renv")*
   
   *renv::restore()*

## 3. Running the analysis

  Unless otherwise stated, scripts should be run in numerical order:

   1.`scripts01_taxonomic_harmonisation.R`  
  
   2.`scripts02_qaqc_grasses.R` 
  
   3.`scripts03_qaqc_woody.R`  
  
   4.`scripts04_analysis.R` 

   
---  
## **ACKNOWLEDGEMENTS** 

We sincerely thank the Oppenheimer Programme in African Landscape Systems (OPALS), 
supported by Oppenheimer Generations Research and Conservation, 
the University of Exeter, Sarah Turvill, and Shangani Holistic Ranch, for their 
financial and institutional support. 
