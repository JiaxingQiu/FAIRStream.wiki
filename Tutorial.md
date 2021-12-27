## Case 1 

[Forecast numeric output 1 time step in the future](https://github.com/JiaxingQiu/FAIRStream/blob/main/FAIRStream/tutorial_case1.ipynb)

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



## Case 2
forecast numeric output >1 time steps in the future


## Case 3

[Forecast categorical output (2 levels)](https://github.com/JiaxingQiu/FAIRStream/blob/main/FAIRStream/tutorial_case3.ipynb)

In this case study, we deal with **hourly prediction**. We will use 3 types of deep learning models to forecast next hour's periodic breathing burden index of preterm NICU patients, using vital signs hourly statistics 

Input

> * hourly monitoring data

Output 

> * favorable/unfavorable resp primary outcomes at the hour an infant turned 40 weeks

Classification strategy
> * summarize/use a certain length of hourly inputs to 1 record per infant
> * train, test datasets split by subject
> * anchor_gap = 5(minimum length of an episode set to be 5 hours for computational efficiency)

## Case 4

[Forecast categorical output (>= 2 levels)](https://github.com/JiaxingQiu/FAIRStream/blob/main/FAIRStream/tutorial_case4.ipynb)

In this case study, we deal with **every 15 minutes prediction**. We will use 3 types of deep learning models to forecast an ICU adult patient's blood culture test results.
Input

> * ICU adults' vital signs and lab results in minutes

Output 

> * 3 categories of blood culture status -- positive / negative / no blood culture placed

Classification strategy
> * summarize/use a certain length of per-minute inputs to every 15 minutes record since admission
> * train, test datasets split by subject

## Case 5

[Interpretable Deep Learning](https://github.com/JiaxingQiu/FAIRStream/blob/main/FAIRStream/tutorial_case5.ipynb)

> In this case study, we are exploring deep learning interpretability on BSI prognosis, before, during and after training a CNN model on multi-variate time series medical record.
 
> we use hourly aggregated physiological data and lab results from 10,000 ICU patients. 1824 positive events and 31496 control group events are generated from the population. 

> we use 25 features selected by domain knowledge, 96 hours prior to the blood culture acquisition to classify positive test results from the control group -- negative test results and 4 days of randomly sliced baseline patient data.  

