The fire has appeared in a commercial building in the Center of Delft. The analysis methods that need to be done are related to the incident and the safety of the people. In order to achieve a fast and effective result the Command Center sends information to the different services (Police Station, Fire Station, Hospital). The FireSDSS plugin supports specifically the Fire Stations and provide the Fire Brigades with the information needed, concerning the incident.

The plugin consists of 5 different tabs, General, Data, Analysis, Report and Save.

At the **General tab**, the scenario (Scenario.qgs) is loaded and the different services can be chosen through the different buttons. Each service button reveals the specific service (Police Station, Fire Station, Hospital) on the map.

The **Data tab** is related with the input data of the scenario. The user can choose the data that he wants to have on the map. There is also a clear option, where the user can choose the layer that wants to remove from the depicted map. The user can choose one data layer at a time from the drop-down menu.

The analysis of the data, **Analysis tab**, starts with the computation of the shortest route from the Fire Station to the fire. A new layer is created and there is an option to delete it from the file. The fire location and the Fire Station appear on the map. The Command Center is able to add obstacles to the map and control the result of the shortest route. Thus, avoiding crowded areas and providing a faster route for the fire brigades. Furthermore, the position of water sources (fire hydrants) that are near the incident can be provided. Initially, the user defines a buffer zone around the fire, typically 30m. Then, the "_get water sources_" button creates a layer with the fire hydrants inside this buffer zone. Additionally, the user can delete the created layers, through the provided button, and define a new buffer if needs be. The next step of the Analysis is the simulation of the smoke during the incident and the computation of the threatened area. This process, which is a predetermined, takes into consideration the spreading of the fire (smoke) and every time, when the smoke changes,through the _update threatened area_ button the new threatened area is illustrated.

The **Report tab** provides information about the event, informing the use about  the threatened buildings and the population of the given area.

Finally, the **Save tab** allows the user to save the map as an image (.png).

***

**Spatial analysis algorithms:**

* shortest path
* buffer
* intersection