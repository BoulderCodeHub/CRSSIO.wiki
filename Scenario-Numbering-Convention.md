When creating CRSS input files, files are created for the `HydrologyParameters.SupplyScenario[]` slot. This slot contains a numeric representation of which supply scenario the data are from. 

The numbering convention uses the following for the ones place of the scenario number.

- 1 = Observed Resampled, i.e., ISM applied to the historical record.
- 2 = Direct Paleo Resampled (full Meko record used in Basin Study)
- 3 = Paleo-conditioned
- 4 = CMIP3 Downscaled GCM Projected-
  - 4 = CMIP3 used in 2012 Basin Study. Should be used in CRSS v5 and earlier. 
  - 4.1 = Re-ran streamflow bias correction code using 2020 natural flows, which removed explicit modeling of phreatophytes. Should be used in CRSS v6.
- 5 = CMIP5 Downscaled GCM Projected, BCSD downscaling, quantile mapping secondary bias correction
- 6 = Paleo Resampled using Woodhouse "Lees B" data. Also uses ISM and the decimal number described below. 
- 7 = Randomly resampled drought scenarios (Utah State University). Also uses decimal number described below to identify years that are resampled from.

## ISM Applied to Historical Record

Then, for scenarios that use the observed resampled data, the decimal portion should be set to reflect the years that ISM is applied to. For example, if you are using the 1988-2012 record, the decimal portion should be set to 19882012, where the first 4 numbers represent the start year and the second four numbers represent the end year. Thus scen_number should be 1.19882012 in this example. This tells the user of CRSS that the supply scenario is the observed historical natural flows with the ISM method applied to the 1988-2012 data.