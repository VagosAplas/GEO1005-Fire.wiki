## Data Model:

![UML ](https://github.com/VagosAplas/GEO1005-Fire/blob/master/UML.png)

* When there is an emergent fire incident; police, fire brigades and medical care are required at the fire location. The shortest route for police car, fire truck and ambulance to the fire location needs to be calculated. 

* The area that is affected by smoke and fire change due to the time and weather; therefore, it is significant to provide the updated affected area and buildings.

* The fire can happen either during the day time or in the night, therefore, population of people in buildings in both day and night are added as attributes.
 

**Describe in specific terms the data component of the SDSS:**

* type of data used: 

                * Data of river, street and building type from InaSafe and PDOK.

                * Fire hydrants locations as points.

                * Smoke buffer as polygons.

* input format: 

                * Maps are in the form of vector layers.

                * The background map downloaded from PDOK (.png format). 

                * The building type as an attribute of the 'TYPE_BUILD' layer (string).

                * The population (integer) in each building is an attribute of the 'TYPE_BUILD' layer.
                
* data (structure) requirements
* output format: QGIS layers
* functions created for data handling
* other packages and functions used for data handling (if any)