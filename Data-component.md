![UML ](https://github.com/VagosAplas/GEO1005-Fire/blob/master/UML.png)

* When there is a emergent fire happened; police, fire brigades and ambulance are required at the fire location. The shortest route for police car, fire trucks and ambulance to the fire location needs to be calculated. 

* The area affected by smoke and fire change with the time and weather; therefore, it is significant to provide the updated affected area and buildings.

* The fire can happen either during the day time or in the night, therefore, population of people in buildings in both day and night are added as attributes.
 

Describe in specific terms the data component of the SDSS:

* type of data used: 

                     * Maps are downloaded from InaSafe and peadock.

                     * Smoke buffer and hydrants buffer as polygons.

                     * Hydrants locations as points. 

* input format: 

                * Maps are in the form of vector layer.

                * The background map downloaded from peadock is in .png format. 

                * The building type as an attribute of the 'TYPE_BUILD' layer is string.

                * The population(integer) in each building is an attribute of the 'TYPE_BUILD' layer.
                
* data (structure) requirements
* output format: QGIS layers
* functions created for data handling
* other packages and functions used for data handling (if any)