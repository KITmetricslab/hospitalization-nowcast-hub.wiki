This page contains a detailed description of the nowcast (and short-term forecast) targets covered in the platform.

All targets will refer to seven-day hospitalization incidences based on the processed RKI data, see [here](https://github.com/KITmetricslab/hospitalization-nowcast-hub/wiki/Truth-data) for details on the truth data. Participants will be asked to submit seven quantiles (0.025, 0.1, 0.25, 0.75, 0.9, 0.975) and a mean, see [here](https://github.com/KITmetricslab/hospitalization-nowcast-hub/wiki/Data-format) for details.

The submission rhythm and temporal resolution of targets is not determined yet, with two main options outlined below.

## Option 1: weekly submissions, weekly targets corresponding to calendar weeks

- submissions must be made until a given day of the week. This could either be Monday (alignment with Forecast Hubs) or Thursday (likely date of RKI nowcast releases).
     - advantage of Monday: directly follows Sunday, more up-to-date.
     - advantage Thursday: some teams do not wish to provide nowcasts for the last three days; on Thursdays Sunday would already be included.
- targets are seven-day hospitalizations on Sundays, i.e. aligned with calendar weeks as used by RKI. If we use Mondays as the submission date we define the Sunday preceding the respective Monday or Thursday as `"0 wk ahead hosp"`, the previous Sunday as `"-1 wk ahead hosp"` and so on.
- the main targets are -3, -2, -1 and 0 week ahead nowcasts. It is also possible to include 1 and 2 wk ahead shortest-term forecasts. It is not compulsory to address all proposed targets.
- ensemble nowcasts will be generated for the overlap in targets of the available models, which should at least be -2, -1 and 0 week ahead nowcasts.

## Option 2: submissions on any day of the week, daily targets

- submissions can be made on any day of the week, but participants are strongly encouraged to make a submission on Thursday.
- targets are seven-day hospitalization incidences for the last 21 days including the date of forecast and the next 14 days (the `targets` variable takes values `"0 day ahead inc"` etc). It is not compulsory to address all proposed targets. For instance, teams may choose not to provide nowcasts for the last three days.
- ensemble nowcasts will be generated for the overlap in targets of the available models, which should at least be -21 to -3 day ahead forecasts.
- in this setting it may be beneficial to allow submission of a self-contained R or Python file to be run on a daily basis.