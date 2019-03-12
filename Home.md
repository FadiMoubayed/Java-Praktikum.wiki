## User stories
* The user wishes to navigate from A to B by typing adresses using a Command Line Interface (ie ./navigate Gievenbeck Sentrup)
  * Bonus: GUI for start and endpoint
* The user is shown the way in textmode
  * Bonus: show way on map
* The user wishes to see the distance between two points within the route

## Stuff used
* [Graphhopper API](https://graphhopper.com/api/1/docs/#routing-api)
  * turn city names into coordinates using [Geocoding API](https://graphhopper.com/api/1/docs/geocoding/)
  * use received coordinates to request a route using [Routing API](https://graphhopper.com/api/1/docs/routing/)

## Problems and questions
