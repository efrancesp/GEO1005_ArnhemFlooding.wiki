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
  * streets as a shape-file with lines and a classification-attribute
  * POIs (classified in Police Station, Fire Station, Hospital, Doctor and Other) as a shapefile
  * escape Points as a shape-file (a city in each cardinal direction): Apeldoorn, Ede, Doetinchem, Nijmegen
  * homes as a shape-file

<img src="https://raw.githubusercontent.com/efrancesp/GEO1005_ArnhemFlooding/4e3ee439fc3c42b38411bc4d9b7a6fc90d10d846/input1.PNG" width="120">


The following points represent also Input data, but this Input is chosen and set by the User
  * water height as an input number given by user
  * origin of the User
  * chosen destination (Apeldoorn, Ede, Doetinchem or Nijmegen), where the User wants to go
  * own POIs, for example the location of the workplace
 
 sketch figure

The following components of the PlugIn-Output are provided after analysis procedure depending on the chosen User Input variables: 
  * a layer that shows classified flooded areas as a shape-file with the attribute water height
  * a routing graph based on the existing street-layer
  * warning messages how to behave according to classification of current location
  * forecast-diagram of waterheight with expected rain fall, gif-file-visualisation of rain-clouds movement over the area
  * an image that shows analysis results


### Spatial analysis algorithms used ###

  * Classification: (WaterLevel at Jan's location + Elevation at Jan's location) - Elevation of each polygon -> determines Depth of flooding in each polygon.  This determines a map classified by varying flooded layers (Safe, Risk, and Danger regions).
  * get the intersection parts of the street network and the map with flooded layer (using obstruction for routing in OpenStreetMap)!!out

### Functions created for data analysis ###

  * _getLocalElevation(self,point)_: after clicking on the map, a point is temporary saved (_def enterLocation(self)_ and _def getPoint(self, mapPoint, mouseButton)_) and this point is used to get the intersecting polygon and its height
  * def getNetwork(self)
  * _createWaterLevelDiagram()_: takes up-to-date rainfall data for the Netherlands, combines it with the chosen water height and the actual location to design a matplotlib-line-diagram



### Other packages and functions used for data analysis (if any) ###
  * _QtGui_: to display a gif-file as a QMovie-object
  * _matplotlib_: to create the analysis diagram