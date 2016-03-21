## Summary Outputs
  - summary_results.csv - all measures calculated by the program.  The table below lists the measures for the example.

Measure | Module | Description | Unit
--------|--------|-------------|-----
AO_base_auto_ownership_cost | disaggregate auto ownership |  | dollars per year
AO_build_auto_ownership_cost | disaggregate auto ownership |  | 
AO_diff_auto_ownership_cost | disaggregate auto ownership |  | 
AT_aoc_benefit | aggregate |  | 
AT_ivt_benefit | aggregate |  | 
AT_toll_benefit | aggregate |  | 
AT_total_benefit | aggregate |  | 
AT_vot | aggregate |  | 
LD_crash_cost_fatal | link daily |  | 
LD_crash_cost_injury | link daily |  | 
LD_crash_cost_pdo | link daily |  | 
LD_crash_cost_total | link daily |  | 
LD_vmt_total | link daily |  | 
L_cost_delay_auto | link |  | 
L_cost_delay_total | link |  | 
L_cost_delay_truck | link |  | 
L_cost_op_auto | link |  | 
L_cost_op_total | link |  | 
L_cost_op_truck | link |  | 
PA_base_value_of_risk_reduction | disaggregate physical activity |  | 
PA_benefit_risk_reduction | disaggregate physical activity |  | 
PA_build_value_of_risk_reduction | disaggregate physical activity |  | 
PT_auto_time | disaggregate person trips |  | 
PT_benefit | disaggregate person trips |  | 
PT_bike_time | disaggregate person trips |  | 
PT_cost | disaggregate person trips |  | 
PT_fare | disaggregate person trips |  | 
PT_fuel | disaggregate person trips |  | 
PT_monetized_time | disaggregate person trips |  | 
PT_park | disaggregate person trips |  | 
PT_toll | disaggregate person trips |  | 
PT_transit_time | disaggregate person trips |  | 
PT_transit_wait_time | disaggregate person trips |  | 
PT_transit_walk_time | disaggregate person trips |  | 
PT_walk_time | disaggregate person trips |  | 
PT_work | disaggregate person trips |  | 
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