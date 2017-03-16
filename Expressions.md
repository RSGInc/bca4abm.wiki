Much of the power of the bca4abm framework comes from being able to specify Python, numpy, and pandas expressions for calculations.  Refer to [pandas help](http://pandas.pydata.org/pandas-docs/stable/generated/pandas.eval.html) for a general introduction to expressions.  Here are a few conventions for writing expressions in bca4abm:
  
  - each expression is applied to all rows in the table being operated on or to the entire matrix if a matrix calculation
  - expressions must be vectorized expressions and can use most numpy and pandas expressions
  - global constants are specified in `UPPERCASE`, are under user control, and come out of the settings file
  - the target field in the expressions file will create a new pandas table field that can be referenced later in the expression file and will be saved in the output tables
  - specifying a target field with `_underscore` will create a temporary variable that is not saved to the pandas table
  - comments are specified with `#`
  - when editing the CSV files in Excel, use single quote `'` or space ` ` at the start of a cell to get Excel to accept the expression
  - the reserved keywords below for table names are just for clarity, in all cases you can also refer to the table as `df`
  - *AB only*: all target fields specified in the expressions file will be aggregated and written out to the summary results file.  Each summary result entry is named as follows: the two digit processor abbreviation + the target field.  For example: AO_base_auto_ownership_cost. 
  - *4Step only*: the `silo` column in the expressions files is used for specifying the relevant communities-of-concern (COC) for the result. An `*` is used to specify that the result applies to everyone.  If the result applies to just one COC, for example, low_income hhs, then the silo entry should correspond to a valid `coc_silos` entry in the setting file, such as `coc_lowinc.`

## Reserved keywords
  - ABM expression files:
    1. aggregate_trips.csv references the fields in aggregate_data_manifest.csv as: `base_trips, build_trips, base_ivt, build_ivt, vot, aoc_units, base_aoc, build_aoc, toll_units, base_toll, build_toll`
    2. auto_ownership.csv, demographics.csv, physical_activity_person.csv refer to the person table as `persons`
    3. link.csv, link_daily.csv refer to the links table as `links`
    4. person_trips.csv refers to the trips table as `trips`
    5. physical_activity_trip.csv refers to the base and build trips as `trips, base, build`
  - 4Step expression files:
    1. aggregate_demographics.csv refers to the zone table as `cvals`
    2. aggregate_zone.csv refers to the zone table as `zones` and prepends `base_` or `build_` 
    3. aggregate_od.csv refers to the matrices specified in `aggregate_od_matrices` by name and appends `_base` or `_build` 
    3. link.csv refers to the links table specified in the `link_daily_file_names` by `links` plus the name appended