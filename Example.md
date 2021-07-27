### FAIRStream Deep Learning Examples

#### Case 1 -- forecast numeric output by 1 step

* Example -- predict next hour's periodic breathing burden index on preterm NICU patients, using vital signs hourly statistics
    * Input: 24 hours of hourly mean, std, skewness, kurtosis of Heart Rate, SPO2 percentage
    * Output: next hour's Periodic Breathing Burden Index derived from hourly duration of Periodic Breathing events on NICU preterm patients


#### Case 2 -- forecast numeric output by >1 steps
* Predict next 3 hours' periodic breathing burden index on preterm NICU patients, using vital signs hourly statistics

#### Case 3 -- forecast categorical output (>=2 levels) by 1 step
* Predict unfavorable respiratory outcomes on preterm NICU patients, using hourly monitoring data
* ICU Bloodstream Infection(BSI) events prediction
