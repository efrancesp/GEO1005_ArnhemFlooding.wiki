Describe the rationale behind the choice of analysis methods for the given scenario.

Describe in specific terms the analysis component of the SDSS:

* analysis workflow from input to output
* spatial analysis algorithms used
* functions created for data analysis
* other packages and functions used for data analysis (if any)

***

# Scenario: Flooding in Arnhem #

### Analysis workflow from input to output ###

The analysis function of this SDSS plugin takes geographical data, infrastructure information, and weather conditions of Arnhem to provide the user with a map of flooded and risk areas.

#### Input Parameters ####

The Input data for the scenario-city Arnhem is a QGIS-project that includes the following shapefiles:

  * _Escape_Points_: a shape-file of cities in each evacuation direction (Apeldoorn, Ede, Den Bosch, Doetinchem, Nijmegen)
  * _POIs_: a shapefile classified by Police Station, Fire Station, Hospital, Doctor, or Other and location coordinates
  * _Roads_: a shape-file with polyline roads used for routing cropped around the city
  * _Homes_: a shape-file of OpenStreetMap buildings filtered by size (buildings greater than 5 sq.m but less than 600 sq.m)
  * _Elevation_ (DEM): a shape-file with polygons features and attributed average elevation per polygon
 
<img src="https://raw.githubusercontent.com/efrancesp/GEO1005_ArnhemFlooding/77f1ae8382a7a4889b59ff8b41836cea1a998271/figures/input3.PNG" width="150">

The remaining input shapefiles of the project are placeholders that will be updated to create the final output (see below).

The following represent additional user-chosen / user-set Input data collected by the plugin:
  * _Destination_ (and Layer): user-specified evacuation destination (for Escape_Point layer: Apeldoorn, Ede, Doetinchem, Den Bosch or Nijmegen and POIs layer)
  * _Waterheight_: water level in cm., specified by the user, for a chosen location
  * _Location_: user-specified coordinate location, or any other click-selected point on the map canvas, POIs, or Escape-Points, used for calculation
  * _Predicted Waterheight_: additional input for specifying water level predictions
  * _Alternate Start Point_: additional point used for route calculation
 
<img src="https://raw.githubusercontent.com/efrancesp/GEO1005_ArnhemFlooding/709cf8faddff360cd2fe0017cea2bbbc5e12824f/figures/in.PNG" width="350">

<img src="https://raw.githubusercontent.com/efrancesp/GEO1005_ArnhemFlooding/709cf8faddff360cd2fe0017cea2bbbc5e12824f/figures/in1.PNG" width="350">

#### Output Parameters ####

The following components of the plugin output are provided after the analysis procedure has been completed- all depending on the chosen input variables:

  * _Crowd Source_: a layer that saves input water levels and locations from user input
  * _Routes_: a routing graph based on the existing street-layer and input origin / destination points
  * _FloodedArea_: a layer that shows classified flooded areas (> 1m water) as a shape-file with the attributed water height
  * _RiskArea_: a layer that shows classified risk areas (> 0.5m water) as a shape-file with the attributed water height
  * _Warning Messages_: top panel; direct how to behave according to the safety level of the current location (Dutch safety standards)
  * _Forecast Diagram_: chosen water height plus expected rain fall, weather radar visualization of rain-clouds movement over Netherlands

### Spatial analysis algorithms used ###

  * _Classification_: (WaterLevel at Jan's location + Elevation at Jan's location) - Elevation of each polygon -> determines Depth of flooding in each polygon.  This determines a map classified by varying flooded layers (Safe, Risk, and Flooded regions).

### Functions created for data analysis ###

  * _Point Click_: used by a combination of functions; after clicking on the map, a point is temporarily saved and this point is used to get the intersecting polygon and its height
  * _Routing_: calculates a routing graph from a chosen point or a selected POI / Escape_Point to another POI / Escape_Point
  * _Weather_: a function that takes up-to-date rainfall data for the Netherlands, combines it with the chosen water height and the actual location to design a matplotlib-line-diagram


### Other packages and functions used for data analysis (if any) ###
  * _QtWebKit_: to display a QWebView and to open QWebPages
  * _matplotlib_: to create the analysis diagram