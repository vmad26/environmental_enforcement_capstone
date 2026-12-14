# Environmental Justice Index and Clean Air Act Enforcement Activity
## Overview
This repository contains the working materials, data, and analysis developed in fulfillment of the the capstone requirement for the Yale School of the Environment's – Environmental Data Science Certificate Program.

The study investigates the relationship between a community's environmental justice index and environmental enforcement activity under the Clean Air Act. The types of environmental enforcement activity explored are inspections and serious enforcement indicators like high priority violations and formal enforcement.
## Background
The frequency and intensity of environmental inspections, violations, and enforcement actions at regulated facilities are often influenced by factors such as facility sector, political priorities, violation history, and the resources available to federal and state programs. While these influences are well recognized, there is limited research on whether a facility’s location within a community with environmental injustices is associated with compliance monitoring and enforcement activity. 
### Research Questions
-	Are facilities in communities with high environmental justice indexes (EJIs) more or less likely to be inspected?
-	If a serious violation is identified, are facilities in communities with high EJIs more or less likely to receive formal enforcement?
-	If formal enforcement occurs, are penalties lower in communities with high EJIs?
  
## Data Sources
Primary sources of data information, with descriptions on how to access. 
1. Environmental Compliance History Online datasets, downloaded from the EPA's [CAA ECHO dashboard](https://echo.epa.gov/trends/comparative-maps-dashboards/state-air-dashboard?view=dash). Accessed 11/15/2026. <br>
>
> `facility_data_raw` <br>
> -From ECHO dashboard -> Facilities dropdown menu -> Details -> Download <br>
> `inspection_history_raw` <br>
> -From ECHO dashboard -> Compliance Monitoring Activities dropdown menu -> Details -> Download <br>
>
2. Facility Registry Service, EPA's State Combined CSV Download Files [webpage](https://www.epa.gov/frs/geospatial-data-download-service) Accessed 12/14/2026. <br>  
> `facility_naics_codes_raw` <br>
> -From webpage, download zip file -> "A combined National Zip file of 732 MB is available [here](https://ordsext.epa.gov/FLA/www3/state_files/national_combined.zip)" -> NATIONAL_NAICS_FILE.CSV
>
3. Centers for Disease Control and Prevention and Agency for Toxic Substances Disease Registry. [2024 Environmental Justice Index](https://atsdr.cdc.gov/place-health/php/eji/eji-data-download.html). Accessed 11/15/2026. <br>
> `EJI_data_raw` <br>
-Data Download -> CSV File -> Go

### File Organization
>`01_raw_data/` Original EPA and CDC data, described above. <br>
>`02_processed_data/`
> Processed and transformed datasets <br>
>`03_processing_scripts/`
> Data cleaning scripts for processed and transformed datasets <br>
> `04_analysis_scripts/`
> Analysis scripts for generating final figures and results <br>
> `05_outputs/`
> Final figures and tables <br>
> `06_archive/`
> Old versions or otherwise unused information
>
## How to Run the Code (in progress)
All scripts are written in R using Google Colab notebooks. These scripts run in chronological order. Individual folder READMEs may contain additional information on processing and analysis steps. <br>
> to do: create mounting script so do not need to repeat in every script <br>
>`03_processing_scripts/facility_data_processing.ipynb`<br>
>`03_processing_scripts/naics_codes_processing.ipynb` <br>
>`03_processsing_scripts/facility_inspection_processing.ipynb` <br>
