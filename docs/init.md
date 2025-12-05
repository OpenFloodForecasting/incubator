# OpenFF: Open Flood Forecasting

![OpenFF Logo](images/open-ff-logo.png)

# Goals

- **Flood-risk forecasting**  
  Develop a robust capability for predicting flood risks using integrated hydrological and hydrodynamic models, with the Kelani River (Sri Lanka) as the primary case study.

- **Automated modeling workflow**  
  Implement a modular workflow that runs on a schedule or can be triggered manually to streamline end-to-end forecasting.

- **Forecast visualization platform**  
  Provide interactive visualizations of forecast outputs alongside real-time measurements, including comparisons with historical events.

- **Real-time data assimilation**  
  Improve forecast accuracy through continuous real-time corrections based on observational data.

- **AI/ML-driven insights**  
  Apply AI/ML techniques for real-time data correction and intelligent workflow triggering based on predicted weather events.

- **Open-source distribution**  
  Release the full software stack as open source to support transparency, collaboration, and community-driven development.

- **Public data API**  
  Publish forecast results through an accessible public API to enable external applications and broader ecosystem integration.

# Problem Statement

Various models and datasets have been gathered, but are scattered across different institutes. There is no centralized knowledge base or dataset available for use in modeling and predicting flood risks. 

# Background

Weather stations around the Kelani River gather various data points essential for understanding water flow influenced by rain, temperature, and other factors. Using this data, different prediction models are employed to estimate flood risks. Models like Water Runoff, Water Absorption, ICON, GFS, and others are already used to forecast floods. Historical data is vital for understanding the overall problem and helps predict such scenarios. However, real-time data must be used as feedback to improve the accuracy of these forecasts. There is a gap between these two critical aspects, which are both necessary for making reliable predictions. 

# Datasets

Historical data can be extracted from sources like NOAA.

- Weather data  
- Colombo Topography Map  
- River-valley geography land parcels  
- Water level and flow data [\[1\]](https://www.dmc.gov.lk/index.php?option=com_dmcreports&view=reports&Itemid=277&limit=0&search=&report_type_id=6&fromdate=&todate=&lang=en)  
- GFS Data

Data resolution: .25 degrees \-\> 27km x 27km area

## Data Formats

*TODO: [Niranda Perera](mailto:niranda.perera@gmail.com)*

# Methodology \- TBD

Methodology is something that must be defined once thorough research and data gathering have been conducted. 

# Implementation

## Iteration 0 \- Set Up

### Objectives

1. Brainstorming and getting familiar with datasets.   
2. Design a workflow that collects data   
3. Simple UI to visualize gathered data

- [ ] Identify datasets  
- [ ] Archive datasets (automate a workflow that periodically downloads data)  
- [ ] Define a basic workflow using Github CI/CD  
- [ ] Visualize rainfall using GFS data

## Iteration 1 \- Basic Forecasting using Historical Data

### Objectives

1. Learn about data for forecasting  
2. Workflow to pull up archived data for analytics  
3. Building a basic forecasting model using historical data  
4. 

## Iteration 2 \- Basic Forecasting using Historical and Real-time Data

### Objectives

1. Improving the accuracy of the forecasting model

## Iteration 3 \- Building APIs for Humans

### Objectives

1. APIs for interesting parties to build applications

## Iteration 4 \- Visualize

### Objectives

1. Visualize data   
2. Visualize various types of maps  
3. Visualize forecast models  
4. Simulate a flood in pseudo-realtime on a map

## Iteration 5 \- Community Reach Out 

### Objectives

1. Sustainable system maintenance  
2. Funding  
3. Advocating open-source software development  
4. Research and engineering support

# OpenSource Tools

Visualize Earth with GFS data [\[2\]](https://github.com/cambecc/earth).

# Github

Organization: [https://github.com/OpenFloodForecasting](https://github.com/OpenFloodForecasting)

# References

1. [https://www.dmc.gov.lk/index.php?option=com\_dmcreports\&view=reports\&Itemid=277\&limit=0\&search=\&report\_type\_id=6\&fromdate=\&todate=\&lang=en](https://www.dmc.gov.lk/index.php?option=com_dmcreports&view=reports&Itemid=277&limit=0&search=&report_type_id=6&fromdate=&todate=&lang=en)  
2. [https://github.com/cambecc/earth](https://github.com/cambecc/earth) 

[https://flo-2d.com/](https://flo-2d.com/) hanwella to Colombo lower catchment   
upper catchment [https://www.hec.usace.army.mil/software/hec-hms/](https://www.hec.usace.army.mil/software/hec-hms/) 

Digital elevation map (DEM) \- ArcGIS \- inundation map visualization

[https://argo-workflows.readthedocs.io/en/latest/](https://argo-workflows.readthedocs.io/en/latest/) 

[https://github.com/bahanonu/geoSatView](https://github.com/bahanonu/geoSatView)  
