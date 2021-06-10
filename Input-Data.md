# Introduction
The first part of the main script defines the input data. Starting with the shapefile containing the fires from the European Fire Database. This is imported as a `DependentVariable` object, which only contains the attribute `data`: a Pandas DataFrame with all attributes from the input shapefile from the European Fire Database. These are: `LEVL_CODE, NUTS_ID, CNTR_CODE, NAME_LATN, NUTS_NAME, MOUNT_TYPE, URBN_TYPE, COAST_TYPE, FID_1, nlightning, nhuman, nunknown, balightning, bahuman, baunknown, NUTS_Area, N_RATIO and BA_RATIO`. The last three of attributes have been added manually via the `$AREA` function in QGIS, and by calculating `N_RATIO = nhuman / nlightning` and `BA_RATIO = bahuman / balightning`.

After reading the data of the dependent variable, one can add independent variables as an `IndependentVariable` object. This class object takes `ID, name, author, filename` and `source` as required input arguments:
* `ID`: This is an integer describing the id of the input data. Note that each unique input dataset has its own ID. The ID that belongs to each dataset is specified below.
* `name`: This is a string that holds the name of the input dataset. For example: 'altitude' or 'Tree Cover Density 2018'. Note that any string could be used.
* `author`: This is a string that holds the name of the author of each dataset. For example: 'Jacobsen et al. 2019' or "EEA Copernicus Land Monitoring Service". Note that any string could be used.
* `filename`: This is a string that corresponds to the filename of each unique ID. If the specified file at the passed filename is unknown, the required data will be generated at the location of the passed filename. Read more about the required folder structure, or the format of the required input data.
* `source`: This is a string that references to the source of the input data. For example: 'http://dx.doi.org/10.5067/LIS/LIS-OTD/DATA302' or 'https://code.earthengine.google.com/84d4275b0e18ab06912db61f430259ac'.

In the `IndependentVariable` class, the dataset corresponding to each ID will be loaded as a pandas DataFrame and added to the object with the value `data`. 

# Unique ID's and Input Format
Each `IndependentVariable` object has a unique ID and specific way that the input data has to be stored for the algorithm to be able to read the data properly. The ID's and format of the inputs are specified in the table below:

| ID   | Name                                | Input Format|
| -----|-------------------------------------| ----------------------------------------------|
| 1    | Low Impact Land                     | Input is a .xls (NUTS3 Zonal Statistics) file at path: ‘…\a0Data\b03ExcelCSV\<filename.xls>’. <br><br> If this file does not yet exist, it will be generated automatically if the raster provided by the paper of Jacobsen et al. is stored as: ‘…\a0Data\b01Rasters\01_Jacobsen2019_LowImpact.tif’|
| 2    | Digital Elevation MODEL (GMTED2010) | Input is a .xls (NUTS3 Zonal Statistics) file at path: ‘…\a0Data\b03ExcelCSV\<filename.xls>’. <br><br> If this file does not yet exist, it will be generated automatically if the raster is stored as: ‘…\a0Data\b01Rasters\01_Altitude_DEM.tif’ <br><br> Note that other DEM’s might suffice as well, but the GMTED2010 was used in the research. |
| 3    | Population Density                  | Input is a .tsv file which can be directly downloaded [here](https://ec.europa.eu/eurostat/web/products-datasets/-/demo_r_d3dens). The file has to be stored according to this: ‘…\a0Data\b03ExcelCSV\<filename.tsv>’, and the algorithm will open the data and place it as desired in an independent variable object. |
| 4    | Lightning Data                      |  |
| 5    | Tree Cover Density                  |  |
| 6    | Interannual Variability in Burned Area |  |
| 7    | Topographic Ruggedness Index |  |
