* previous - [Initial Search](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/InitialSearch)

After the initial search, the app will have data in only 1 of the following:

1. GeocodeStore.aisData (if the address search bar was used)
2. ParcelsStore.pwd and/or ParcelsStore.dor (if the map was clicked)

It now uses the function <b>datafetch()</b> to get the OTHER data: if it has a geocode, it needs the parcels/if it has the parcels, it needs a geocode.

This is complicated by 2 main things:
1. All of the parcel issues discussed in [Initial Search](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/InitialSearch) - there may be many DOR parcels, there may not be a PWD parcel or any DOR parcels that correspond to the geocoded address...
2. There may be condos at the geocoded address or at the parcels found.



* next [Topic Data Search](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/TopicDataSearch)

