The fire has appeared in a commercial building in the Center of Delft. The analysis methods that need to be done are related to the incident and the safety of the people. In order to achieve a fast and effective result the Command Center sends information to the different services (Police Station, Fire Station, Hospital). The FireSDSS plugin is addressed specifically to the Fire Station, the Fire Brigades collect the information that they need about the incident.

The plugin consists of 5 different tabs, General, Data, Analysis, Visualisation and Reporting. 
At the General tab, the scenario (Data.qgs) is loaded and the different services can be chosen through the different buttons. Each service button reveals the specific service on the map.
The Data tab is related with the input data of the scenario. The user can choose the data that wants to show to the map and can save the scenario depending on the layer that the user needs. Firstly, the computation of the shortest route for the fire brigades to the fire is illustrated in a map of the area. The fire location and the fire station appear to the map. The command center is able to add obstacles to the map and control the result of the shortest route. This can avoid crowded areas an can provide a faster route to the fire brigades. Secondly, the water sources (fire hydrants and rivers) that are located 100m from the fire are provided. The next step is the evacuation of the surrounding buildings. This process takes into consideration the spreading of the fire (smoke), the population and the type of the surrounding buildings, in order to highligt the buildings that need to be firstly evacuated.

**Analysis workflow:**
More analytic....


**Spatial analysis algorithms:**

* shortest path
* buffer
* clip

**Functions created for data analysis:**


**Other packages and functions used for data analysis (if any):**