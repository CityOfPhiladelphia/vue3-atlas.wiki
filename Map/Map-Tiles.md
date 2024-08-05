Map tiles are a complicated concept, that are used to be able to load the drawn basemap or imagery at any zoom quickly.

Basically there are 24 levels of tiles for any map.  Tile size 1 shows the whole world, tile size 2 shows 1/4 of the world, size 3 shows 1/16, size 4 1/64... on and on exponentially.

Tile size (or zoom level) 10 fits all of philadelphia into a map.  We have Atlas set up to load on zoom level 12, so you can see Center City and the surrounding neighborhoods on load.

After you search an address it centers on the address and zooms into 17.  At that zoom it would take 4 to the 17th power (17,179,869,184 or +17 billion) tiles to cover the earth.  Fortunately, when you make the map tiles for Philadelphia, it only makes the ones necessary to fill out the city.  But at zoom level 24, you're zoomed into closer than room level, and it still takes millions of tiles to cover all of Philadelphia.  I think all Tile Layers in the City of Philadelphia only are tiled up to zoom 22.  We max Atlas out at zoom 22.

