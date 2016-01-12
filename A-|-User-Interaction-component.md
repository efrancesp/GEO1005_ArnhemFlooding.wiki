Describe all the features related to user interface and user workflow. It should include:

* Description of one Use Case for the selected scenario
* Diagram of the user experience workflow
* Explanation of the GUI concept, using sketches and diagrams
* Screenshots of the actual GUI and application window in its various states, to demonstrate specific features

***

# Scenario: Flooding in Arnhem #

### Description of one Use Case for the selected scenario

The selected scenario is located in the city _Arnhem_ belonging to the province _Gelderland_ near the _Nederijn River_ with around about 736.100 inhabitants. The Situation is a partially flooded city due to a huge volume of rainfall and the river overflowing its banks. The weather forecast for the region Arnhem is predicting lasting rain and storms. 

Our Plugin-User, Jan, is interested in general information like:
  *  how city areas of Arnhem are affected by his own chosen water height regarding to the actual water height or to an forecast water height? 
  *  how is the weather forecast for the upcoming dates?
  *  how should I behave depending on the water height, when is my house not safe anymore? 

But he also has personal questions, which may differ depending on the Jan's situation, like:
  *  which water height is getting my home into danger
  *  which POIs, like doctors and the police, are still reachable? 
  *  which is my fastest escape to one of the cardinal directions from my POI?

### Diagram of the user experience workflow ###

![Use Case Diagram]
(https://raw.githubusercontent.com/efrancesp/GEO1005_ArnhemFlooding/6025f613c5dcf7a81940f11019b1dd5b4e605331/figures/user_case.PNG)

### Explanation of the GUI concept, using sketches and diagrams ###
[1] The biggest part of the Graphical User Interface (GUI) is used for the visualization of the analysed data like the flooded city area or the escape routing. The user can move the his screen section after his interests, he can zoom in and out and can use general Q-GIS tools like the "Identifiy Feature"-tool. 

[2] The legend is helpful to classify the versatile POIs and supports a friendly User Interface.

[3] Section 3 shows the Plugin-Header with the self-designed logo and a short Plugin-Description. Underneath some User Function are listed like selecting the 	cardinal direction for the escape-routing. 

[4] This Section shows the weather forecast with a map including cloud movements, a water height diagram based on the rainfall, the option to insert a chosen water height for visualization results and information output about how to behave after inserting the Users location and a chosen water height.


![Graphical User Interface]
(https://raw.githubusercontent.com/efrancesp/GEO1005_ArnhemFlooding/b7ac6d3b0bff1a8cf674c91dca122fbbd54f69e6/GUI_with_numbers.PNG)
### Screenshots of the actual GUI and application window in its various states, to demonstrate specific features ###

[1] Heading, Logo, PlugIn and Open Scenario Button

[2] Option to choose a Destination Layer (POIs/Escape-Points) and its Attribute. Another option is to choose a water height for the current location the user will specify on the map (Button Get Location).

[3] A Tab-Widget to offer the Routing option on the first page by choosing Origin Layer and its Attribute, the same way like selecting the Destination, in stead of the clicked point as Origin. The Second Tab shows an up-to-date weather radar view, with the option to open the buienradar-Website in a new Window. The third tab guides to these Wiki entries to offer the User more background Information for the PlugIn.

[4] Extra function which was not mentioned in the first sketches: a function to save the visualization (depending on the Users need).

![Graphical User Interface QGIS]
(https://raw.githubusercontent.com/efrancesp/GEO1005_ArnhemFlooding/b054ba58194432f0e4cd19ac81872f2828a4f114/figures/gui.png)