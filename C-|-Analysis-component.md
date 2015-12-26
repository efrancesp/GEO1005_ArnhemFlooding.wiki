Describe the rationale behind the choice of analysis methods for the given scenario.

Describe in specific terms the analysis component of the SDSS:

* analysis workflow from input to output
* spatial analysis algorithms used
* functions created for data analysis
* other packages and functions used for data analysis (if any)

***

# Scenario: Flooding in Arnhem #

### Analysis workflow from input to output ###

The Input data for the city Arnhem is a Q-GIS-project including the following files
  * height-map as shape-file
  * landuse-map as shape-file
  * neighbourhood-map as shape-file
  * streets as shape-file
  * POIs as csv-file

The following points represent also Input data, but this Input is chosen and set by the User
  * water height as an input number given by user
  * Origin of the User
  * Destination (Apeldoorn, Ede, Doetinchem, Nijmegen) where the User want to go
  * own POIs, for example the location of the workplace
 
 sketch figure

Output: 
  * a layer that shows flooded areas as a shape-file
  * a routing graph based on the existing street-layer
  * warning messages how to behave to the given water height
  * forecast with expected rain fall, timestamp visualisation of rain-clouds movement over the area
  * an image that shows analysis results


### Spatial analysis algorithms used ###
  * Classification, Intersection and Union

### Functions created for data analysis ###

### Other packages and functions used for data analysis (if any) ###