This project is a remake of the 2017 atlas.phila.gov using [Vue 3](https://vuejs.org/guide/introduction.html).  Most of the vue files are written using the Vue3 Composition API.

<img src="https://vue3-app-images.s3.amazonaws.com/vue3-atlas/atlas_intro.png" alt="atlas-intro" width="650"/>

A demo of the app can be seen at [https://d1dycpzd1ntl2z.cloudfront.net/](https://d1dycpzd1ntl2z.cloudfront.net/)

# Main App Info

### Environmental Variables

Click here to see what is needed in [env.local](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/Environmental-Variables)

### App Structure

The 2 panels (Topic and Map) of the [App Structure](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/App-Structure) are described here

### App Style

The app's [style](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/Style) contains a few ideosyncracies that should be noted.

### Main data-fetching explanation

The [main data-fetching explanation](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/Main-data-fetching-explanation), mostly done in router/index.js, of atlas.phila.gov

### Databridge

All of the data that atlas shows is official City of Philadelphia data, maintained in the CityGeo database [Databridge](https://phila.city/display/citygeo/DataBridge).

### Carto and ArcGIS Online data sources

While Databridge is the central source of truth, these datasets are daily pushed to [Carto](https://cityofphiladelphia.carto.com/login) or [ArcGIS Online](https://www.arcgis.com/index.html), where they can be accessed through APIs.  The APIs for those 2 services are different.  A [description of the Carto API is here](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/Carto).  A [description of the ArcGIS Online API is here](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/ArcGIS-Online-Data).

# The Map

## Maplibre GL JS in General

### Slippy maps in General

A quick explanation of [how slippy maps work](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/Slippy-Maps).

### Maplibre GL JS

The map is created using [Maplibre](https://maplibre.org/), specifically the [Maplibre GL JS API](https://maplibre.org/maplibre-gl-js/docs/).  A short description of how it works is [here](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/Maplibre-GL-JS). 

### Map Tiling in General

A quick explanation of [how map tiles work](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/Map-Tiles).

### Map Styling in General

A quick explanation of [how Maplibre styles work](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/Map-Styles), using the styling rules documented in the [Maplibre GL JS Style Specification](https://maplibre.org/maplibre-gl-js/docs/style-spec/).

## Geometric Calculations

You can use [Turf.js](https://turfjs.org/) or an [ArcGIS Online GeometryServer](https://citygeo-geocoder-pub.databridge.phila.gov/arcgis/rest/services/Utilities/Geometry/GeometryServer) for basic geometry functions.  You can use the npm package [proj4](https://www.npmjs.com/package/proj4) to transform point coordinates from one coordinate system to another.

### Turf.js

A simple way to do some kind of geometry calculation in your js is to use [Turf.js](https://turfjs.org/).  A quick explanation of [how we use Turf.js](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/Turf.js).

### ArcGIS Online GeometryServer

Another way to do some kind of geometry calculation in your js is to use an [ArcGIS Online GeometryServer](https://citygeo-geocoder-pub.databridge.phila.gov/arcgis/rest/services/Utilities/Geometry/GeometryServer).  A quick explanation of [how we use an ArcGIS Online GeometryServer](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/ArcGIS-Online-GeometryServer).

### proj4

A simple explanation of [how we use proj4](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/proj4).

## Examples from our map use

### Map.vue

[Map.vue](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/Map.vue) - the longest and most complicated file of the app - is described here.

### Atlas Style and Imagery in the $config File

There is a [config.js](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/$config) file which is imported as $config whenever needed, for containing the map styling described above.

### ArcGIS Online Tiled Layers

Many of the imagery layers added to the Maplibre GL JS map are stored in [ArcGIS Online](https://www.arcgis.com/index.html).  A description of how we made that work is [here](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/ArcGIS-Online-Tiles).

### GeoServer Tiled Layers

CityGeo did an experiment with using [GeoServer](https://geoserver.org/) for the Zoning map tiles, and it worked better than using [ArcGIS Online](https://www.arcgis.com/index.html), so some of the other tiled layers may be moved to GeoServer.  A description of [the small code change is here](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/GeoServer).

# Other Panels in the Map

### Cyclomedia

[Cyclomedia](https://www.cyclomedia.com/us) is the company that provides street view imagery.  An explanation of [how we use their api is here](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/Cyclomedia).

### Eagleview (formerly Pictometry)

[Eagleview](https://www.eagleview.com/) is the new name (formerly Pictometry) of the company that provides oblique aerial imagery.  An explanation of [how we use their api is here](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/Eagleview).

# Testing

[Automated tests](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/Automated-Tests) run when a PR is merged into the main branch

# Deployment

The app [deploys](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/deployment) to both atlas.phila.gov and cityatlas.phila.gov.

# Vue info

### Vue Router

It uses [Vue Router 4](https://router.vuejs.org/).  Most of the logic in the app is in "router/index.js."  As noted on the [Router](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/Router) page, we are attempting to make nearly all actions make changes to the route, and then all changes to the app follow the route change (except for changes such as showing imagery or opening cyclomedia, which are not reflected in the route).

### Pinia

It uses [Pinia](https://pinia.vuejs.org/) for creating multiple [Stores](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/Stores).



