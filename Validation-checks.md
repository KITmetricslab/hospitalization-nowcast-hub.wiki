Whenever a csv file is submitted to the repository via a pull request, automatic validation checks are run to make sure it is in a correct format. If a file does not correspond to the format requirements, error messages will be printed to the log and a comment will be added automatically to the PR in question.

Currently, the following aspects are checked:

* Filename format has to be `YYYY-MM-DD-team-model.csv`
* The `forecast_date` column needs to contain the same value in each row of a given file, and has to be a date in valid format (YYYY-MM-DD).  
  It moreover has to match the date in the file name and correspond to the current date (timezone: Berlin).
* The file needs to contain exactly the following columns (all are required, no additional columns are allowed):
 `'location', 'age_group', 'forecast_date', 'target_end_date', 'target', 'type', 'quantile', 'value', 'pathogen'`
* The different columns may only contain the following:  
     * `'location'`: allowed values are `'DE', 'DE-BW', 'DE-BY', 'DE-HB', 'DE-HH', 'DE-HE', 'DE-NI', 'DE-NW', 'DE-RP', 'DE-SL', 'DE-SH', 'DE-BB', 'DE-MV', 'DE-SN', 'DE-ST', 'DE-TH', 'DE-BE'.  
     * `'age_group'`: allowed values are `'00+', '00-04', '05-14', '15-34', '35-59', '60-79', '80+'`
     * `'type`': allowed values are `'quantile', 'mean'`. 
     * `'quantile'`: allowed values are `0.025, 0.1, 0.25, 0.5, 0.75, 0.9, 0.975` or `NA` if `type = 'mean'`    
     * `'target`': a string of format `'<number> day ahead inc hosp'`, where `<number>` needs to be from -28, -27, ..., 15.
     * `'pathogen'`: currently needs to be 'COVID-19'
* `'target_end_date'` needs to be a date in format `'YYYY-MM--DD'`; it needs to align with the given `'forecast_date'` and the horizon named in `'target'` (e.g., if `'forecast_date' = '2021-10-10'` and `'target' = '-1 day ahead inc hosp'` then `'target_end_date'` needs to be `'2021-10-09'`).
* Column `value` needs to contain numeric values and mus not contain missing values.
* If type is 'mean', the column 'quantile' needs to be `NA`.