## Case 1 -- forecast numeric output 1 time step in the future

[Notebook for code and result](https://github.com/UVA-CAMA/FAIRStream/blob/main/resources/tutorial_case1.ipynb)

In this case study, we deal with **hourly prediction**. We will use 3 types of deep learning models to forecast next hour's periodic breathing burden index of preterm NICU patients, using vital signs hourly statistics

Input

> * hourly mean, std, skewness, kurtosis of Heart Rate
> * hourly mean, std, skewness, kurtosis of SPO2 percentage

Output 
> * 1 hour Periodic Breathing Burden Index in the future

Regression strategy
> * 10 fold bootstrapping study subjects for model validation 
> * train, test datasets split by subject
> * anchor_gap = 5(minimum length of an episode set to be 5 hours for computational efficiency)



## Case 2 -- forecast numeric output >1 time steps in the future


## Case 3 -- forecast categorical output (>=2 levels)

[Notebook for code and result](https://github.com/UVA-CAMA/FAIRStream/blob/main/resources/tutorial_case3.ipynb)

In this case study, we deal with **hourly prediction**. We will use 3 types of deep learning models to forecast next hour's periodic breathing burden index of preterm NICU patients, using vital signs hourly statistics 

Input

> * hourly monitoring data

Output 

> * favorable/unfavorable resp primary outcomes at the hour an infant turned 40 weeks

Classification strategy
> * summarize/use a certain length of hourly inputs to 1 record per infant
> * train, test datasets split by subject
> * anchor_gap = 5(minimum length of an episode set to be 5 hours for computational efficiency)
