## Data
### Raw source data
* Tabulated data 
    * Tabulated data will be split into pieces of CSVs, *one CSV per subject per source per file*, be read in as pandas DataFrame objects, and be concatenated into one sub-cohort DataFrame to process.
* SQL database
    * FAIRStream support conditional querying a database by `sql_source_dict.json` dictionary structure. 

### Processed modeling data
* MVTS TFDS
* MVTS DF

![Processed Data](https://github.com/UVA-CAMA/FAIRStream/blob/main/resources/processed_data.png)


## Metadata

To incorporate the FAIRness principle, FAIRStream automated data querying and engineering are driven by the following structural metadata:
* Definition of an episode for a multivariable time-series source data
* Dictionaries
    * csv_source_dict -- the dictionary drives CSV Pool Querying API
    * sql_source_dict -- the dictionary drives SQL DB Querying API
    * variable_dict -- the dictionary drives Data Engineering API

### Episode 
![episode](https://github.com/UVA-CAMA/FAIRStream/blob/main/resources/episode.png)

### Dictionaries
* **CSV source file dictionary**

        "source_1": {
            "csv_file_1": {
                "include": True,
                "path": "cohort_1 csv_file_1 full path here",
                "info": "a short description of cohort_1 csv_file_1"``
            },
            "file_2": {
                "include": True,
                "path": "cohort_1 csv_file_2 full path here",
                "info": "a short description of cohort_1 csv_file_2"
            }
        },
        "source_2": { 
            "csv_file_1": {
                "include": True,
                "path": "cohort_2 csv_file_1 full path here",
                "info": "a short description of cohort_1 csv_file_1"
            },
            "file_2": {
                "include": False,
                "path": "cohort_2 csv_file_2 full path here",
                "info": "a short description of cohort_1 csv_file_2"
            }
        }




* **Variable dictionary**
    * **"__uid", "__time", "__anchor"**
        * "src_names": list of column names of a same variable from one or multiple source files
        * "label": readable label for a variable 
        * "unique_per_sbj": whether or not a variable value should be unique per study subject
        * "unit": the unit of a variable if any
        * "factor" / "numeric" of "__anchor": variable type of "__anchor", "__anchor" must be a prespecified variable with time index associated. 

                "__uid": {
                    "src_names": ["id", "subjectnbr", "ID"],
                    "label": "unique study subject id",
                    "unique_per_sbj": True
                },
                "__time": {
                    "src_names": ["hoursincebirth"],
                    "label": "time since birth",
                    "unique_per_sbj": False,
                    "unit": "hour"
                },
                "__anchor": {
                    "src_names": ["y"],
                    "label": "anchor of an episode",
                    "unique_per_sbj": False,
                    "factor": {
                        "levels": {
                            "1": ["1", "1.0"],
                            "2": ["2", "2.0"],
                            "3": ["3", "3.0"]
                        }
                    }
                },
                "log_BI": {
                    "output": True,  # set output to True if this variable is an output
                    "src_names": ["log_burden_index"],
                    "label": "log of episode burden index",
                    "unique_per_sbj": False,
                    "numeric": {
                        "unit": "log(percentage of daily episode duration +0.0001)",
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
                "age": {
                    "input": True,  # set input to True if this variable is an input
                    "src_names": ["Age"],
                    "label": "patient age at admission",
                    "unique_per_sbj": True,
                    "numeric": {
                        "unit": "year",
                        "cutoff": {  # cohort
                            "quantile_min": 0.0005,
                            "quantile_max": 0.9995,
                            "value_min": 0,
                            "value_max": 120,
                        },
                        "impute_per_sbj": {
                            "forward": 0,
                            "backward": 0
                        }
                    }
                },
                "HRMean": {
                    "input": True,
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
                            "forward": 1,
                            "backward": 0
                        }
                    }
                }