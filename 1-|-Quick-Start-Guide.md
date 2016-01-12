Provide simple step by step instructions on how to use the plugin.
Start with details for loading the scenario, and setting it running.
Give an example of one task that demonstrates the plug-in use.

***

# Scenario: Flooding in Arnhem #

### Open Plugin and Scenario

Though the application is named _Flood Escape_, the plugin you will find in the Plugin Manager in QGIS is called _Interface Experiment_. After opening the _Flood Escape_ plugin, the first thing you need to do is to open the scenario containing all the data you need. You can open it by clicking the **Open Scenario** button and then finding the project file _Basemap.qgs_ delivered to you with the plugin. You can find it in the folder _Final Shapefiles_. You are now ready to assess your situation.

### Add Basic Information

In case the output from the plugin gets you to decide to evacuate the city, it is useful to start with specifying a direction you would like to travel towards, or maybe a point of interest that will be useful to visit on the way. The dropdown boxes shown give you the following options for this:
**Select Destination Layer** contains:
* _Escape Points_, for cities to flee towards
* _POIs_, Points Of Interest, for every Police Station, Fire Station, Hospital and Doctor in Arnhem.

Note: If you want to drive by a POI before you leave the city, you should enter the POI right now and the final destination later.

After this you can type in the current water height at your location (in centimeters). If you are not sure, leave the field at zero.  The **Get Location** button allows you to select the location you are at right now (directly by clicking on the map). After pinpointing your location on the map, a whole new range of options will be available for you.

Note: It is well advised to zoom in to your location before you click the **Get Location** button since you will not be able to pan or zoom once the button is clicked.
Note: Since this plugin also collects crowdsourced data, every clicked point and the specified water height are stored and remain visible on the map. This means that the data has been sent to the service center, so that the displayed information will be as up to date as possible.

### Water Height

Right after specifying your location, a pop up window appears displaying the local elevation of your current location and a plot of the water height you specified for that location, updated with real-time weather forecasting for the next five days. The **Water Height** tab that is activated at the bottom of the plugin displays another map containing live rainfall radar predictions from Buienradar. If the radar image is too small to see, click the **View Real Time** button below this map, to view the latest version uploaded by _Buienradar.nl_.

By now, the map on your screen may have changed according to the current flood levels. The light blue areas are _Risk Areas_ where the water is above 50 centimeters, and the dark blue areas are _Flooded Areas_, where the water levels have reached at least 1 meter. According to the water height in your current location a warning message will show up at the top of your screen, advising your best options. Unless the message is _Critical_, it will only be visible for 20 seconds but you have the option to pause the message at the very left side of the message.

The drop down menu above the radar image allows you to make flood prediction maps for the entire city according to the water height you select to view from the drop down. If you want to do this for another location, simply enter a new point with the button **Get Location**.

### Get your Escape Route

Now, you can ask the plugin to show you the fastest route to your evacuation or 'escape' direction. If you click on **Get Shortest Route**, a yellow line will show up on your screen indicating your escape route. You can now extend your route, from the location after **Select Destination** to the location after **Select Final Destination**. Here again, you have the choice between _Escape Points_ and _POIs_. 

You can delete the displayed routes with the **Delete Routes** button, however these will not be recoverable after clicking this button. You can calculate more routes additionally from newly selected points on the map. Please note that with every new click on the map, a new classification with be set according to the water height you enter.

### Save Image

At any point while using this plugin, you can save the map on your screen as an image to your machine. Click on the **...** button to specify a location on your machine and press save. A message saying **Your Message has been Saved** will show up.
