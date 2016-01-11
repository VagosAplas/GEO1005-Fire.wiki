# Step by step instructions on how to use the plugin:

* Save the folder GEO1005-Fire in the C folder (C:\GEO1005-Fire).
* Open the QGIS.
* Download the plugin Time Manager.
![](https://github.com/VagosAplas/GEO1005-Fire/blob/master/step%20by%20ste%20pictures/1.png)  
* Download the plugin FireSDSS.
*  
* Push the plugin button.
*  
* The plugin opens. It contains 5 different tabs (General, Data, Analysis, Reporting, Save).
* General tab: 
*  
* Click the Fire Location button to open the Scenario. The Scenario.qgs is loaded automatically. If not, then open the file Scenario.qgs that is saved in the following path: C:\GEO1005-Fire\Scenario\Scenario.qgs.

*  
* Choose which service you need (Police Station, Fire Station, Hospital). The location of every service is depicted on the map.

* Data tab:
* Select the layer(s) (None (as default), Event, Smoke, Obstacles, Fire_Hydrant, Origin_Destination, River, Pedestrian, Road, Building, Police_Station, Fire_Station, Hospital, Delft) you want to show on the canvas.
*  

* Set the selected layer(s) invisible.
*  

* Analysis tab:
*  
* The shortest route from the fire station to the fire location will be calculated (the obstacles will be avoided). A new layer, named Shortest_Route is created.
*  
* Information about the shortest route will be reported.
*  
* Delete the shortest route.
*   
* Define the radius of the area in which the water hydrants are available (30-100m from the incident).
*   
* Get/clean water hydrants inside the defined from the user buffer.
*  
* The Get Smoke button sets the layer Smoke visible. 
* Download and activate the Time Manager and click the button to show the changing area that depending on the spread of the smoke differs during time.
*  
* To activate Time Manager, the two buttons shown above should be pressed.
*  
* First, click the Get Threatened Area. The buildings threatened by the smoke are stored in layer Threatened_Build. Update the Threatened buildings, while the smoke is spreading.

* Reporting tab:
*  
* Click the button to have the information about the fire location, fire event and the affected building reported. The number of the threatened buildings and the population that need to be evacuated, are provided for decision making.

* Save tab:
*  
* Click Save button to save the canvas as a .png image named as “Map” under the project folder.

