As ground truth we use data made available by RKI in an online archive on Github: https://github.com/robert-koch-institut/COVID-19-Hospitalisierungen_in_Deutschland/tree/master/Archiv. We use the provided 7-day-sum (7T_Hospitalisierung_Faelle) by location and age group.

After reformatting, these rolling sums are stored in the folder [`rolling-sum`](https://github.com/KITmetricslab/hospitalization-nowcast-hub/tree/main/data-truth/COVID-19/rolling-sum).

To obtain data in a daily resolution, we deconvoluted the data and stored the results in the folder [`deconvoluted`](https://github.com/KITmetricslab/hospitalization-nowcast-hub/tree/main/data-truth/COVID-19/deconvoluted).

From these files we then created a "reporting triangle" ([`COVID-19_hospitalizations.csv`](https://github.com/KITmetricslab/hospitalization-nowcast-hub/blob/main/data-truth/COVID-19/COVID-19_hospitalizations.csv)). Each row shows the initially reported count and the reported changes (to the previous day) for the following 80 days.
_Note: The row sum is the most recent reported count._