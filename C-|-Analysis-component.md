Describe the rationale behind the choice of analysis methods for the given scenario.

Describe in specific terms the analysis component of the SDSS:

* analysis workflow from input to output
* spatial analysis algorithms used
* functions created for data analysis
* other packages and functions used for data analysis (if any)

***

# Scenario: Flooding in Arnhem #

### Analysis workflow from input to output ###

  * Input data (city: Arnhem): a Q-GIS-project including the following files 
    * height-map as shape-file
    * landuse-map as shape-file
    * neighbourhood-map as shape-file
    * streets as shape-file
    * POIs as csv-file

  * extra Input data chosen and set by the User
    * water height as an input number given by user
    * Origin 
    * Destination (Apeldoorn, Ede, Doetinchem, Nijmegen)
    * own POIs
  sketch figure

  * Output: 
    * a layer that shows flooded areas
    * a routing graph based on the existing street-layer
    * warning messages how to behave to the given water height
    * forecast with expected rain fall, timestamp visualisation of rain-clouds movement over the area


### Spatial analysis algorithms used ###
  * Classification, Intersection and Union

### Functions created for data analysis ###

### Other packages and functions used for data analysis (if any) ###