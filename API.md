### FAIRStream API -- CSV Pool

Overview:

![alt text](https://github.com/UVA-CAMA/FAIRStream/blob/main/resources/csv_api.png)

* **Querier**
  * Create study csv pool: loop through all source files listed in source dictionary, create a csv pool folder containing multiple csv files, one per each subject. [1]
      * *Main function --  FAIRStream.querier.create_csv_pool()*
* **Engineer**
  * Sampling subset subject cohort: for studies involving large subject population, subset subject cohort by a certain sample size or fraction, use bootstrapping without replacement, read sampled subject csvs by file name. [2]
      * *Main function -- FAIRStream.engineer.make_mvts_df_from_csv_pool()*

  * Make cleaned event/episode chunks table: based on variable dictionary, uniform variable names, fix dtype and outliers, merge seperate files from a same patient by time and uid, customise imputation methods, return one numeric Multi-Variate Time Series event chunks table, that is ready for machine learning approaches. [3]
      * *Main function -- FAIRStream.engineer.make_mvts_df_from_csv_pool()* 
  * Train test dataset split: split training and testing dataframe by given fraction ratio and spliting type (event-wise or subject-wise). [4]
      * *Main function -- FAIRStream.engineer.split_df()*
  * Convert DataFrames to TFDS: convert dataframes of any size to a 3D Multi-Variate Time Series TensorFlow Dataset. [5]
      * *Main function -- FAIRStream.engineer.make_mvts_tfds_from_df()*


