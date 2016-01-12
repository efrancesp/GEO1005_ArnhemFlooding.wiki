Describe the rationale behind the choice of analysis methods for the given scenario.

Describe in specific terms the analysis component of the SDSS:

* analysis workflow from input to output
* spatial analysis algorithms used
* functions created for data analysis
* other packages and functions used for data analysis (if any)

***

# Scenario: Flooding in Arnhem #

### Analysis workflow from input to output ###

The Input data for the scenario-city Arnhem is a QGIS-project including the following files:
  * a height map (DEM) as a shape-file with polygons and heights as an attribute
  * streets as a shape-file with lines and a classification-attribute
  * POIs (classified in Police Station, Fire Station, Hospital, Doctor and Other) as a shapefile
  * escape Points as a shape-file (a city in each cardinal direction): Apeldoorn, Ede, Den Bosch, Doetinchem, Nijmegen
  * homes as a shape-file

<img src="https://raw.githubusercontent.com/efrancesp/GEO1005_ArnhemFlooding/1bdfcbf36ee3ad6aa9b4839ee44f53a7c72212be/input2.PNG" width="150">


The following points represent also Input data, but this Input is chosen and set by the User:
  * waterheight chosen by the user
  * origion: location of the user or any other selected point on the map/ POIs/ Escape-Points
  * chosen destination (Apeldoorn, Ede, Doetinchem, Den Bosch or Nijmegen) where the user wants to evacuate to/ POIs
 
<img src="https://raw.githubusercontent.com/efrancesp/GEO1005_ArnhemFlooding/709cf8faddff360cd2fe0017cea2bbbc5e12824f/figures/in.PNG" width="350">

<img src="https://raw.githubusercontent.com/efrancesp/GEO1005_ArnhemFlooding/709cf8faddff360cd2fe0017cea2bbbc5e12824f/figures/in1.PNG" width="350">

The following components of the PlugIn-Output are provided after analysis procedure depending on the chosen User Input variables: 
  * a layer that shows classified flooded areas as a shape-file with the attribute water height
  * a routing graph based on the existing street-layer
  * warning messages directing how to behave according to the safety level of the current location
  * forecast-diagram of chosen waterheight plus expected rain fall, weather-rader-visualisation of rain-clouds movement over Netherlands
  * an image that shows analysis results


### Spatial analysis algorithms used ###

  * Classification: (WaterLevel at Jan's location + Elevation at Jan's location) - Elevation of each polygon -> determines Depth of flooding in each polygon.  This determines a map classified by varying flooded layers (Safe, Risk, and Danger regions).

### Functions created for data analysis ###

  * combination of functions, so after clicking on the map, a point is temporary saved and this point is used to get the intersecting polygon and its height
  * Routing function that is calculating a routing graph from a chosen point or a selected POIs/Escape-Points to another POIs/Escape-Points
  * a function that takes up-to-date rainfall data for the Netherlands, combines it with the chosen water height and the actual location to design a matplotlib-line-diagram



### Other packages and functions used for data analysis (if any) ###
  * _QtWebKit_: to display a QWebView and to open QWebPages
  * _matplotlib_: to create the analysis diagram