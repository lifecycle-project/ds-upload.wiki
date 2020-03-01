## Background
A major aim of LifeCycle is to bring together massive amounts of data from existing pregnancy and child cohorts and biobanks into one open and sustainable, multi-disciplinary EU Child Cohort Network. To c

To ensure sure that the EU Child Cohort Network is both open and sustainable, LifeCycle is using the data-sharing platform DataSHIELD and the data warehouse Opal. 

## For researchers
In order to gain access to data, researchers must sign up to the LifeCycle analysis platform. It is also strongly recommended to also sign up to the LifeCycle Github, where users can share code and expert

* Signup on the [LifeCycle Github](https://github.com/lifecycle-project/analysis-tutorials/blob/master/README.md)
* Signup on the [analysis platform](https://analysis.lifecycle-project.eu)

## For data managers
Participating cohorts must harmonise data following the data harmonisation manuals provided above, perform quality-control checks on their harmonised data and upload descriptions of harmonisation to the L

### Installing the LifeCycle R-package
See: [installation guide](https://github.com/lifecycle-project/analysis-protocols/blob/master/README.md)

>IMPORTANT: for troubleshooting check: [troubleshooting guide](https://github.com/lifecycle-project/analysis-protocols/blob/master/TROUBLESHOOTING.md)

#### Data dictionary
To simplify the upload and importing of data dictionaries, LifeCycle has written an R function that carries out these steps in one run. When running the function, you need to specify the data dictionary v

A video guiding you through the process can be found here:

Check youtube channel: [import data dictionary](https://youtu.be/XBG6-V9lYMI){:target="_blank"}

Alternatively, execute these commands in your R-console:

```R
library(lifecycleProject)
lc.login(hostname = 'https://my-own-opal.org', username = 'admin', password = 'my-pw')
lc.populate.core(cohort_id = 'dnbc', dict_version = '1_0', data_version = '1_0')
```

#### Importing the actual data
To facilitate data upload to Opal and ensure data are in the correct format, LifeCycle has written an R command to separate variables into the correct tables and reshape repeated measures into long format

A video guiding you through the process can be found here:

Check youtube channel: [upload data](https://youtu.be/e2djh33_dtg)

Alternatively, execute these commands in your R-console:

```R
library(lifecycleProject)
lc.login(hostname = 'https://my-own-opal.org', username = 'admin', password = 'my-pw')
lc.reshape.core(input_path = 'C:\MyDocuments\source_file.sav', input_format = 'SPSS')
```

>**IMPORTANT** You can specify your upload format! So you do not have to export to CSV first. Supported upload formats are: 'SPSS', 'SAS', 'STATA' and 'CSV'.

Having run these commands, your data will now be uploaded to Opal. You can now import these data into the tables you created above by running the "lc.populate" function.

A video guiding you through the process can be found here:

Check youtube channel: [import data into Opal](https://youtu.be/caVS8uL5VCg)

Alternatively, execute these actions:

1. Go to Opal webinterface
2. Login
3. Select "Projects" 
4. Select "lifecycle_x_x" 
5. Select "Import"
6. Choose the CSV-file
7. Select the target table (depending on your choice regarding the file you have chosen)
 ~/RProjects/analysis-protocols.wiki   master ± 
 ~/RProjects/analysis-protocols.wiki   master ± cat LifeCycle-variables.md
## Background
A major aim of LifeCycle is to bring together massive amounts of data from existing pregnancy and child cohorts and biobanks into one open and sustainable, multi-disciplinary EU Child Cohort Network. To create this network, data from participating cohorts need to be harmonised - that is, disparate datasets need to be transformed into one cohesive dataset. The harmonisation manuals from the different work packages can be found here: [harmonisation manual]().

To ensure sure that the EU Child Cohort Network is both open and sustainable, LifeCycle is using the data-sharing platform DataSHIELD and the data warehouse Opal. 

## For researchers
In order to gain access to data, researchers must sign up to the LifeCycle analysis platform. It is also strongly recommended to also sign up to the LifeCycle Github, where users can share code and expertise:

* Signup on the [LifeCycle Github](https://github.com/lifecycle-project/analysis-tutorials/blob/master/README.md)
* Signup on the [analysis platform](https://analysis.lifecycle-project.eu)

## For data managers
Participating cohorts must harmonise data following the data harmonisation manuals provided above, perform quality-control checks on their harmonised data and upload descriptions of harmonisation to the LifeCycle catalogue. Once these steps are completed, data can be uploaded to the cohort's Opal instance.

### Installing the LifeCycle R-package
See: [installation guide](https://github.com/lifecycle-project/analysis-protocols/blob/master/README.md)

>IMPORTANT: for troubleshooting check: [troubleshooting guide](https://github.com/lifecycle-project/analysis-protocols/blob/master/TROUBLESHOOTING.md)

#### Data dictionary
To simplify the upload and importing of data dictionaries, LifeCycle has written an R function that carries out these steps in one run. When running the function, you need to specify the data dictionary version, your cohort identifier and you own version of your data upload. 

A video guiding you through the process can be found here:

Check youtube channel: [import data dictionary](https://youtu.be/XBG6-V9lYMI){:target="_blank"}

Alternatively, execute these commands in your R-console:

```R
library(lifecycleProject)
lc.login(hostname = 'https://my-own-opal.org', username = 'admin', password = 'my-pw')
lc.populate.core(cohort_id = 'dnbc', dict_version = '1_0', data_version = '1_0')
```

#### Importing the actual data
To facilitate data upload to Opal and ensure data are in the correct format, LifeCycle has written an R command to separate variables into the correct tables and reshape repeated measures into long format. Data can be imported in whatever format you like (Stata, SPSS, SAS or CSV) when running the command. Running the command will separate data into the relevant tables, reshape repeated measures to long format and upload data to Opal in one run.

A video guiding you through the process can be found here:

Check youtube channel: [upload data](https://youtu.be/e2djh33_dtg)

Alternatively, execute these commands in your R-console:

```R
library(lifecycleProject)
lc.login(hostname = 'https://my-own-opal.org', username = 'admin', password = 'my-pw')
lc.reshape.core(input_path = 'C:\MyDocuments\source_file.sav', input_format = 'SPSS')
```

>**IMPORTANT** You can specify your upload format! So you do not have to export to CSV first. Supported upload formats are: 'SPSS', 'SAS', 'STATA' and 'CSV'.

Having run these commands, your data will now be uploaded to Opal. You can now import these data into the tables you created above by running the "lc.populate" function.

A video guiding you through the process can be found here:

Check youtube channel: [import data into Opal](https://youtu.be/caVS8uL5VCg)

Alternatively, execute these actions:

1. Go to Opal webinterface
2. Login
3. Select "Projects" 
4. Select "lifecycle_x_x" 
5. Select "Import"
6. Choose the CSV-file
7. Select the target table (depending on your choice regarding the file you have chosen)
8. Click on "Next"
9. Click on "Next"
10. Determine that you all variables are matched, otherwise you need to fix your source-data first
11. Click on "Finish"
12. Check the "Task logs"

It will match your data dictionary and determine which variables are matched or not. You can re-upload the source files as often as needed.