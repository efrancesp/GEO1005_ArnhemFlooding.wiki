Describe the rationale behind the choice of visualisation techniques for the given scenario.

Describe in specific terms the visualisation component of the SDSS:
* visualisation elements (maps and/or charts)
* design characteristics of individual elements
* functions created for data visualisation
* other packages and functions used for data visualisation (if any)

***

# Scenario: Flooding in Arnhem #

### Visualization elements (maps and/or charts) ###

The SDSS interface is an interactive map that visually presents flooding classified with the Dutch standards of safety. Users like Jan can zoom into their location or other locations of interest, such as a family member's home, to determine how critical the flooding is. Included in the map are locations of emergency resources such as police stations and hospitals. The user can select these points of interest, other locations, or evacuation directions to get the shortest and safest route printed to the map. Additionally, the user can view current radar weather forecasts from Buienradar to predict the amount of rainfall they can expect to see in the next few hours. They can then input this predicted water level and the map will display the flooding results for that prediction. In this way, the user can make the best possible decision of action.

### Design characteristics of individual elements ###

* Elevation: [semi-transparent blue to red color ramp] background coloring, typical DEM colors
* Water Level: [red to yellow to green] intuitively based on danger level
* Roads: [light gray] subtle, actual color of roads
* Homes: [subtle dark purple] enough to see when zoomed-in, but not the focal point of the map
* Escape Directions: [red arrows] stands out and red indicates emergency
* POIs: [stars in shades of green] star shape stands out but shades of green show they are related but not critical for everyone's use

### Functions created for data visualization ###

The most important visualization function of this plugin is the water level plotting.  Here the user can instantly determine his or her situation and get the feedback they need to make informed decisions.  To calculate the water level, we consider the vector-based elevation data divided into polygons of 'equal' height.  We determine whether the water level has reached the specific height of a polygon.  If it has, we classify the polygon area as in danger and give it a red color.  The next level is colored yellow as to indicate warning, water could quickly be approaching.  Areas that are more or less 'safe' at the moment are given green shading and are marked safe.

### Other packages and functions used for data visualization (if any) ###

Additionally, the weather data is linked from second-party websites such as Buinenradar.  The gif below is a map of current weather conditions over the Netherlands.  This is a quick visualization reminder for users about what they can expect in the coming hours.  Using this and the plot of rainfall, also provided, users like Jan can guess how much flooding they expect in a few hours time and update the flooding map accordingly.

![](http://www.buienradar.nl/image/?type=forecast3hourszozw&fn=buienradarnl-1x1-ani700-verwachting-3uur.gif)