To run geo processes like Buffer in the browser, you can use an AGO GeometryServer.  A City of Philadelphia one is [here](https://citygeo-geocoder-pub.databridge.phila.gov/arcgis/rest/services/Utilities/Geometry/GeometryServer)

This is used to create a buffer in the MapStore.js function fillBufferForAddress().

This is called by fillNearbyVacantIndicatorPoints() in NearbyActivityStore.js, because the AGO FeatureServer [Vacant_Indicator_Points](https://services.arcgis.com/fLeGjb7u4uXqeF9q/arcgis/rest/services/Vacant_Indicators_Points/FeatureServer) that is used, uses the projected coordinate system 3857.

If the Vacant Indicator Points had [ lng, lat ] info, we could use Turf.js buffer, as we do for all of the other datasets in Carto.  But we need the buffer to use projected coordinates also, so we use the GeometryServer and set the bufferSR to 3857.

