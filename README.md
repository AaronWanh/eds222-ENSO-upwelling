# ENSO effects on upwelling in Coastal California

<img width="720" height="480" alt="easternPacific_vir_2016039" src="https://github.com/user-attachments/assets/a2f872cc-d371-434d-b3e6-7b7f305ae2eb" />

Image Credit: NASA Earth Observatory, California CoastalCurrent (2016).

## About: 
As El Niño approaches its strongest, we want be ready for the harmful effects that. The goal of this project is to investigate the relationship between the El Niño–Southern Oscillation (ENSO) and coastal upwelling in California from 1988 to 2026. By utilizing Coastal Upwelling Transport Index (CUTI) and Biologically Effective Upwelling Transport Index (BEUTI) values created by Environmental Research Division of NOAA’s Southwest Fisheries Science Center and comparing them to ENSO anomalies Oceanic Niño Index (ONI), we can examine how ENSO is associated with upwelling events. In order to expand our analyses, seasons and latitude were accounted for although in a smaller scale. We specifically chose ENSO events during the spring season because at this time is when El Niño is typically the strongest and looking at Northern California (39°N) and Southern California (33°N). Understanding these regional differences may help researchers anticipate changes in nutrient availability, marine productivity, and ecosystem responses during ENSO events.

## Repository Structure:
This repository contains a data folder that holds the BEUTI and CUTI CSV files that contains the index values, date, and latitude. It also contains the files and folders necessary to render a website style blog. However we have a gitignore file to prevent the large dataset from bloating the repository. The main code and graphs are within the blog-post.qmd in the reports folder. Finally the README.md file is a summary of what is contained inside the repository and what it accomplishes. 

```text
── README.md
    ├── _quarto.yml       
    ├── docs/       
    ├── output/    
    ├── R/          
    └── reports/
        └── blog-post.qmd
    └── data/
        ├── BEUTI_monthly.csv
        └── CUTI_monthly.csv
```

## Data:
The following three datasets are required to reproduce this analysis:

### Coastal Upwelling Transport Index (CUTI)
Measures net vertical water transport along the United States West Coast. Positive values indicate upwelling, while negative values indicate downwelling.
Source: Upwelling Indices for the U.S. West Coast

### Biologically Effective Upwelling Transport Index (BEUTI)
Measures net vertical nitrate transport, providing insight into the availability of nutrients delivered to surface waters through coastal upwelling.
Source: Upwelling Indices for the U.S. West Coast

### Oceanic Niño Index (ONI)
Represents a three-month running average of sea surface temperature anomalies within the Niño 3.4 region of the equatorial Pacific Ocean. This index is used to characterize ENSO conditions. The dataset is accessed directly through the R code. 
Source: NOAA Climate Prediction Center

## References:
* Chavez, F. P., Pennington, J. T., Castro, C. G., Ryan, J. P., Michisaki, R. P., Schlining, B., Walz, P., Buck, K. R., McFadyen, A., & Collins, C. A. (2002). Biological and chemical consequences of the 1997–1998 El Niño in central California waters. Progress in Oceanography, 54(1–4), 205–232. https://doi.org/10.1016/S0079-6611(02)00050-2
* Jacox, M. G. (n.d.). Upwelling indices for the U.S. West Coast. Retrieved December 10, 2026, from https://mjacox.com/upwelling-indices/
* Jacox, M. G., Fiechter, J., Moore, A. M., & Edwards, C. A. (2015). ENSO and the California Current coastal upwelling response. Journal of Geophysical Research: Oceans, 120(3), 1691–1702. https://doi.org/10.1002/2014JC010650
* NOAA Climate Prediction Center. (n.d.). Cold & warm episodes by season (ERSSTv6): Oceanic Niño Index (ONI). National Weather Service. Retrieved December 10, 2026, from https://www.cpc.ncep.noaa.gov/products/analysis_monitoring/enso/oni/v6/index.ph
* NOAA Fisheries. (2024, March 11). California Current ecosystem shows resilience to strong El Niño. https://www.fisheries.noaa.gov/feature-story/california-current-ecosystem-shows-resilience-strong-el-nino
* Quan, J. (2021, March 22). What is coastal upwelling and why is it important? Coastal and Marine Sciences Institute, University of California, Davis. https://marinescience.ucdavis.edu/blog/upwelling
* Jacox, M. G., Edwards, C. A., Hazen, E. L., & Bograd, S. J. (2018). Coastal upwelling revisited: Ekman, Bakun, and improved upwelling indices for the U.S. West Coast. Journal of Geophysical Research: Oceans, 123(10), 7332–7350. https://doi.org/10.1029/2018JC014187 
