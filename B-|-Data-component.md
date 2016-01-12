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
Since the application should be freely accessible to each and every user, all data should be open source.

### Input format ###
The basemap is a QGIS project composed of the following layers:
* elevation - AHN - vectorized POLYGON Shapefile
* roads - OpenStreetMap - POLYLINE Shapefile
* homes - OpenStreetMap - POLYGON Shapefile
* escape points - CSV to POINTS Shapefile
* POIs - CSV to POINTS Shapefile containing four different type classes

### Data (structure) requirements ###
![UML Class Diagram](https://raw.githubusercontent.com/efrancesp/GEO1005_ArnhemFlooding/5b0346ae6a54eb99e639fce366d3b3c960b8aabd/figures/UML%20new.JPG)

### Output format ###
According to user input the following layers will be added to the basemap:
* crowd source - POINT shapefile
* routes - POLYLINE Shapefile
* flooded area - POLYGON Shapefile
* risk area - POLYGON Shapefile

Also, a PNG image can be created from the visible canvas.

### Functions created for data handling ###
The main functionality of the application is the classification of each area according to relative water height. In order to do this, areas need to be made up of polygons attributed with their heights. Since height maps are available as raster files, they were manually converted into polygons containing all city areas with average relatively equal elevation.

The user inputs water height as a cumulative value, representing the water level above average. The program calculates the difference as relative waterheight, classifying these according to set flood thresholds.

The road network is then used for calculating an escape route. As origin point, the user can choose either a point click on the canvas, a house, or a POI, and as destination, a POI or one of the five evacuation directions.