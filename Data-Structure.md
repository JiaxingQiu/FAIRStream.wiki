### Raw source data
* Tabulated data 
    * Tabulated data will be split into pieces of `CSV`s, *one `CSV` per subject per source per file*, be read in as pandas DataFrame objects, and be concatenated into one sub-cohort DataFrame to process.
* SQL database
    * FAIRStream supports conditional querying a database by `sql_source_dict.json` dictionary structure. 

### Processed model data
* MVTS TFDS -- Multi-Variable Time Series TensorFlow Dataset object. Support TensorFlow Deep Learning APIs.
* MVTS DF -- Multi-Variable Time Series DataFrame object. Support any machine learning API and language by saving and exporting.

![Processed Data](https://github.com/UVA-CAMA/FAIRStream/blob/main/resources/processed_data.png)


### Metadata

To incorporate the FAIRness principle, FAIRStream automated data querying and engineering are driven by the following structural metadata:
* Definition of an episode for a multivariable time-series source data
* Dictionaries
    * csv_source_dict -- the dictionary drives CSV Pool Querying API
    * sql_source_dict -- the dictionary drives SQL DB Querying API
    * variable_dict -- the dictionary drives Data Engineering API

#### Episode 
To make an **MVTS** model dataset, users must define an episode/time window in the FAIRStream pipeline. For each episode --
* `time_unit`: string of unit of intergar time index (i.e. `time_unit='hour' / time_unit='day' / time_unit='minutes'`)
* `time_resolution`: resolution of a time bin if user want to aggregate the raw time unit scale (i.e. `time_unit='minute', time_resolution=15` means aggregate variables from every minute to every 15 minutes)
* `input_time_len`: time units (in raw scale) length of input variables, "using how long of inputs to predict the outputs"
* `output_time_len`: time units (in raw scale) length of output variables, "predicting how long of the outputs into the future"
* `time_lag`: time units (in raw scale) lag between the last observation of inputs and the first observation of outputs
* `anchor_gap`: minimum time gap (in raw scale) between 2 episodes

![episode](https://github.com/UVA-CAMA/FAIRStream/blob/main/resources/episode.png)

#### Dictionaries
Dictionaries are key driving roles in data querying and engineering processing, written in JSON format and will be stored as `.json` files in a subfolder `\metadata` under your working directory.

* **CSV source file dictionary**
    * `"source_N"`: source key to specify a study cohort, if multiple centers (i.e. patient population) are involved in a study.
    * `"file_N"`: file name key to specify a file source from the same cohort, (i.e. vital signs and lab results of one patient cohort might be stored in separate CSV files)
    * `"include"`: indicator of whether a file should be included and read into the final model data
    * `"path"`: the full file path
    * `"info"`: a short description of source file contents

                   "source_1": {
                        "csv_file_1": {
                            "include": true,
                            "path": "cohort_1 csv_file_1 full path here",
                            "info": "a short description of cohort_1 csv_file_1"
                        },
                        "file_2": {
                            "include": true,
                            "path": "cohort_1 csv_file_2 full path here",
                            "info": "a short description of cohort_1 csv_file_2"
                        }
                    },
                    "source_2": {
                        "csv_file_1": {
                            "include": true,
                            "path": "cohort_2 csv_file_1 full path here",
                            "info": "a short description of cohort_1 csv_file_1"
                        },
                        "file_2": {
                            "include": false,
                            "path": "cohort_2 csv_file_2 full path here",
                            "info": "a short description of cohort_1 csv_file_2"
                        }
                    }



* **Variable dictionary**
    * **`"__uid", "__time", "__anchor"`** (primary keys)
        * `"src_names"`: list of column names of a same variable from one or multiple source files
        * `"label"`: readable label for a variable 
        * `"unique_per_sbj"`: whether or not a variable value should be unique per study subject
        * `"unit"`: the unit of a variable if any
        * `"factor" / "numeric"`: variable type of "__anchor", "__anchor" must be a prespecified variable with time index associated. 

                  "__uid": {
                      "src_names": ["id","ID","subject_id","subject_id"],
                      "label": "unique subject id for current study",
                      "unique_per_sbj": true
                  },
                  "__time": {
                      "src_names": ["tsa","tsa","timeMinutes","timeMinutes"],
                      "label": "time since admission",
                      "unit": "minute"
                  },
                  "__anchor": {
                      "src_names": ["True_positive","True positive"],
                      "label": "anchor for an episode",
                      "unique_per_sbj": false,
                      "factor": {
                        "levels": {
                          "__neg_nbc": ["0","0.0","nan"],
                          "__pos": ["1","1.0"]
                        },
                        "impute_per_sbj": {
                          "nan_level": "__neg_nbc"
                        }
                      }
                   }        


    * **`"unique_variable_name"`**
        * `"input" / "output"`: indicators if this is an input variable or output variable
        * `"src_names"`: list of column names of the same variable from one or multiple source files
        * `"label"`: a readable label for a variable 
        * `"unique_per_sbj"`: whether or not a variable value should be a unique per study subject
        * `"unit"`: the unit of a variable if any
        * `"factor" / "numeric"`: variable type, for simplicity, an variable can only be either numeric or factor.
        * `"cutoff"`: outlier boundaries specified by study field professionals 
        * `"impute_per_sbj"`: within-subject-imputation, choose how long a numeric variable value at a certain time index should be carried forward or backward. (i.e. a patient's lab results normally would not change drastically within a few hours)
        * `"levels"`: selected levels of a factor variable (levels not listed will be excluded), unified level names and a corresponding list of raw source names 

                "numeric_output_varname": {
                    "output": False,  # set the output to True if this variable is an output
                    "src_names": ["burden_index", "Burden Index"],
                    "label": "log of respiratory event burden index",
                    "unique_per_sbj": False,
                    "numeric": {
                        "scaler": "none",
                        "unit": None,
                        "cutoff": {
                            "quantile_min": 0.0005,
                            "quantile_max": 0.9995,
                            "value_min": -8,
                            "value_max": 0,
                        },
                        "impute_per_sbj": {
                            "forward": 0,
                            "backward": 0
                        }
                    }
                },
                "factor_output_varname": {
                    "output": True, 
                    "src_names": ["primary_outcome","Primary_Outcome", "True_positive', "True Positve"],
                    "label": "blood culture test result for sepsis or bloodstream infection",
                    "unique_per_sbj": False,
                    "factor": { 
                        "levels": {
                            "pos": ["Positive", "1", "positive"],
                            "neg": ["Negative", "0", "negative"]
                        }
                    },
                    "impute_per_sbj": {
                        "nan_level": "unknown"
                    }
                },
                "age": {
                    "input": True,  # set input to True if this variable is an input
                    "src_names": ["Age", "age"],
                    "label": "patient age at admission",
                    "unique_per_sbj": True,
                    "numeric": {
                        "scaler": "none",
                        "unit": "year",
                        "cutoff": {  # cohort
                            "quantile_min": 0.0005,
                            "quantile_max": 0.9995,
                            "value_min": 0,
                            "value_max": 90,
                        },
                        "impute_per_sbj": {
                            "forward": 0,
                            "backward": 0
                        }
                    }
                },
                "HRMean": {
                    "input": False,
                    "src_names": ["HRMean", "HeartRate"],
                    "label": "patient houly mean heart rate",
                    "unique_per_sbj": False,
                    "numeric": {
                        "unit": "beats per minute",
                        "cutoff": {  # cohort
                            "quantile_min": 0.0005,
                            "quantile_max": 0.9995,
                            "value_min": 40,
                            "value_max": 140,
                        },
                        "impute_per_sbj": {
                            "forward": 4,
                            "backward": 0
                        }
                    }
                },
                "gender": {
                    "input": False,
                    "src_names": ["sex","Sex","Gender","GENDER"],
                    "label": "subject gender",
                    "unique_per_sbj": True,
                    "factor": {
                        "levels": {
                            "Male": ["male", "Male", "0","m"],
                            "Female": ["female", "Female", "1","f"]
                        }
                    },
                    "impute_per_sbj": {
                        "nan_level": "unknown"
                    }
                }