The Maplibre GL JS map is the map component on the app.  When [Google Maps](https://developers.google.com/maps/documentation/javascript/overview) first came out these kinds of maps used to be called "slippy maps" because you can just click anywhere and drag the map around, and it will continuously make network calls and load more [tiles of the map](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/Map-Tiles) that were previously offscreen as you drag them on.  The same is true as you zoom in and out - it has cached tiles that fill out the map area with different detail at different zoom levels, and as you zoom it makes network calls bringing back tiles for the new zoom level.  It does all of this automatically based on it's source code.

In the 2 screenshots below, you can see that 2 separate network calls were made, to bring back 2 tiles of the map that are showing seamlessly in the app's map:

<img src="https://vue3-app-images.s3.amazonaws.com/vue3-atlas/map_tiles_01.png" alt="atlas-intro" width="350"/>
<img src="https://vue3-app-images.s3.amazonaws.com/vue3-atlas/map_tiles_02.png" alt="atlas-intro" width="350"/>

The main open source version of a slippy map that caught on and everyone used was [Leaflet](https://leafletjs.com/).  It is still developed, but new versions come out slowly.

Then [Mapbox GL JS](https://www.mapbox.com/mapbox-gljs) came out and got popular and was originally open source.  Eventually it stopped adding open source updates.  People took the final open source version of Mapbox GL JS and kept developing it and releasing new versions, and that open source offshoot is [Maplibre GJ JS](https://maplibre.org/).

The [Maplibre GL JS API documentation](https://maplibre.org/maplibre-gl-js/docs/API/) and the [examples](https://maplibre.org/maplibre-gl-js/docs/examples/) are very helpful for writing the js to create and add to the map.  And because the codebase is so close to Mapbox, often if you are debugging something, someone's issue and peoples' suggestions with Mapbox in Github or Stack Overflow can be useful to read.

This api is for the map function. You use this API to do things like:
* initialize a map component at a certain [lng, lat] center and a certain zoom level with a certain style
* add markers, icons, circles, and polygons to the map
* use map events to do callbacks such as add popups or move the map around
* watch the map's properties like zoom level, and then add or remove features based on the property.

The map style is determined by the [map tiles used](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/Map-Tiles) and how they are added to [the project's $config](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/$config) which contains [Maplibre styles](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/Map-Styles).

Here is how to [initialize a maplibre map](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/Create-the-maplibre-map).