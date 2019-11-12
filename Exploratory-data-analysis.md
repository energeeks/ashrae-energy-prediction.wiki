## Building Metadata
* Dataframe contains 1449 rows, where each row corresponds to a building
* Dataframe contains 6 columns (site_id, building_id, primary_use, square_feet, year_built, floor_count)
* Year_built and floor_count contain missing values encoded as NaNs: 774 and 1094 respectively
Imputate missing values using **sklearn** \
    `from sklearn.impute import SimpleImputer`\
    `imp = SimpleImputer(missing_values=np.nan, strategy='')`\
[Scikit-learn dokumentation](https://scikit-learn.org/stable/modules/impute.html)