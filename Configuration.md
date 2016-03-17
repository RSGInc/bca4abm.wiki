## Configuration files
  1. [settings.yaml](https://github.com/RSGInc/bca4abm/blob/master/example/configs/settings.yaml) - this is the main settings file for the model run.  It contains a number of global settings, such as:
     - discount rate and annualization factor for all modules
     - poverty thresholds for the demographic module
     - annual cost per vehicle for the auto ownership module
     - physical activity model settings for the physical activity module
     - in-vehicle, walk, and wait time values-of-time by work and non-work for the person trips module
     - link calculation settings such as reliability coefficients, operating costs, etc. for the links modules
     - crash model settings for the daily link module
     - tour purpose work code mappings
     - base and build input table definitions for mapping table field names to expected table keys
  2. [demographics.csv](https://github.com/RSGInc/bca4abm/blob/master/example/configs/demographics.csv) - Python/pandas expressions for the demographics processor
  3. [auto_ownership.csv](https://github.com/RSGInc/bca4abm/blob/master/example/configs/auto_ownership.csv) - Python/pandas expressions for the auto ownership processor