**This page is currently being updated.**

Validation checks are automatically run on files submitted via pull requests.

Currently, the following is checked:

* Filename format
* Forecast date within file has to be a unique date in valid format (YYYY-MM-DD).  
  It has to match the date in the filename and correspond to the current date (timezone: Berlin).
* All required columns have to be present and no additional columns should be present:  
 `VALID_COLUMNS = ['location', 'age_group', 'forecast_date', 'target_end_date', 'target', 
                 'type', 'quantile', 'value', 'pathogen']`
* The columns should not contain invalid values:  
  `LOCATION_CODES = ['DE', 'DE-BW', 'DE-BY', 'DE-HB', 'DE-HH', 'DE-HE', 'DE-NI',
                  'DE-NW', 'DE-RP', 'DE-SL', 'DE-SH', 'DE-BB', 'DE-MV', 
  'DE-SN', 'DE-ST', 'DE-TH', 'DE-BE']`    
  `VALID_QUANTILES = [0.025, 0.1, 0.25, 0.5, 0.75, 0.9, 0.975]`    
  `VALID_TYPES = ['mean', 'quantile']`    
  `VALID_AGE_GROUPS = ['00+', '00-04', '05-14', '15-34', '35-59', '60-79', '80+']`    
  `VALID_TARGETS = [f'{_} day ahead inc hosp' for _ in range(-28, 15)]`    
  `VALID_PATHOGENS = ['COVID-19']`
* The target_end_dates should be correct as given by forecast_date and the horizon of the target.
* Column `value` should not contain missing values or non-numeric values.
* If quantiles are provided all 7 should be present. Only the point prediction is also accepted.
* If type is 'mean', the column 'quantile' should be empty (`NA`).