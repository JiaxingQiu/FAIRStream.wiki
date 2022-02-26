### Data Catalog
#### UVA 2017-2021 Dataset (received 02/24/2022)
Tab by tab from the excel file (OMOP request labs_and_vitals_bsi_and_entropy.xlsx)

* Labs (All labs except culture)
> 2022_02Feb23_UVAEMR438_Labs.txt (Labs_headers.xlsx) <br>

* Vitals - Li: "Since you don't know which monitors you would like to pull data, I have pulled all vital values and provide the flowsheet template name and id for you to filter the values you would like for the Nurse read and monitors."
> 2022_02Feb23_UVAEMR438_vitals.txt (Vitals_headers.xlsx) <br>
>> `Mrn`: admission id <br>
>> `ICU_Stay_ID`: ICU ID <br>
>> `ICU_Start_Instant`: admission date time <br>
>> `ICU_End_Instant`: discharge date time <br>
>> `Measurement Time`: vital signs measurement time <br>
>> `Flowsheet Row Display Name`: Vital sign variable name <br>
>> `Measurement Value`: Vital sign variable value <br>
>> `Flowsheet Template Epic Id`: Epic monitor / unit / nurse info <br>
>> `Flowsheet Template Name`: Epic monitor / unit / nurse info <br>
>> `Flowsheet Template Display Name`: Epic monitor / unit / nurse info <br>


* Fio2_O2 flow rate
> 2022_02Feb23_UVAEMR438_Fio2_O2 flow Rate_PEEP.txt (Fio2_O2 flow Rate_PEEP_headers.xlsx) <br>

* Culture
> 2022_02Feb23_UVAEMR438_Culture labs.xlsx <br>
>> `mrn`: admission id <br>
>> `ICU_Stay_ID`: ICU id <br>
>> `ICU_Start_Instant`: admission date time <br>
>> `ICU_End_Instant`: discharge date time <br>
>> `OrderInstant`: blood culture ordered date time <br>
>> `CollectionInstant`: blood culture collected date time <br>
>> `ResultInstant`: blood culture result reported date time <br>
>> `TestName`: type of blood culture <br>
>> `Component_Name`: <br>
>> `Lab_Value`: lab result note value <br>

* TXP status
> 2022_02Feb23_UVAEMR438_Transplant_YN.xlsx <br>
>> `mrn`: admission id <br>
>> `Transplanted`: transplant recipients yes or no <br>

* Demographics
> 2022_02Feb23_UVAEMR438_ICU Base pop_Demographics.xlsx <br>
> 2022_02Feb23_UVAEMR438_Closest wt_ht before ICU stay.xlsx <br>

* Meds-treatments
> 2022_02Feb23_UVAEMR438_abx_days.xlsx <br>
> 2022_02Feb23_UVAEMR438_Chmotherapy_meds_days.xlsx <br>
> 2022_02Feb23_UVAEMR438_Immunosuppressive drug therapy_YN.xlsx <br>
> 2022_02Feb23_UVAEMR438_Pressors_YN.xlsx <br>
> 2022_02Feb23_UVAEMR438_Steroids_YN.xlsx <br>
> 2022_02Feb23_UVAEMR438_Hemodialysis_YN.xlsx <br>
> 2022_02Feb23_UVAEMR438_Foley Catheter YN.xlsx <br>
> 2022_02Feb23_UVAEMR438_Vent_StartEnd.xlsx <br>
> 2022_02Feb23_UVAEMR438_Warfarin_Dofetilide.xlsx <br>

* Diagnoses - Anytime. Not limited only before ICU stay (Note: Mrn and ICU_Stay_ID (except diagnoses files) provide in all files for easy data linking.)
> 2022_02Feb23_UVAEMR438_Diagnoses_YN.xlsx <br>

 



 

