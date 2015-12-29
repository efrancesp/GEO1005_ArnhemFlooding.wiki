Describe the rationale behind the choice of analysis methods for the given scenario.

Describe in specific terms the analysis component of the SDSS:

* analysis workflow from input to output
* spatial analysis algorithms used
* functions created for data analysis
* other packages and functions used for data analysis (if any)

***

# Scenario: Flooding in Arnhem #

### Analysis workflow from input to output ###

The Input data for the scenario-city Arnhem is a Q-GIS-project including the following files.
  * a height-map (DEM) as a shape-file with polygons and heights as an attribute
  * a landuse-map as a shape-file with polygons and a land-cover attribute
  * a neighbourhood-map as a shape-file with polygons and a name-attribute ??
  * streets as shape-file with lines and a classification-attribute
  * POIs (classified in Police Station, Fire Station, Hospital, Doctor and Other) as a shapefile
  * escape Points (a city in each cardinal direction): Apeldoorn, Ede, Doetinchem, Nijmegen

![QGIS-Project Input]
(https://raw.githubusercontent.com/efrancesp/GEO1005_ArnhemFlooding/8481040a1e994d07aa836a18b3f56dabeaf152bf/input1.PNG)


The following points represent also Input data, but this Input is chosen and set by the User
  * water height as an input number given by user
  * origin of the User
  * chosen destination (Apeldoorn, Ede, Doetinchem or Nijmegen), where the User wants to go
  * own POIs, for example the location of the workplace
 
 sketch figure

Output: 
  * a layer that shows classified flooded areas as a shape-file with the attribute water height
  * a routing graph based on the existing street-layer
  * warning messages how to behave according to classification of current location
  * forecast with expected rain fall, timestamp visualisation of rain-clouds movement over the area
  * an image that shows analysis results


### Spatial analysis algorithms used ###

  * union land use, neighboorhoods and heights = basemap
  * combine chosen waterheight and the basemap = map with flooded layer (classified in water heights)
  * get the intersection parts of the street network and the map with flooded layer (using obstruction for routing in OpenStreetMap)

### Functions created for data analysis ###

### Other packages and functions used for data analysis (if any) ###