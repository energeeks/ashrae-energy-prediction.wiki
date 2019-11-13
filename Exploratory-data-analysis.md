## Building Metadata
* Dataframe contains 1449 rows, where each row corresponds to a building
* Dataframe contains 6 columns (site_id, building_id, primary_use, square_feet, year_built, floor_count)
* Year_built and floor_count contain missing values encoded as NaNs: 774 and 1094 respectively \
Impute missing values using **sklearn** \
    `from sklearn.impute import SimpleImputer`\
    `imp = SimpleImputer(missing_values=np.nan, strategy='')`\
[Scikit-learn dokumentation](https://scikit-learn.org/stable/modules/impute.html)

## Weather dataframe
* Dataframe consists of 139773 rows and 9 columns (site_id, timestamp, air_temperature, cloud_coverage, dew_temperature, precip_depth_1_hr, sea_level_pressure, wind_direction, wind_speed) \
Missing data per feature: \

Feature | Nr. of missing data
-------|----------
air_temperature | 55
cloud_coverage   |     69173
dew_temperature   |      113
precip_depth_1_hr  |   50289
sea_level_pressure   | 10618
wind_direction    |     6268
wind_speed        |      304