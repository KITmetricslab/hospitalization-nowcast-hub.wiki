This page contains a description of the nowcast (and short-term forecast) targets covered in the platform.

Robert Koch Institute is publishing seven-day hospitalization incidences via its [daily and weekly reports](https://www.rki.de/DE/Content/InfAZ/N/Neuartiges_Coronavirus/Situationsberichte/Gesamt.html), various [dashboards](https://www.rki.de/DE/Content/InfAZ/N/Neuartiges_Coronavirus/Situationsberichte/COVID-19-Trends/COVID-19-Trends.html?__blob=publicationFile#/home) and its [GitHub repository](https://github.com/robert-koch-institut). These have become a central indicator for the steering of the pandemic in Germany.

The official seven-day hospitalization incidences are aggregated by the so-called *Meldedatum*

All targets will refer to seven-day hospitalization incidences based on the processed RKI data, see [here](https://github.com/KITmetricslab/hospitalization-nowcast-hub/wiki/Truth-data) for details on the truth data. Participants will be asked to submit seven quantiles (0.025, 0.1, 0.25, 0.75, 0.9, 0.975) and a mean, see [here](https://github.com/KITmetricslab/hospitalization-nowcast-hub/wiki/Data-format) for details.


## Option 2: submissions on any day of the week, daily targets

- submissions can be made on any day of the week, but participants are strongly encouraged to make a submission on Thursday.
- targets are seven-day hospitalization incidences for the last 21 days including the date of forecast and the next 14 days (the `targets` variable takes values `"0 day ahead inc"` etc). It is not compulsory to address all proposed targets. For instance, teams may choose not to provide nowcasts for the last three days.
- ensemble nowcasts will be generated for the overlap in targets of the available models, which should at least be -21 to -3 day ahead forecasts.
- in this setting it may be beneficial to allow submission of a self-contained R or Python file to be run on a daily basis.