The main thing that atlas.phila.gov handles that no other city app does, is finding property information while reconciling all of the complications that result from the fact that some info is tied to a address' PWD parcel, and some is tied to it's (potentially many) DOR parcels.

The data for the following topics is tied to the address' PWD parcel, and the default PWD basemap shows when these topics are open:
* Property Assessments
* Licenses & Inspections
* Voting
* Nearby Activity

The data for the following topics is tied to the address' DOR parcel, and the DOR basemap shows when these topics are open:
* Deeds
* Zoning

This section is a basic explanation of the flow logic that exists in the router/index.js functions:

* [Geocode vs Parcel Data](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/GeocodeVsParcel)
* [Initial Search](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/InitialSearch)
* [Second Search - datafetch()](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/SecondSearch-datafetch)
* [Topic Data Search](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/TopicDataSearch)
