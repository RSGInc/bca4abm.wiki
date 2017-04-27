There are two examples included in this repository: ABM and 4step (trip-based):
  - ABM bca4abm model steps (as defined in [run_bca.py](https://github.com/RSGInc/bca4abm/blob/master/example_abm/run_bca.py))
     1. initialize_output_store - creates the HDF5 output file
     2. demographics_processor - disaggregate person calculations
     2. person_trips_processor - disaggregate trip calculations
     2. auto_ownership_processor - disaggregate person (and HH) auto ownership calculations
     2. physical_activity_processor - disaggregate person and trip physical activity calculations
     2. aggregate_trips_processor - aggregate (matrix-based) calculations
     2. link_daily_processor - daily link-based calculations
     2. link_processor - time period link-based calculations
     2. write_results - writes measures to output files
  - 4step bca4abm model steps (as defined in [run_bca.py](https://github.com/RSGInc/bca4abm/blob/master/example_4step/run_bca.py))
     1. initialize_output_store - creates the HDF5 output file
     2. aggregate_demographics_processor - zone-based calculations to identify communities of concern (COC) / market segments
     2. aggregate_zone_processor - zone-based calculations such as auto ownership and destination choice logsums benefits
     2. aggregate_od_processor - OD pair-based calaculations such as travel time savings
     2. link_daily_processor - daily link-based calculations such as safety and emissions
     2. write_four_step_results - writes measures to output files