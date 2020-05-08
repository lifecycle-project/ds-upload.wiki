## Background
A major aim of LifeCycle is to bring together data from existing pregnancy and child cohorts and biobanks into one open and sustainable, multi-disciplinary EU Child Cohort Network (https://lifecycle-project.eu). 

To ensure sure that the EU Child Cohort Network is both open and sustainable, LifeCycle is using the data-sharing platform DataSHIELD and the data warehouse Opal. 

## For researchers
In order to gain access to data, researchers must sign up to the LifeCycle analysis platform. It is also strongly recommended to also sign up to the LifeCycle Github, where users can share code and expert

* Signup on the [LifeCycle Github](https://github.com/lifecycle-project/analysis-tutorials/blob/master/README.md)
* Signup on the [analysis platform](https://analysis.lifecycle-project.eu)

## For data managers
Participating cohorts must harmonise data following the data harmonisation manuals provided above, perform quality-control checks on their harmonised data and upload descriptions of harmonisation to the LifeCycle catalogue. The last step is uploading the data into Opal. The guide below guides you through the process.

### Installing the LifeCycle R-package
See: [installation guide](https://github.com/lifecycle-project/analysis-protocols/blob/master/README.md)

>IMPORTANT: for troubleshooting check: [troubleshooting guide](https://github.com/lifecycle-project/analysis-protocols/blob/master/TROUBLESHOOTING.md)

#### Data dictionary
To simplify the upload and importing of data dictionaries, LifeCycle has written an R package that carries imports and uploads the data dictionaries and data in one run. When running the package, you need to specify the data dictionary version and the data input file.

**Prerequisites:**
- To upload the core variables, you need to merge all the variables that are obtained in the dictionary of the core variables. So in general that means merge the data of WP1 and WP3 into one set.
- To upload the outcome variables, you need to merge all the variables that are obtained in the dictionary of the outcome variables. So in general this means merge the data of WP4, WP5 and WP6 into one set. 

A video guiding you through the process can be found here:

Check youtube channel: [upload data dictionaries and data into opal](https://youtu.be/fUrpbstPCsU)

Alternatively, execute these commands in your R-console:

```R
library(lifecycleProject)
lc.login(hostname = 'https://my-own-opal.org', username = 'admin', password = 'my-pw')
lc.upload(cohort_id = 'dnbc', dict_version = '2_0', dict_kind = 'core', data_version = '1_0', data_input_path = 'C:/my-source-file.csv')
```

>**IMPORTANT**: Check if the data is correctly imported in the tables in Opal. Randomly select some values and check if they are correct with your actual data. That should be sufficient to know if the data is imported correctly, 

>**IMPORTANT**: You can run this package for the core variables and for the outcome variables. Each of them requires changing some parameters in the function call. So dict_kind specific 'core' or 'outcome' variables and dict_version specifies the data dictionary version (check the changelogs here: https://github.com/lifecycle-project/analysis-protocols/tree/master/changelogs). 

>**IMPORTANT** You can specify your upload format! So you do not have to export to CSV first. Supported upload formats are: 'SPSS', 'SAS', 'STATA' and 'CSV'.

Having run these commands, your data will now be uploaded to Opal. You can now import these data into the tables manually in Opal.

A video guiding you through the process can be found here:

Check youtube channel: [import data into Opal](https://youtu.be/BKDnIAQzpdY)

Alternatively, execute these actions:

1. Navigate to the Opal web interface
2. Login with you credentials
3. Select "Projects" 
4. Select "lifecycle_#cohort#_#dict_kind#_x_x" 
5. Select "Import"
6. Choose the CSV-file
7. Select the target table (depending on your choice regarding the file you have chosen)
8. Click on "Next"
9. Click on "Next"
10. Determine that you all variables are matched, otherwise you need to fix your source-data first
    **IMPORTANT**: make sure no NEW variables are introduce
11. Click on "Finish"
12. Check the "Task logs" (on the left side of the screen, in the icon bar)

It will match your data dictionary and determine which variables are matched or not. You can re-upload the source files as often as needed.