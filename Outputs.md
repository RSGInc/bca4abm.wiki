The ABM and 4Step implementations have different summary output files.  

## ABM
The summary_results.csv lists all measures calculated by the program.  The table below lists the measures for the example.

Measure (with 2 digit processor code) | Module | Description | Unit
--------|--------|-------------|-----
AO_base_auto_ownership_cost | Auto Ownership base cost |  | 
AO_build_auto_ownership_cost | Auto Ownership build cost |  | 
AO_diff_auto_ownership_cost | Auto Ownership difference in cost |  | 
AT_aoc_benefit | Aggregate Trips auto ownership cost benefit |  | 
AT_ivt_benefit | Aggregate Trips in-vehicle time benefit |  | 
AT_toll_benefit | Aggregate Trips toll benefit |  | 
AT_total_benefit | Aggregate Trips total benefit |  | 
AT_vot | Aggregate Trips value-of-time benefit |  | 
LD_crash_cost_fatal | Link Daily fatal crash cost  |  | 
LD_crash_cost_injury | Link Daily injury crash cost |  | 
LD_crash_cost_pdo | Link Daily property damage cost |  | 
LD_crash_cost_total | Link Daily total cost |  | 
LD_vmt_total | Link Daily VMT total cost |  | 
L_cost_delay_auto | Link (by time period) auto delay cost |  | 
L_cost_delay_total | Link (by time period) total delay cost |  | 
L_cost_delay_truck | Link (by time period) truck delay cost |  | 
L_cost_op_auto | Link (by time period) auto out-of-pocket cost |  | 
L_cost_op_total | Link (by time period) total out-of-pocket cost |  | 
L_cost_op_truck | Link (by time period) truck out-of-pocket cost |  | 
PA_base_value_of_risk_reduction | Physical Activity base value of risk reduction |  | 
PA_benefit_risk_reduction | Physical Activity benefit risk reduction |  | 
PA_build_value_of_risk_reduction | Physical Activity build value of risk reduction |  | 
PT_auto_time | Person Trip auto time |  | 
PT_benefit | Person Trip benefit |  | 
PT_bike_time | Person Trip bike time |  | 
PT_cost | Person Trip cost |  | 
PT_fare | Person Trip fare |  | 
PT_fuel | Person Trip fuel |  | 
PT_monetized_time | Person Trip monetized time |  | 
PT_park | Person Trip park |  | 
PT_toll | Person Trip toll |  | 
PT_transit_time | Person Trip transit time |  | 
PT_transit_wait_time | Person Trip transit wait time |  | 
PT_transit_walk_time | Person Trip transit walk time |  | 
PT_walk_time | Person Trip walk time |  | 
PT_work | Person Trip work |  | 
persons | number of persons |          |

  - bca_results.h5 - HDF5 database, which can be viewed with the [OMX viewer](https://github.com/osPlanning/omx/wiki/OMX-Viewer).  The tables listed below are stored in an internal pandas format which is not very user friendly.
     - summary_table
     - coc_results
     - link_results
     - aggregate_trips
     - link_daily_results

## Intermediate outputs for debugging

### Aggregate results
  - aggregate_trips_benefits.csv - aggregate measures for each row defined in aggregate_data_manifest.csv

### Disaggregate results
  - coc_results.csv - results by community of concern
  - coc_silos.csv - measure by community of concern
  - auto_ownership.csv - results by person
  - persons_merged.csv - results by person
  - physical_activity.csv - results by person
  - trips_with_demographics.csv - results by trip

### Link results
  - link_benefits.csv - link benefits by time period
  - link_daily_benefits.csv - daily link benefits