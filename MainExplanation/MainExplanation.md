The main thing that atlas.phila.gov handles that no other city app does, is finding property information while reconciling all of the complications that result from the fact that some info is tied to a address' PWD parcel, and some is tied to it's (potentially many) DOR parcels.

The information in the Property Assessments, Licenses & Inspections, Voting, and Nearby Activity topics are tied to the address' PWD parcel. The default PWD basemap shows when those topics are open.

The information in the Deeds topic and in the Zoning topic is information that is tied to the address' DOR parcel. The DOR basemap shows when those topics are open.

This is a basic explanation of the flow logic that exists in the router/index.js functions.

* [Geocode vs Parcel Data](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/GeocodeVsParcel)
* [Initial Search](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/InitialSearch)
* [Second Search - datafetch()](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/SecondSearch-datafetch)
* [Topic Data Search](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/TopicDataSearch)
