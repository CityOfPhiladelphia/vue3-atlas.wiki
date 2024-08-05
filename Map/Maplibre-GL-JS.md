The Maplibre GL JS map is the map component on the app.  When [Google Maps](https://developers.google.com/maps/documentation/javascript/overview) first came out these kinds of maps used to be called "slippy maps" because you can just click anywhere and drag the map around, and it will continuously make Network calls and load more [tiles of the map](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/Map-Tiles) that were previously offscreen as you drag them on.  The same is true as you zoom in and out - it has cached tiles that fill out the map area with different detail at different zoom levels, and as you zoom it makes Network calls bringing back tiles for the new zoom level.

The main open source version of a slippy map that caught on and everyone used was [Leaflet](https://leafletjs.com/).  It is still developed, but new versions come out slowly.

[Mapbox GL JS](https://www.mapbox.com/mapbox-gljs) came out and was originally open source.  Eventually it stopped adding open source updates.  People took the final open source version of Mapbox GL JS and kept developing it and releasing new versions, and that open source offshoot is [Maplibre GJ JS](https://maplibre.org/).

The [Maplibre GL JS API documentation](https://maplibre.org/maplibre-gl-js/docs/API/) and the [examples](https://maplibre.org/maplibre-gl-js/docs/examples/) are very helpful for writing the js to create and add to the map.  And because the codebase is so close to Mapbox, often if you are debugging something, someone's issue and peoples' suggestions with Mapbox in Github or Stack Overflow can be useful to read.

This api is for the map function.  The map appearance is determined by the [map tiles used](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/Map-Tiles) and how they are added to [the project's $config](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/$config).

You use this API to initialize a map component, to add markers, icons, circles, and polygons to the map, and to use map events to do callbacks such as add popups or move the map around.  You can watch the map's zoom level and add or remove features based on the zoom.

Here is how to [create the maplibre map](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/Create-the-maplibre-map).