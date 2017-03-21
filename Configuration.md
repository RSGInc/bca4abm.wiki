## ABM 
The ABM configuration setup is as follows:

### Config folder files
  - [settings.yaml](https://github.com/RSGInc/bca4abm/blob/master/example/configs/settings.yaml) - the main settings file for the model run, which includes settings such as:
    - Global keys that can be used in the expression tables described below:
      - discount rate and annualization factor for all modules
      - poverty thresholds for the demographic module
      - annual cost per vehicle for the auto ownership module
      - physical activity model settings for the physical activity module
      - in-vehicle, walk, and wait time values-of-time by work and non-work for the person trips module
      - link calculation settings such as reliability coefficients, operating costs, etc. for the links modules
      - crash model settings for the daily link module
    - Settings
      - dump = True or False and specifies if bca4abm should write the [output intermediate CSV tables](Outputs#intermediate-outputs-for-debugging)
      - tour purpose work code mappings
    - Table definitions, including field mappings and a list of fields to load into memory
      - base and build input table definitions for mapping table field names to expected table keys.  Each table includes a mapping with the raw CSV table field name followed by the name to use in expressions.  All fields to be used in expressions must be in the mapping since the mapping defines which fields are loaded into memory.
  - Python/pandas/numpy expressions for the various processors
     - [demographics.csv](https://github.com/RSGInc/bca4abm/blob/master/example/configs/demographics.csv) - demographics processor
     - [person_trips.csv](https://github.com/RSGInc/bca4abm/blob/master/example/configs/person_trips.csv) - person trips processor
     - [auto_ownership.csv](https://github.com/RSGInc/bca4abm/blob/master/example/configs/auto_ownership.csv) - auto ownership processor
     - [physical_activity_trip.csv](https://github.com/RSGInc/bca4abm/blob/master/example/configs/physical_activity_trip.csv) and [physical_activity_person.csv](https://github.com/RSGInc/bca4abm/blob/master/example/configs/physical_activity_person.csv) - physical activity processor
     - [aggregate_trips.csv](https://github.com/RSGInc/bca4abm/blob/master/example/configs/aggregate_trips.csv) - aggregate trips processor
     - [link_daily.csv](https://github.com/RSGInc/bca4abm/blob/master/example/configs/link_daily.csv) - daily link processor
     - [link.csv](https://github.com/RSGInc/bca4abm/blob/master/example/configs/link.csv) - time period link processor

## Data folder files
  - Disaggregate data
    - [persons.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/persons.csv) - base and build alternative person records
    - [base_households.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/base_households.csv) - base alternative households
    - [build_households.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/build_households.csv) - build alternative households
    - [basetrips_normal.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/basetrips_normal.csv) - base alternative trips with base alternative trip level-of-service
    - [basetrips_buildlos.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/basetrips_buildlos.csv) - base alternative trips with build alternative trip level-of-service
    - [buildtrips_normal.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/buildtrips_normal.csv) - build alternative trips with build alternative trip level-of-service
    - [buildtrips_baselos.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/buildtrips_baselos.csv) - build alternative trips with base alternative trip level-of-service
  - Aggregate data
    - [aggregate_data_manifest.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/aggregate_data_manifest.csv) - aggregate markets for which to apply the aggregate calculations defined in [aggregate_trips.csv](https://github.com/RSGInc/bca4abm/blob/master/example/configs/aggregate_trips.csv) - each row in the manifest contains a trip matrix, an in-vehicle time matrix, an auto operating cost matrix, and a toll matrix.  Each matrix will be loaded for the base and build alternative from the base and build data folders.  These matrices + the additional settings in each row for units, value-of-time, etc. are referenced in the expressions. 
    - base data folder
        - [testlos.omx](https://github.com/RSGInc/bca4abm/blob/master/example/data/base-matrices/testlos.omx) - base alternative level-of-service matrices - IVT, opercost, tollcost
        - [testtrips.omx](https://github.com/RSGInc/bca4abm/blob/master/example/data/base-matrices/testtrips.omx) - base alternative trips
    - build data folder
        - [testlos.omx](https://github.com/RSGInc/bca4abm/blob/master/example/data/build-matrices/testlos.omx) - build alternative level-of-service matrices - IVT, opercost, tollcost
        - [testtrips.omx](https://github.com/RSGInc/bca4abm/blob/master/example/data/build-matrices/testtrips.omx) - build alternative trips
  - Link data
    - [link_data_manifest.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/link_data_manifest.csv) - link time period tables to process in link processor.  The daily like table is not specified since it is handled by a separate daily link processor.
    - base data folder
      - [link_ampk.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/base-matrices/link_ampk.csv) - base alternative AM peak link records
      - [link_daily.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/base-matrices/link_daily.csv) - base alternative daily link records
    - build data folder
      - [link_ampk.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/build-matrices/link_ampk.csv) - build alternative AM peak link records
      - [link_daily.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/build-matrices/link_daily.csv) - build alternative daily  link records

## 4step 
The 4step configuration is as follows:

### Config folder files
  - settings.yaml - overall settings such as constants for each processor, annualization factor, input file names, etc.
  - aggregate_demographics.csv - expressions for coding zonal-based communities of concerns 
  - aggregate_zone.csv - expressions for aggregate zonal calculations - auto ownership and destination choice logsums
  - aggregate_od.csv - expressions for aggregate OD-pair calculations - travel time, travel time reliability, physical activity
  - link_daily.csv - expressions for link calculations - safety, vehicle operating costs, emissions, water, noise 

### Base / Build scenario folder
  - link
    - linksMD1.csv - link MD1 period assignment results with the following required fields.  
    - linksPM2.csv - link PM2 assignment results with the same fields
   - OD  
     - assign_mfs.omx - assignment bank matrices
     - skims_mfs.omx - skims bank matrices
     - mode_choice_pa_part1.omx - half of the mode choice production-attraction matrices
     - mode_choice_pa_part2.omx - half of the mode choice production-attraction matrices
     - mode_choice_pa_school_college.omx - mode choice production-attraction matrices for school and college trips
     - parking_cost.omx - parking costs at the destination
   - Zone 
     - mf.cval.csv - see above
     - cocs.csv - externally defined COC share of households by zone
     - Productions files such as ma.hboprh.csv (hbo high inc)
     - Destination choice logsums files such as ma.hbohdcls.csv (hbo high inc)

  - Build scenario folder has the same files as the base scenario folder
  - MOVES emissions rate table - moves_2010_summer_running_rates.csv