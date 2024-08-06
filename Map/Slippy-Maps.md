When [Google Maps](https://developers.google.com/maps/documentation/javascript/overview) first came out these kinds of maps used to be called "slippy maps" because you can just click anywhere and drag the map around, and it will continuously make network calls and load more [tiles of the map](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/Map-Tiles) that were previously offscreen as you drag them on.  The same is true as you zoom in and out - it has cached tiles that fill out the map area with different detail at different zoom levels, and as you zoom it makes network calls bringing back tiles for the new zoom level.  It does all of this automatically based on it's source code.

In the 2 screenshots below, you can see that 2 separate network calls were made, to bring back 2 tiles of the map that are showing seamlessly in the app's map:

<img src="https://vue3-app-images.s3.amazonaws.com/vue3-atlas/map_tiles_01.png" alt="atlas-intro" width="350"/>
<img src="https://vue3-app-images.s3.amazonaws.com/vue3-atlas/map_tiles_02.png" alt="atlas-intro" width="350"/>

The main open source version of a slippy map that caught on and everyone used was [Leaflet](https://leafletjs.com/).  It is still developed, but new versions come out slowly.

Then [Mapbox GL JS](https://www.mapbox.com/mapbox-gljs) came out and got popular and was originally open source.  Eventually it stopped adding open source updates.  People took the final open source version of Mapbox GL JS and kept developing it and releasing new versions, and that open source offshoot is [Maplibre GJ JS](https://maplibre.org/).