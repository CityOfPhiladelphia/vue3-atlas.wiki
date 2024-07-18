The main thing that atlas.phila.gov handles that no other city app does, is finding property information while reconciling all of the complications that result from the fact that some info is tied to a address' PWD parcel, and some is tied to it's (potentially many) DOR parcels.

This is a basic explanation of the flow logic that exists in the router/index.js functions.

There are 2 ways to search an address in atlas.phila.gov:
1. using the address search bar over the map
2. clicking on a parcel on the map

### Using the address search bar



