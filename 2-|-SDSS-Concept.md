Describe the objective of the SDSS with reference to the chosen scenario. List, describe and illustrate its main features, covering the different components of a SDSS:
* User Interaction
* Data
* Analysis
* Visualisation
* Reporting

***

# Scenario: Flooding in Arnhem #

If storms and heavy rain hit a city such as Arnhem, flooding can quickly escalate emanating from the Nederijn River running through the center of the city.  It is important to analyze all available information in order to direct people to safety in such a disaster. A suitable tool for disaster management is a Spatial Decision Support Systems (SDSS), which combines data about the city infrastructure, weather conditions, flooding forecast and evacuation routes. With this system, individuals can independently determine the situation of their homes and family members to quickly take action toward safety.

### User Interaction ###

The target user of our SDSS is an inhabitant of Arnhem, Jan, for example. When Jan's city begins to flood, he becomes concerned about his family, friends, home, and health.  Since Jan is working at the time the flooding starts, he wants to know if the water has reached his doorstep and if he can get home safely. If he is lucky and the flooding has not yet reached his home, he wants to know if he can locate family members and friends and to prepare the house.  Additionally, he may need to know the fastest and safest evacuation routes if the rain is projected to continue.  Luckily, Jan's office is out the severe danger zone, but if it wasn't, he would want to know where the nearest emergency crew, hospital, or police station is located. 

An SDSS should be able to visually inform Jan about areas of flooding within the city, the impact on roads and infrastructure, and the forecast for flood intensity. This helps him decide what actions are necessary for his safety and that of his family and friends.  

### Data ###

The SDSS model contains many combined sources of data to give Jan the information he needs. The following data layers are used:

* Height: local elevation data of Arnhem
* Houses: locations used as start points for evacuation
* POIs: location, name, and category of emergency needs such as hospitals and police stations
* Escape Points: location, direction, distance, and time used as destination point for evacuation
* Roads: network of traffic routes attainable as escape routes
* Weather: Radar image of rain fall in the area (from Buienradar) used for prediction
* Projected Water Height: chosen water height, specified by the user, based on location to visualize future conditions

### Analysis ###

Analyzing Jan's condition is a compilation of the data layers named above.  The main calculations are as follows:

* Vector DEM polygons: Conversion of raster height map to vector for city of Arnhem
* Water height + DEM: take input water height or use default to determine water height of each polygon
* Classification: determine safety level of each polygon based on water height
* Routing: evacuation routes out of the city via POIs or point click user input
* Prediction: local weather forecast rain volume charted from online sources for prediction estimates

### Visualization ###

The SDSS interface is an interactive map that visually presents flooding classified with the Dutch standards of safety.  Users like Jan can zoom into their location or other locations of interest, such as a family member's home, to determine how critical the flooding is.  Included in the map are locations of emergency resources such as police stations and hospitals.  The user can select these points of interest, other locations, or evacuation directions to get the shortest and safest route printed to the map.  Additionally, the user can view radar weather forecasts from Buienradar to predict the amount of rainfall they can expect to see in the next few hours.  They can then input this predicted water level for their area and the map will display the updated flooding results.  In this way, the user can make the best possible decision of action.

### Reporting ###

The output of the SDSS is information about the state of the user's location or the location they select.  This includes any predictions they may have made along with current routes they can use to efficiently get to the places they need to reach at such a critical time.  This map can be internally saved and printed to a local machine for use on-the-go.  The SDSS is updated in real-time as the disaster progresses, always providing up-to-date hazards and warnings.

***
**Note:** in further plugin development flooded areas could be used as obstacles for the routing. A more detailed weather prediction could be added, also including humidity and wind. Also, the water height could be influenced by active river level data. The DEM could be made more precise, so that more subtle differences can be made visible. Crowd sourced data could get a time stamp and a user identification. Also, the user could get an option to input his own POIs.