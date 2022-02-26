### Data Catalog
#### UVA 2017-2021 Dataset (received 02/24/2022)
Tab by tab from the excel file (OMOP request labs_and_vitals_bsi_and_entropy.xlsx)

* Labs 
> 2022_02Feb23_UVAEMR438_Labs.txt (Labs_headers.xlsx) <br>
>> `Mrn`: admission id <br>
>> `Icu_Stay_ID`: icu id <br>
>> `ICU_Start_Instant`: admission date time <br>
>> `ICU_End_Instant`: discharge date time <br>
>> `OrderInstant`: lab ordered date time <br>
>> `CollectionInstant`: lab collected date time <br>
>> `ResultInstant`: lab result report date time <br>
>> `Test_Name`: name / type of the blood test <br>
>> `Component_Name`: lab variable name <br>
>> `Lab_Value`: lab variable value <br>
>> `Unit`: lab variable unit <br>



* Vitals 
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


* Fio2 / O2 flow rate
> 2022_02Feb23_UVAEMR438_Fio2_O2 flow Rate_PEEP.txt (Fio2_O2 flow Rate_PEEP_headers.xlsx) <br>
>> `Mrn`: admission id <br>
>> `Icu_Stay_ID`: ICU ID <br>
>> `ICU_Start_Instant`: admission date time <br>
>> `ICU_End_Instant`: discharge date time <br>
>> `Measurement Time`: O2 measured date time <br>
>> `Flowsheet Row Display Name`:  name of the measurement of O2 <br>
>> `Measurement Value`: value of o2 flow measurement <br>
>> `Flowsheet Template Display Name`: monitor source info <br>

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
>> `Mrn`: Admission id <br>
>> `Sex`: sex <br>
>> `Race`: race <br>
>> `Ethnicity`: ethnicity <br>
>> `Icu_Stay_ID`: ICU id <br>
>> `Age_At_Entry_Into_ICU`: age at admission <br>
>> `ICU_Start_Instant`: admission date time <br>
>> `ICU_End_Instant`: discharge date time <br>

> 2022_02Feb23_UVAEMR438_Closest wt_ht before ICU stay.xlsx <br>
>> `Mrn`: admission ID <br>
>> `Icu_Stay_ID`: ICU ID <br>
>> `ICU_Start_Instant`: admission date time <br>
>> `wt_TakenDateTime`: weight taken date time <br>
>> `Weight (ounces)`: weight <br>
>> `ht_TakenDateTime`: height taken date time <br>
>> `Height (inches)`: height <br>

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


 



 

