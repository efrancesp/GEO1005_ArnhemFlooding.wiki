Describe the rationale behind the choice of data for the given scenario.

Describe in specific terms the data component of the SDSS:
* type of data used
* input format
* data (structure) requirements
* output format
* functions created for data handling
* other packages and functions used for data handling (if any)

***

# Scenario: Flooding in Arnhem #

When a city is threatened with floods, a risk assessment should be comprised per area according to relative water height. This means that for every part of the city, a classification should be given according to the danger the current water levels make up. Since observed water height is only a relative value, this has to be calculated for every area according to the actual height and the current water levels. Next, escape routes can be calculated, taking into account flooded area's as obstructions.

### Type of data used ###
Since the application should be freely accessible to each and any user, all data should be open source. 

### Input format ###
The basemap is a QGIS project composed of the following layers:
* background - PDOK - WMTS Raster
* roads - OpenStreetMap - POLYLINE Shapefile
* houses - OpenStreetMap - POLYGON Shapefile
* escape points - CSV
* POI's - CSV containing four different type classes

### Data (structure) requirements ###
[UML Class Diagram](https://github.com/efrancesp/GEO1005_ArnhemFlooding/blob/master/BaseMapClasses.class.violet.html)


### Output format ###
According to user input the following layers will be added to the basemap:
* obstacles - area's for which the relative water height exceeds the flood threshold - POLYGON Shapefile
* temporary network - network created from roads minus obstacles - POLYLINE Shapefile
* escape route - route from user defined origin to destination while avoiding obstacles - POLYLINE Shapefile

Also, a PNG image can be created from the visible canvas.

### Functions created for data handling ###


### Other packages and functions used for data handling (if any) ###