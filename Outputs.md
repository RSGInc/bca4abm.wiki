The ABM and 4Step implementations have different summary output files.  

## ABM

### Key outputs
  - summary_results.csv - all calculated measures.  All target fields specified in the expressions file will be aggregated and written out to the summary results file. Each summary result entry is named as follows: the two digit processor abbreviation + the target field. For example: `AO_base_auto_ownership_cost`.
 - bca_results.h5 - HDF5 database, which can be viewed with the [OMX viewer](https://github.com/osPlanning/omx/wiki/OMX-Viewer).  The tables listed below are stored in pandas format and can be read into pandas with `pd.read_hdf`.
     - summary_table
     - coc_results
     - link_results
     - aggregate_trips
     - link_daily_results

### Intermediate outputs for debugging
  - aggregate_trips_benefits.csv - aggregate measures for each row defined in aggregate_data_manifest.csv
  - coc_results.csv - results by community of concern
  - coc_silos.csv - measure by community of concern
  - auto_ownership.csv - results by person
  - persons_merged.csv - results by person
  - physical_activity.csv - results by person
  - trips_with_demographics.csv - results by trip
  - link_benefits.csv - link benefits by time period
  - link_daily_benefits.csv - daily link benefits

## 4Step

### Key outputs
  - aggregate_results.csv - all calculated measures.  All silo tagged target fields specified in the expressions file will be aggregated and written out to the summary results file. Each calculated measure is a row with the following fields::
    - Processor - processor name
    - Target - target field name
    - Description - field description 
    - A column for each COC, such as coc_lowinc, coc_medinc, coc_highinc - calculated value
    - everybody - calculated value
 - bca_results.h5 - HDF5 database, which can be viewed with the [OMX viewer](https://github.com/osPlanning/omx/wiki/OMX-Viewer).  The file contains the aggregate_results table in pandas format and can be read into pandas with `pd.read_hdf`.

### Intermediate outputs for debugging
  - zone_demographics.csv - demographics processor calculated fields for each zone 
  - aggregate_zone_benefits.csv - zone processor calculated fields for each zone 
  - aggregate_od_benefits.csv - OD processor calculated fields summed to each origin zone 
  - link_daily_benefits.csv - link processor calculated fields

### Tracing files
If `trace_od` for example `trace_od: [5, 11]` is specified in the settings file
  - aggregate_demographics.csv - demographics processor calculated fields for the trace origin zone 
  - aggregate_zone.csv - zone processor calculated fields for the trace origin zone 
  - aggregate_od.csv - OD processor calculated fields for the trace OD pair 
  - link_daily_results_build.csv - build scenario link processor calculated fields for links in the trace origin or destination zone 
  - link_daily_results_base.csv - base scenario link processor calculated fields for links in the trace origin or destination zone 