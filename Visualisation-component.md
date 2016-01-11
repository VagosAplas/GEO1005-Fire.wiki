# Fire in Delft

## Scenario Interface

The Fire SDSS interface consists of the main map and the plugin User Interface (UI). 

### Main Map
The main map is loaded once the scenario is loaded. The layers that are active can be selected through the UI. The main map contains the city centre of Delft, the land use for every building, the Fire Station, and the Fire Event. Through the UI the shortest route (including obstacles) between fire station and the fire event can be calculated. Moreover, it is possible to calculate the available water resources (hydrants) around a user defined area of the event. Finally, the smoke of the fire event is visible through the time manager and by using the _update threatened area_ button it is possible to calcuate the threatend buildings. 

The available layers and the colors used are: 
* Event, Bright Red, to locate easily the fire event.
* Smoke, semi-trasparent gray overlaping polygons. Only one polygon is visible each time thought the use of time manager,         to simulate the development of the smoke.  
* Obstacles, black polygons
* Hydrants, semi-transparent red hydrants
* Available Hydrants, red hydrants (bigger than hydrants)
* River, blue polylines
* Roads, blue-gray polylines
* Pedestrian paths, pale gray polylines (thinner than roads)
* Buildings
   * Church, pale brown polygons
   * Commercial, pink polygons
   * School-University, purple polygons
   * Residential, pale brown-gray polygons
   * Police, dark blue polygons 
   * Hospital, green polygons
   * Fire Station, dark red polygons

***


## User Interface
In the **General Tab**, after the scenario is loaded, the user can select one of the three services (polices, fire brigades, medics) and display the position of each one of them in the map. In the **Data Tab**, the user can select which layers to display. Through the **Analysis Tab**, the user can select to visualize the Shortest Route, the Available Hydrans, the Smoke (through the time manager) and the Threatend Area. In the **Reporting Tab**, information about the Affected Buildings and the Affected Population, the Threatened Buildings and the Threatened Population (during day and night) is visible. Finally, the start and the end of the fire event is available. 