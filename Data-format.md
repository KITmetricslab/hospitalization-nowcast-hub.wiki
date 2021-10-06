## Structure of files

Teams are asked to provide their forecasts in a quantile-based format (even though we also accept submissions containing only point forecasts). The tabular version of the data model is a simple, long-form data format, with the following required columns: `['location', 'age_group', 'forecast_date', 'target_end_date', 'target', 'type', 'quantile', 'value', 'pathogen']`.

![image](https://user-images.githubusercontent.com/25206417/136177509-07023148-d556-4d76-838a-3af6695e4c44.png)

You can find a template [here](https://github.com/KITmetricslab/hospitalization-nowcast-hub/blob/main/data-processed/testteam-testmodel/2021-08-02-testteam-testmodel.csv) or consider existing forecasts in the [`data-processed`](https://github.com/KITmetricslab/covid19-forecast-hub-de/tree/master/data-processed) folder. Files have to contain the following variables:

### `forecast_date`

The date on which the submitted forecast data was made available in `YYYY-MM-DD` format. This `forecast_date` should correspond and be redundant with the date in the filename. _**TBD**: We will enforce that the forecast_date for a file must be either the date on which the file was submitted to the repository or the previous day. Exceptions will be made for legitimate extenuating circumstances._

### `target`

Values in the `target` column must be a character (string) in the following format:

- `"N wk ahead inc hosp"`  where N is a number between -2 and 1



### `target_end_date`:

The date corresponding to the end time of the target, in `YYYY-MM-DD` format. E.g. if the target is `"-2 wk ahead inc hosp"` and this forecast is submitted on Monday `2021-10-11`, then this field should correspond to the Sunday `2021-09-26`. The target `"0 wk ahead inc hosp"` corresponds to the Sunday right before the forecast date, here this would be `2021-10-10`.

### `location`

A unique id for the location. We use ISO-3166-2 codes for the Bundesländer and `DE` for the German national level. For more information see [here](https://de.wikipedia.org/wiki/ISO_3166-2:DE)

### `age_group`

One of the following to indicate the age group:  
`00+ (all age groups), 00-04, 05-14, 15-34, 35-59, 60-79, 80+`.


### `type`

Either `"mean"` or `"quantile"`.

### `quantile`

A value in `[0.025, 0.1, 0.25, 0.5, 0.75, 0.9, 0.975]`, stating which quantile is displayed in this row. If `type=="mean"` then `NA`. We encourage all groups to make available all 7 quantiles.

### `value`

A numeric value representing the value of the quantile or mean prediction.

For example, if `quantile` is 0.3 and `value` is 10, then this row is saying that the 30% quantile of the predictive distribution is 10. If `type` is `"mean"` and `value` is 15, then this row is saying that the point estimate from this model is 15. 

### `pathogen`

The considered pathogen. For now only "COVID-19" is accepted.