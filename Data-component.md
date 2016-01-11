# Data Model:

![UML ](https://github.com/VagosAplas/GEO1005-Fire/blob/master/UML.png)

## Introduction

This Qgis plugin is utilized When there is an emergent fire incident; the command centre is required to inform the fire brigades on the shortest route to the fire incident. Also, the threatened buildings and the available hydrants must be provided. The data required are:

### Data Input:

Shapefiles

The data required are:

* Building, polygons
* Road, polylines
* Pedestrian routes, polylines
* River, polylines
* Fire hydrants, points
* Fire station, polygon
* Fire event, polygon
* Smoke, polygons
* Obstacles, polygons

All data must be inputed as shapefiles (*.shp) of the type mentrioned.

Other data:

* Buildings land use, 'TYPE_BUILD' layer, building type (string)
* Residents,'TYPE_BUILD' layer, population (integer)

### Data Output:

The outputs are:

Layers:

* Shortest route, polyline
* Threatened area, polygons
* Available hydrants, points
* Water buffer, polygon

Other output:

The map can be saved as image.

* Image (*.png) 

## Functions created for data handling

* Shortest path
* Buffer
* Intersection