The fire has appeared in a commercial building in the Center of Delft. The analysis methods that need to be done are related to the incident and the safety of the people. In order to achieve a fast and effective result the Command Center sends information to the different services (Police Station, Fire Station, Hospital). The FireSDSS plugin supports specifically the Fire Stations and provide the Fire Brigades with the information needed, concerning the incident.

The plugin consists of 5 different tabs, General, Data, Analysis, Visualisation and Save.

At the General tab, the scenario (Scenario.qgs) is loaded and the different services can be chosen through the different buttons. Each service button reveals the specific service (Police Station, Fire Station, Hospital) on the map.

The Data tab is related with the input data of the scenario. The user can choose the data that he wants to have on the map. There is also a clear option, where the user can choose the layer that wants to remove from the depicted map. The user can choose one data layer at a time from the drop-down menu.

Moreover, the Analysis of the data begins with the computation of the shortest route from the Fire Station to the fire. A new layer is created and there is an option to delete it from the file. The fire location and the Fire Station appear on the map. The Command Center is able to add obstacles to the map and control the result of the shortest route. This can avoid crowded areas and can provide a faster route for the fire brigades. Furthermore, the water sources (fire hydrants) that are around the incident can be provided. Firstly, the user defines a buffer from the fire, around 20m. Then, the get water sources button can show the selected fire hydrants that are close to the fire. There is also an option to delete the specific layer. The next step of the Analysis tab is the illustration of the smoke during the incident and the computation of the threatened area. This process takes into consideration the spreading of the fire (smoke). Each time the smoke changes, the update button of the threatened area provides the illustration of the intersection of the related buildings.

The Visualisation tab computes the information of the event taking into consideration the buildings and the population of the given area.

Finally, the Save tab gives the oportunity to the user to save the map as an image (.png).

**Spatial analysis algorithms:**

* shortest path
* buffer
* intersection
