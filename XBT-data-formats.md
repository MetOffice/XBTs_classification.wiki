# Data Source

The source of the data is from the [World Ocean Database](https://www.nodc.noaa.gov/OC5/WOD/pr_wod.html) (WOD) [International Quality-controlled Ocean Database](http://www.iquod.org/  ) (IQuOD)
This data comes from the . Only the XBT measurements are used in this work, among [these measurment types](https://www.nodc.noaa.gov/OC5/WOD/CODES/WOD_Datasets.html). The XBT profiles are are downloaded from the WOD in netCDF4 format.

* https://data.nodc.noaa.gov/woa/WOD/DOC/wodreadme.pdf
* The data can be downloaded through this website:
  * https://www.nodc.noaa.gov/OC5/WOD/pr_wod.html


The classifications produced by this project will be used for bias corrections that will feed into the EN4 ocean temperature dataset:
* EN4: https://www.metoffice.gov.uk/hadobs/en4/ 

The data used as input for the XBT machine learning scripts is stored as CSV files for easy access and loading in pandas. The netCDF files from the WOD are preprocessed to extract the data needed, reformatted for ease of use and stored in CSV files organised per year. Some of the variables are renamed. The intermediate CSV files are used as input for the XBT machine learning scripts, which make it easier to access and load the dataset in pandas and prepare for ML algorithms.

# CSV input format

After preprocessing the netcdf files from WOD, the dataset contained in the CSV files has the following variables:

Columns:
* `country` - The country of origin of the ship making the measurements ([country list](https://www.nodc.noaa.gov/OC5/WOD/CODES/country_list.html))
* `lat` - latitude where the temperature profile was measured
* `lon` - longitude where the temperature profile was measured
* `date` - The data when the profile was measured (Format `YYYYMMDD`)
* `year` - The year when the profile was measured (type: integer, derived from `date`)
* `month` - The month when the profile was measured (type: integer, derived from `date`)
* `day` - The day when the profile was measured (type: integer, derived from `date`)
* `institute` - The institute responsible for taking the measurement. ([institutes list](https://www.nodc.noaa.gov/OC5/WOD/CODES/s_4_institute.html))
* `platform` - The platform where the measurement was taken. For XBT, this will be a ship. ([platforms list](https://www.nodc.noaa.gov/OC5/WOD/CODES/s_3_platform.html))
* `cruise_number` - The ID of the cruise where the measurement was taken ([cruises list](https://www.nodc.noaa.gov/OC5/WOD/CODES/allcruises.html))
* `instrument` - The model and manufacturer of the XBT instrument used to make the measurement. ([instruments list](https://www.nodc.noaa.gov/OC5/WOD/CODES/v_5_instrument.html) - This includes not just XBT measurements.)
* `model` - The model of the XBT instrument used to make the measurement. (derived from `instrument`)
* `manufacturer` - The manufacturer of the XBT instrument used to make the measurement. (derived from `instrument`)
* `max_depth` - The maximum value of depth in the corresponding depth profile (float)
* `imeta_applied` - A flag which is 1 if the intelligent metadata algorithm has already been applied.
* `id` - The unique ID for the measured profile.

The following variables are not usually extracted from the raw WOD netCDF files by the preprocessing, but there is functionality to do so is required. They are not extracted by default because these are the actual measurement profiles, which are not needed for inferring the metadata and take up a lot of space on disk. These variables are:
* `temperature_profile` - A list containing the measured temperatures. (list of floats)
* `temperature_quality_flag` - A list containing a quality flag for each value in the temperature profile. (list of floats)
* `depth_profile` - A list containing the measured depths. (list of floats)
* `depth_quality_flag` - A list containing a quality flag for each value in the depth profile. (list of floats)


# CSV classification output format

Classifications (and all outputs) are written to the experiment output directory, defined by the command-line option `--output-path`. Classification outputs can be output with all profiles in a single CSV file, or they can be split into one file per year or one file per month. See the [wiki page on running experiments](https://github.com/MetOffice/XBTs_classification/wiki/Running-XBT-experiments) for more details.

The classification output file name uses the template `xbt_classifications_{exp_name}_{datestamp}_{subset}.csv`, where:
* `exp_name` is a combination of classifier and a label for the input features e.g. `decisionTree_country`
* `datestamp` is the time and date when the experiment *started* in the format `YYYYDDMM_HHMM` e.g. `20200819_1642`
* `subset` refers to which part of the output is in this file. 
  * If writing to a single file, this will be `all`.
  * If writing each year to a separate file, this will be the year e.g. `1974`.
  * If writing each month to a separate file, this will be the year and month e.g. `197403` for March 1974.

All the variables that extracted during preprocessing and are present in the intermediate CSV files used as input to the machine learning scripts are also written to the classifications output file(s). The following additional output fields are produced and written out.

* `<target>_res_<classifier>_split<split_num>` - e.g. `instrument_res_decisionTree_split_2` Predicted value for target feature `target` produced by the machine learning algorithm `classifier`.
* `<target>_res_<classifier>_split<split_num>_code` - based on the variable with the same name without the `_code` suffix, this translates that variable using the WOD encoding scheme for the target variable, if one exists. If there is no WOD code table for the target variable, this will not be produced.
* `classification_quality_flag_<target>_res_<classifier>_split<split_num>` -  e.g. `classification_quality_flag_instrument_res_decisionTree_split_2` 
quality flag for the output field `<target>_res_<classifier>_split<split_num>`. The values are as follows:
  * 0 - Known value - this value for this profile comes from the input
  * 1 - Machine learning prediction - the value for this profile was produced by a machine learning algorithm
  * 2 - intelligent metadata - this profile has no known label and the machine learning algorithm was unable to predict a value, so the intelligent metadata algorithm has been used instead.

(*There may some additional fields present in the classification output. These are debug fields and can be ignored for the puposes of downstream dataset production.*)

# CSV metrics format
The CSV metrics files have names with the following pattern:
`xbt_metrics_{experiment_name}_{datestamp}.csv`

The table results has one row for each year in the datasets, with each column a different metrics and subset. Column names follow this template `<metric>_<subset>_<split>_<instrument>` , where:
* `<metrics>` - the accuracy metric, including recall, precision, f1, support.
* `<subset>` - The subset of the data, either train, test or unseen.
* `<split>`- The number of the split for results from cross-validation.
* `<instrument>` - This is either a specific instrument, which means that this value was calculated for profiles with this label. `all` means it is the value for `<metric>` calculated for all instruments for the `<subset>` and `<split>.`

example columns:
* `recall_train_4_all`
* `precision_test_4_XBT: AXBT (TSK - TSURUMI SEIKI Co.)`

## Overall scores

A summary of the metrics for the labelled dataset are written to a score file with filename following the pattern `xbt_score_{experiment_name}_cv_{datestamp}.csv`, for example `xbt_score_decisionTree_countryLatLon_cv_20200814_1104.csv`.

The columns include:
* `name` The name of the subset, including subset and split number
* `subset` The data subset, either train, test or unseen
* `precision_all` The precision score for this subset.
* `recall_all` The recall score for this subset.
* `f1_all` The f1 score for this subset.
* `support_all` The number of profiles for this subset.

## Classifier state files

These files save the memory state of the estimator object after training, using the `joblib` python library. The objects  are saved using `joblib.dump` function to a file in the experiment output directory following the template `xbt_classifier_{experiment_name}_{split_num}.joblib`.

These files are then used by the `run_inference` script, using the `joblib.load` function. The trained classifier(s) are load and used to generate new predictions consistent  with those previously generated with the same classifier.

## Experiment files

The experiment files define most of the parameters for an experiment, except for the file paths on disk. They are specified in a JSON file. There is no fixed template for these files, but those provided in the repository follow this template: `xbt_param_{classifier}_{input_features}.json`.

* `input_features` list of the input feature to the machine learning algorithm
* `output_feature` the name of the target feature for the machine learning algorithm
* `year_range` *optional* A tuple containing the start and end year of the data. If this is ommitted the year range is derived from the data.
* `parallel_jobs` - *optional* Number of jobs to run for the parts of the processing that can be done in parallel
* `preproc` *optional* Dictionary for preprocessing, if this needs to be run. Should include a `prefix` and `suffix` should be in the dictionary.
* `split` Options relating to how to split the data for cross-validation into train and test sets.
* `experiment_name` A string used to describe the experiment in file paths and logs.
* `learner` - Dictionary describing the details of the classifier algorithm to be used in the experiment.
* `tuning` - The details of the hyperparameter tuning, if running a hyperparameter tuning experiment.

Once the experiment has run, an output JSON file is produced, that is mostly a copy of the input with a few extra parameters. This experiment file should be used with the `run_inference` script, to produce new classification with the previously trained classifiers. The features added when running the experiment include:
* `classifier_fnames` This is a list of the classifier state files saved after training. These files are assumed to be in the same directory as the JSON experiment file.

