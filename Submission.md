Submission follows broadly the same principles as in the [European COVID-19 Forecast Hub](https://github.com/epiforecasts/covid19-forecast-hub-europe) (and the earlier [German and Polish](https://github.com/KITmetricslab/covid19-forecast-hub-de) version). Where appropriate we link to the relevant materials, instances where the systems differ are explained in different articles of this wiki.

- We will decide in the next few days whether we opt for a daily or a weekly submission system, see [here](https://github.com/KITmetricslab/hospitalization-nowcast-hub/wiki/Submission) for the options being discussed.

- All submissions need to be made via GitHub pull requests. These can be made using the [web interface](https://github.com/epiforecasts/covid19-forecast-hub-europe/wiki/Submission-via-website) or the [command line](https://github.com/epiforecasts/covid19-forecast-hub-europe/wiki/Submission-via-command-line).

- For your initial submission you will need to
     - Create a [directory for your team](https://github.com/epiforecasts/covid19-forecast-hub-europe/wiki/Creating-a-team-directory) in the [data-processed](https://github.com/KITmetricslab/hospitalization-nowcast-hub/tree/main/data-processed) folder.
     - Add a [metadata file](https://github.com/epiforecasts/covid19-forecast-hub-europe/wiki/Metadata).
     - Add a [license file](https://github.com/epiforecasts/covid19-forecast-hub-europe/wiki/Licensing).

- Forecasts themselves are submitted as csv files in a standardized format. This differs slightly from the one used in the different Forecast Hubs and is detailed [here](https://github.com/KITmetricslab/hospitalization-nowcast-hub/wiki/Data-format).

- We also consider allowing submission of a self-contained R or Python script to be run automatically each day in our repository. However, this will need further discussion and will likely not be available straight away.