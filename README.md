# Visualizing fire scars through false color and EJI factors
## EDS 220 Final Project
![A Pacific Palisades neighborhood in the aftermath of the Palisades Fire](15791047_011125-cc-ap-palisades-fire-neighborhood-gone-1280-img.jpg)
A Pacific Palisades neighborhood in the aftermath of the Palisades Fire. Photo credit: AP Photo/John Locher, [ABC7](https://abc7.com/post/wildfire-photos-show-destruction-deadly-southern-california-fires-palisades-eaton/15777981/)

## About
This repository contains materials for the final project blog post for the course [EDS 220 - Working with Environmental Datasets](https://meds-eds-220.github.io/MEDS-eds-220-course/). This course is part of the [UCSB Masters in Environmental Data Science](https://bren.ucsb.edu/masters-programs/master-environmental-data-science). This repo contains 3 Jupyter Notebooks analyzing the impacts of the January 2025 Eaton and Palisades Fires. The first notebook, `false-color-imagery.ipynb` visualizes the burn scars from the fire through false color satellite imagery. The second one, `eji-palisades-eaton.ipynb` explores the . Finally, `palisades-eaton-analysis` contains the blog post combining the analyses and walking the reader through each step. All notebooks contain the necessary script to clean the data and perform the specified analysis.

## Repository Structure
```
eds220-hwk4
     └── README.md 
     └── palisades-eaton-analysis.ipynb       # Blog post combining analyses
     └── false-color-imagery.ipynb            # Script for analysis Part 1
     └── eji-palisades-eaton.ipynb            # Script for analysis Part 2
     └── .gitignore 
        └── data                                       # Contains all data used in the analyses
           └── Palisades_Perimieter_20250121           # Contains Palisades perimeter shapefile
           └── Eaton_Perimieter_20250121               # Contains Eaton perimeter shapefile
           └── landsat8-2025-02-23-palisades-eaton.nc  # NetCDF satellite data for area of interest
           └── EJI_2024_California/                    # EJI Data for California counties
```

## Data
The false imagery analysis utilizes two datasets. The first is the shapefiles of the perimeters of both Eaton and Palisades fires. The data were originally pulled from CAL FIRE's Historical Fire Perimeter Dataset. The data were downloaded as two files from the [County of Los Angeles Open Data site](https://egis-lacounty.hub.arcgis.com/maps/ad51845ea5fb4eb483bc2a7c38b2370c/about). The second dataset includes landsat 8 satellite imagery of the area around the fire perimeters from 02/23/2025. The data were originally retrieved from the [Microsoft Planetary Computer data catalog](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2) and clipped for the purposes of this assignment by the course instructor. The clipped data can be found in [this Google Drive](https://drive.google.com/drive/folders/1USqhiMLyN8GE05B8WJmHabviJGnmAsLP) under `landsat8-2025-02-23-palisades-eaton.nc`. The second analysis uses the same fire perimeter data along with the 2024 Environmental Justice Index (EJI) for California downloaded from [ASTAR](https://www.atsdr.cdc.gov/place-health/php/eji/eji-data-download.html) in the geodatabase format.

## References
- California State Auditor. (2026, December 1). The Palisades and Eaton Fires: Challenges related to evacuation alerts, water pressure, and emergency planning complicated local jurisdictions' responses (Report No. 2025-114). https://www.auditor.ca.gov/reports/2025-114/  
-  Galaz García, C. (n.d.). EDS 220 - working with environmental datasets. Github.Io. Retrieved November 20, 2026, from https://meds-eds-220.github.io/MEDS-eds-220-course/
- NASA Earth Observatory. (2014, March 14). Why is that Forest Red and that cloud blue? How to interpret a false-color satellite image. NASA Science. https://science.nasa.gov/earth/earth-observatory/how-to-interpret-a-false-color-satellite-image
- Landsat Missions. (2021, November 12). Common landsat band combinations. USGS. https://www.usgs.gov/media/images/common-landsat-band-combinations
- USGS. (2024, May 31). What are the band designations for the landsat satellites? | U.S. geological survey. Www.Usgs.Gov. https://www.usgs.gov/faqs/what-are-band-designations-landsat-satellites

### Data References
- CAL FIRE. (2025). _Palisades and Eaton Dissolved Fire Perimeters (2025)_ \[dataset]. County of Los Angeles Open Data. https://egis-lacounty.hub.arcgis.com/maps/ad51845ea5fb4eb483bc2a7c38b2370c/about
- Centers for Disease Control and Prevention and Agency for Toxic Substances Disease Registry. (2024) Environmental Justice Index. https://atsdr.cdc.gov/place-health/php/eji/eji-data-download.html
- Earth Resources Observation and Science (EROS) Center. (2020). Landsat 8-9 Operational Land Imager / Thermal Infrared Sensor Level-2, Collection 2 \[dataset]. U.S. Geological Survey. https://doi.org/10.5066/P9OGBGM6