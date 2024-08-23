To run geo processes like Buffer in the browser, you can use an AGO GeometryServer.  A City of Philadelphia one is [here](https://citygeo-geocoder-pub.databridge.phila.gov/arcgis/rest/services/Utilities/Geometry/GeometryServer)

This is no longer used in this project.

It was called by fillNearbyVacantIndicatorPoints() in NearbyActivityStore.js, because the AGO FeatureServer [Vacant_Indicator_Points](https://services.arcgis.com/fLeGjb7u4uXqeF9q/arcgis/rest/services/Vacant_Indicators_Points/FeatureServer) uses the projected coordinate system 3857.  This was not actually necessary, and we switched to using [Turf.js](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/Turf.js).


