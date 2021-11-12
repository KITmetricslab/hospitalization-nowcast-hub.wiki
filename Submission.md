Submission follows broadly the same principles as in the [European COVID-19 Forecast Hub](https://github.com/epiforecasts/covid19-forecast-hub-europe) (and the earlier [German and Polish](https://github.com/KITmetricslab/covid19-forecast-hub-de) version). Where appropriate we link to the relevant materials, instances where the systems differ are explained in different articles of this wiki.

- We have decided to **accept submissions on each working day (Monday through Friday)**. Due to this adapted scheme, we only accept submissions with `forecast_date` (and the date in the file name) identical to the date on which the file is submitted (in CET).

- Submissions need to be made via **GitHub pull request**. These can be made using the [web interface](https://github.com/epiforecasts/covid19-forecast-hub-europe/wiki/Submission-via-website) or the [command line](https://github.com/epiforecasts/covid19-forecast-hub-europe/wiki/Submission-via-command-line).

- For your **initial submission** you will need to
     - Create a [directory for your team](https://github.com/epiforecasts/covid19-forecast-hub-europe/wiki/Creating-a-team-directory) in the [data-processed](https://github.com/KITmetricslab/hospitalization-nowcast-hub/tree/main/data-processed) folder. For retrospective submissions you can create a folder in the [data-processed_retrospective](https://github.com/KITmetricslab/hospitalization-nowcast-hub/tree/main/data-processed_retrospective) folder. These will also be shown in the visualization app if a user activates them, but they mainly serve research purposes.
     - Add a [metadata file](https://github.com/epiforecasts/covid19-forecast-hub-europe/wiki/Metadata).
     - Add a [license file](https://github.com/epiforecasts/covid19-forecast-hub-europe/wiki/Licensing).

- Forecasts themselves are submitted as **csv files in a standardized format**. This differs slightly from the one used in the different Forecast Hubs and is detailed [here](https://github.com/KITmetricslab/hospitalization-nowcast-hub/wiki/Data-format).

- We also consider allowing submission of a self-contained R or Python script to be run automatically each day in our repository. However, this will need further discussion and will likely not be available straight away.