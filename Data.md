### Raw Data
* Table format data
* SQL database

### Processed Data
* MVTS TFDS
* MVTS DF

![Processed Data](https://github.com/UVA-CAMA/FAIRStream/blob/main/resources/processed_data.png)


### Metadata

To incorporate the FAIRness principle, FAIRStream automated data querying and engineering are driven by the following structural metadata:
* Definition of an episode for a multivariable time-series source data
* Dictionaries
    * csv_source_dict -- the dictionary drives CSV Pool Querying API
    * sql_source_dict -- the dictionary drives SQL DB Querying API
    * variable_dict -- the dictionary drives Data Engineering API



#### Episode 
![episode](https://github.com/UVA-CAMA/FAIRStream/blob/main/resources/episode.png)
#### Dictionaries

* CSV source file dictionary

        "source_1": {
            "csv_file_1": {
                "include": True,
                "path": "cohort_1 csv_file_1 full path here",
                "info": "a short description of cohort_1 csv_file_1",
                
            },
            "file_2": {
                "include": True,
                "path": "cohort_1 csv_file_2 full path here",
                "info": "a short description of cohort_1 csv_file_2",
                
            }
        },
        "source_2": { 
            "csv_file_1": {
                "include": True,
                "path": "cohort_2 csv_file_1 full path here",
                "info": "a short description of cohort_1 csv_file_1",
                
            },
            "file_2": {
                "include": False,
                "path": "cohort_2 csv_file_2 full path here",
                "info": "a short description of cohort_1 csv_file_2",
                
            }
        }
