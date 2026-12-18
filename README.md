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
Primary data sources, with access instructions:

1. Environmental Protection Agency | Environmental Compliance History Online (ECHO) datasets, downloaded from [EPA’s CAA ECHO dashboard webpage](https://echo.epa.gov/trends/comparative-maps-dashboards/state-air-dashboard?view=dash). Accessed 11/15/2026.  
   - `facility_data_raw`: ECHO dashboard → **Facilities** → **Details** → **Download**  
   - `inspection_history_raw`: ECHO dashboard → **Compliance Monitoring Activities** → **Details** → **Download**  

2. Environmental Protection Agency | Facility Registry Service, [EPA State Combined CSV Download Files webpage](https://www.epa.gov/frs/geospatial-data-download-service). Accessed 12/14/2026.  
   - `facility_naics_codes_raw`: Webpage → **select the national combined ZIP file** ([link](https://ordsext.epa.gov/FLA/www3/state_files/national_combined.zip)) → **NATIONAL_NAICS_FILE.CSV**  

3. Centers for Disease Control and Prevention | Agency for Toxic Substances and Disease Registry, [2024 Environmental Justice Index webpage](https://atsdr.cdc.gov/place-health/php/eji/eji-data-download.html). Accessed 11/15/2026.  
   - `EJI_data_raw`: Webpage → **Data Download** → **CSV File** → **Go**

### File Organization
>`01_raw_data/`
> Original EPA and CDC data, described above. <br>
>`02_processed_data/`
> Processed and transformed datasets <br>
>`03_processing_scripts/`
> Data cleaning scripts for processed and transformed datasets <br>
>`04_analysis_scripts/`
> Analysis scripts for generating final figures and results <br>
> `05_outputs/`
> Final figures and tables <br>
> `06_archive/`
> Old versions or otherwise unused information
>
## How to Run the Code
All scripts are written in R using Google Colab notebooks. These scripts run in chronological order. Individual folder READMEs may contain additional information on processing and analysis steps. <br>
>`03_processing_scripts/a_mount_&_directory_processing`
> Mounts google drive and sets working directory <br>
>`03_processing_scripts/b_universe_identification_processing.ipynb`
> Identifies universe of CAA major source facilities active every year from 2017-2026 <br>
>`03_processing_scripts/c_facility_inspection_processing.ipynb`
> Creates list of inspections at universe during evaluation timeframe <br>
>`03_processsing_scripts/d_universe_details_processing.ipynb`
> Adds industry codes and environmental justice scores to every facility in universe <br>
>`04_analysis_scripts/a_universe_characteristics.ipynb` Creates summary visualizations of universe characteristics <br>

## Next Steps
- [ ] Identify and clean datasets for serious violations, formal enforcement, and penalties for universe
- [ ] Run summary statistics
- [ ] Decide appropriate statistical analysis + run analysis
- [ ] Create visuals
