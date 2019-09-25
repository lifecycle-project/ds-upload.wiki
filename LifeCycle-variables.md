When you want to join the LifeCycle project you need to harmonise and upload the LifeCycle variables. The harmonisation manual is located here: [harmonisation manual]().

## For researchers
You have to perform the steps below to make yourself part of the analysis platform and have access to services like Github and RStudio.

* Signup on the [LifeCycle Github](https://github.com/lifecycle-project/analysis-tutorials/blob/master/README.md)
* Signup on the [analysis platform](https://analysis.lifecycle-project.eu)

## For data managers
To actually do analysis you have to harmonise you data and upload it to the central LifeCycle catalogue and your own Opal instance as well.

### Installing the LifeCycle R-package
See: [installation guide](https://github.com/lifecycle-project/analysis-protocols/blob/master/README.md)

>IMPORTANT: for troubleshooting check: [troubleshooting guide](https://github.com/lifecycle-project/analysis-protocols/blob/master/TROUBLESHOOTING.md)

#### Data dictionary
You can upload and import the data dictionary you want in one run. You need to specify the data dictionary version, your cohort identifier and you own version of your data upload. 

Check youtube channel: [lifecycle-project](https://www.youtube.com/channel/UCrenSIv4N-unFsVuPR_xqZA?view_as=subscriber)

Or execute these commands in your R-console:

```R
library(lifecycleProject)
lc.login(hostname = 'https://my-own-opal.org', username = 'admin', password = 'my-pw')
lc.populate.core(cohort_id = 'dnbc', dict_version = '1_0', data_version = '1_0')
```

#### Importing the actual data
You have to upload the actual data in CSV-format. However you can import your data into the reshaping command in whatever format you like (Stata, SPSS, SAS or CSV). You can run the reshape script to upload your data in one run.

Check youtube channel: [lifecycle-project](https://www.youtube.com/channel/UCrenSIv4N-unFsVuPR_xqZA?view_as=subscriber)

Or execute these commands in your R-console:

```R
library(lifecycleProject)
lc.login(hostname = 'https://my-own-opal.org', username = 'admin', password = 'my-pw')
lc.reshape.core(input_path = 'C:\MyDocuments\source_file.sav', input_format = 'SPSS')
```

You have your data files now uploaded to Opal. You can now import them in your already existing table structure.

Check youtube channel: [lifecycle-project](https://www.youtube.com/channel/UCrenSIv4N-unFsVuPR_xqZA?view_as=subscriber)

Or execute these actions:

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
