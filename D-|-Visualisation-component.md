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

![]
(https://github.com/efrancesp/GEO1005_ArnhemFlooding/blob/master/figures/plot%20test.JPG)

### Design characteristics of individual elements ###
![]
(https://raw.githubusercontent.com/efrancesp/GEO1005_ArnhemFlooding/754de3dcd5a36d75f9eedd039a3048d9e0a4ceff/figures/flooded%20areas.png)


* Elevation: [semi-transparent grayscale color ramp] background coloring, not the focus
* Flooding / Risk Levels: [dark / light blue] intuitively water colored to determine intensity of flooding
* Roads: [light gray] subtle, actual color of roads
* Homes: [subtle dark purple] enough to see when zoomed-in, but not the focal point of the map
* Escape Directions: [bright green arrows] stands out and green indicates safety
* POIs: [stars in shades of orange] star shape stands out but shades of orange show they are related but not critical for everyone's use
* Crowd Source Data: [light green circle points] subtly show data that other users have previously submitted

### Functions created for data visualization ###

The main visualization functions of this plugin are the water level plotting and routing functions.  Here the user can instantly determine his or her situation and get the feedback they need to make informed decisions.  To calculate the water level, we consider the vector-based elevation data divided into polygons of 'equal' height.  We determine whether the water level has reached the specific height of a polygon.  If it has, we classify the polygon area as 'flooded' and give it a dark blue color.  The next level is colored light blue as to indicate a 'risk', water could quickly be approaching.  Areas that are more or less 'safe' at the moment are given no shading and are marked safe.

### Other packages and functions used for data visualization ###

Additionally, weather data is linked from a second-party website, Buinenradar.  The gif below (and included in our plugin) is a map of current radar weather conditions over the Netherlands.  This is a quick visualization reminder for users about what they can expect in the coming hours.  Using this and the plot of rainfall, also provided as a pop-up, users like Jan can guess how much flooding they expect in a few hours time and update the flooding map accordingly.

![](http://www.buienradar.nl/image/?type=forecast3hourszozw&fn=buienradarnl-1x1-ani700-verwachting-3uur.gif)