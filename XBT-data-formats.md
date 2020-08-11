# WOD data

This data comes from the [World Ocean Database](https://www.nodc.noaa.gov/OC5/WOD/pr_wod.html). Only the XBT measurements are used in this work, among [these measurment types](https://www.nodc.noaa.gov/OC5/WOD/CODES/WOD_Datasets.html).

Information of the WOD data:
https://www.nodc.noaa.gov/OC5/WOD/wod_codes.html


# CSV input format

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
* `model` - 
* `manufacturer` - 
* `temperature_profile` - 
* `temperature_quality_flag` - 
* `depth_profile` - 
* `max_depth` - 
* `depth_quality_flag` - 
* `imeta_applied` - 
* `id` - 
* date
* year
* month
* day
* institute
* platform
* cruise_number
* instrument
* model
* manufacturer
* temperature_profile
* temperature_quality_flag
* depth_profile
* max_depth
* depth_quality_flag
* imeta_applied
* id

# CSV classification output format

xx

# CSV metrics format

xx

