## Step by step instructions on how to use the plugin:


* Save the folder GEO1005-Fire in the C folder (C:\GEO1005-Fire).
* Open the QGIS.
* Download the plugin Time Manager.

![](https://github.com/VagosAplas/GEO1005-Fire/blob/master/step%20by%20ste%20pictures/1.png)  

* Download the plugin FireSDSS.

![](https://github.com/VagosAplas/GEO1005-Fire/blob/master/step%20by%20ste%20pictures/2.jpg)  

* Push the plugin button.

![](https://github.com/VagosAplas/GEO1005-Fire/blob/master/step%20by%20ste%20pictures/3.png) 
 
* The plugin opens. It contains 5 different tabs (General, Data, Analysis, Reporting, Save).

### General tab: 

![](https://github.com/VagosAplas/GEO1005-Fire/blob/master/step%20by%20ste%20pictures/4.png) 

* Click the Fire Location button to open the Scenario.  The Scenario.qgs is loaded automatically. If not, then open the file Scenario.qgs that is saved in the   following path: C:\GEO1005-Fire\Scenario\Scenario.qgs.

![](https://github.com/VagosAplas/GEO1005-Fire/blob/master/step%20by%20ste%20pictures/5.png) 
 
* Choose which service you need (Police Station, Fire Station, Hospital).The location of every service is depicted on the map.

### Data tab:

* Select the layer(s) (None (as default), Event, Smoke, Obstacles, Fire_Hydrant, Origin_Destination, River, Pedestrian, Road, Building, Police_Station, Fire_Station, Hospital, Delft) you want to show on the canvas.

![](https://github.com/VagosAplas/GEO1005-Fire/blob/master/step%20by%20ste%20pictures/6.png)  

* Set the selected layer(s) invisible.

![](https://github.com/VagosAplas/GEO1005-Fire/blob/master/step%20by%20ste%20pictures/7.png)  

### Analysis tab:

![](https://github.com/VagosAplas/GEO1005-Fire/blob/master/step%20by%20ste%20pictures/8.png)   
 
* The shortest route from the fire station to the fire location will be calculated (the obstacles will be avoided). A new layer, named Shortest_Route is created.

![](https://github.com/VagosAplas/GEO1005-Fire/blob/master/step%20by%20ste%20pictures/17.png) 
   
* Information about the shortest route will be reported.

![](https://github.com/VagosAplas/GEO1005-Fire/blob/master/step%20by%20ste%20pictures/9.png)  
  
* Delete the shortest route.

![](https://github.com/VagosAplas/GEO1005-Fire/blob/master/step%20by%20ste%20pictures/10.png) 
   
* Define the radius of the area in which the water hydrants are available (30-100m from the incident).

![](https://github.com/VagosAplas/GEO1005-Fire/blob/master/step%20by%20ste%20pictures/11.png) 
   
* Get/clean water hydrants inside the defined from the user buffer.

![](https://github.com/VagosAplas/GEO1005-Fire/blob/master/step%20by%20ste%20pictures/12.png) 
  
* The Get Smoke button sets the layer Smoke visible. 
* Activate the Time Manager and click the button to show the changing area that depending on the spread of the smoke differs during time.

![](https://github.com/VagosAplas/GEO1005-Fire/blob/master/step%20by%20ste%20pictures/13.png) 
   
* To activate Time Manager, the two buttons shown above should be pressed.

![](https://github.com/VagosAplas/GEO1005-Fire/blob/master/step%20by%20ste%20pictures/14.png) 
   
* First, click the Get Threatened Area. The buildings threatened by the smoke are stored in layer Threatened_Build. Update the Threatened buildings, while the smoke is spreading.

**Reporting tab:**

![](https://github.com/VagosAplas/GEO1005-Fire/blob/master/step%20by%20ste%20pictures/15.png) 
  
* Click the button to have the information about the fire location, fire event and the affected building reported. The number of the threatened buildings and the population that need to be evacuated, are provided for decision making.

### Save tab:

![](https://github.com/VagosAplas/GEO1005-Fire/blob/master/step%20by%20ste%20pictures/16.png)  
  
* Click Save button to save the canvas as a .png image named as “Map” under the project folder.

Quick Start Guide Video:
[![Quick-start Guide](https://github.com/VagosAplas/GEO1005-Fire/blob/master/Capture.PNG)](https://youtu.be/r55gDyo335w)
