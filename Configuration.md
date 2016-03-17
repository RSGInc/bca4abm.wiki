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