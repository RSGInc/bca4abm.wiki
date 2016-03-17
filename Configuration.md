## Config folder files

  1. [settings.yaml](https://github.com/RSGInc/bca4abm/blob/master/example/configs/settings.yaml) - the main settings file for the model run.  The keys specified in this file can be used in the expression tables below.  This file contains a number of global settings such as:
     - discount rate and annualization factor for all modules
     - poverty thresholds for the demographic module
     - annual cost per vehicle for the auto ownership module
     - physical activity model settings for the physical activity module
     - in-vehicle, walk, and wait time values-of-time by work and non-work for the person trips module
     - link calculation settings such as reliability coefficients, operating costs, etc. for the links modules
     - crash model settings for the daily link module
     - tour purpose work code mappings
     - base and build input table definitions for mapping table field names to expected table keys
  2. Python/pandas expressions for the various processors
     - [demographics.csv](https://github.com/RSGInc/bca4abm/blob/master/example/configs/demographics.csv) - demographics processor
     - [person_trips.csv](https://github.com/RSGInc/bca4abm/blob/master/example/configs/person_trips.csv) - person trips processor
     - [auto_ownership.csv](https://github.com/RSGInc/bca4abm/blob/master/example/configs/auto_ownership.csv) - auto ownership processor
     - [physical_activity_trip.csv](https://github.com/RSGInc/bca4abm/blob/master/example/configs/physical_activity_trip.csv) and [physical_activity_person.csv](https://github.com/RSGInc/bca4abm/blob/master/example/configs/physical_activity_person.csv) - physical activity processor
     - [aggregate_trips.csv](https://github.com/RSGInc/bca4abm/blob/master/example/configs/aggregate_trips.csv) - aggregate trips processor
     - [link_daily.csv](https://github.com/RSGInc/bca4abm/blob/master/example/configs/link_daily.csv) - daily link processor
     - [link.csv](https://github.com/RSGInc/bca4abm/blob/master/example/configs/link.csv) - time period link processor

## Data folder files
  1. Disaggregate data
    - [persons.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/persons.csv) - base and build alternative person records
    - [base_households.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/base_households.csv) - base alternative households
    - [build_households.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/build_households.csv) - build alternative households
    - [basetrips_normal.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/basetrips_normal.csv) - base alternative trips with base alternative trip level-of-service
    - [basetrips_buildlos.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/basetrips_buildlos.csv) - base alternative trips with build alternative trip level-of-service
    - [buildtrips_normal.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/buildtrips_normal.csv) - build alternative trips with build alternative trip level-of-service
    - [buildtrips_baselos.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/buildtrips_baselos.csv) - build alternative trips with base alternative trip level-of-service
  2. Aggregate data
    - [aggregate_data_manifest.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/aggregate_data_manifest.csv) - aggregate markets for which to apply the aggregate calculations defined in [aggregate_trips.csv](https://github.com/RSGInc/bca4abm/blob/master/example/configs/aggregate_trips.csv) - each row in the manifest contains a trip matrix, an in-vehicle time matrix, an auto operating cost matrix, and a toll matrix.  These matrices + the additional settings in each row for units, value-of-time, etc. are referenced in the expressions. 
    - base-matrices folder
        - [testlos.omx](https://github.com/RSGInc/bca4abm/blob/master/example/data/base-matrices/testlos.omx) - base alternative level-of-service matrices - IVT, opercost, tollcost
        - [testtrips.omx](https://github.com/RSGInc/bca4abm/blob/master/example/data/base-matrices/testtrips.omx) - base alternative trips
        - [freight_ivt.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/base-matrices/freight_ivt.csv) - text version of the freight IVT skim contained in testlos.omx
        - [freight_opercost.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/base-matrices/freight_opercost.csv) - text version of the freight operating cost skim contained in testlos.omx
        - [freight_tollcost.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/base-matrices/freight_tollcost.csv) - text version of the freight toll cost skim contained in testlos.omx
        - [freight_trips.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/base-matrices/freight_trips.csv) - text version of the freight trips contained in testtrips.omx
    - build-matrices folder
        - [testlos.omx](https://github.com/RSGInc/bca4abm/blob/master/example/data/build-matrices/testlos.omx) - build alternative level-of-service matrices - IVT, opercost, tollcost
        - [testtrips.omx](https://github.com/RSGInc/bca4abm/blob/master/example/data/build-matrices/testtrips.omx) - build alternative trips
        - [freight_ivt.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/build-matrices/freight_ivt.csv) - build version of the freight IVT skim contained in testlos.omx
        - [freight_opercost.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/build-matrices/freight_opercost.csv) - build version of the freight operating cost skim contained in testlos.omx
        - [freight_tollcost.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/build-matrices/freight_tollcost.csv) - build version of the freight toll cost skim contained in testlos.omx
        - [freight_trips.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/build-matrices/freight_trips.csv) - build version of the freight trips contained in testtrips.omx
  3. Link data
    - [link_data_manifest.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/link_data_manifest.csv) - link time period tables to process in link processor
    - [fuel_consumption.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/fuel_consumption.csv) - fuel consumption rates for auto and truck at different speeds
    - base-matrices folder
      - [link_ampk.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/base-matrices/link_ampk.csv) - base alternative AM peak link records
      - [link_daily.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/base-matrices/link_daily.csv) - base alternative daily link records
    - build-matrices folder
      - [link_ampk.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/build-matrices/link_ampk.csv) - build alternative AM peak link records
      - [link_daily.csv](https://github.com/RSGInc/bca4abm/blob/master/example/data/build-matrices/link_daily.csv) - build alternative daily  link records