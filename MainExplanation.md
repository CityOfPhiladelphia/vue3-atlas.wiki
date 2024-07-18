The main thing that atlas.phila.gov handles that no other city app does, is finding property information while reconciling all of the complications that result from the fact that some info is tied to a address' PWD parcel, and some is tied to it's (potentially many) DOR parcels.

The information in the Property Assessments, Licenses & Inspections, Voting, and Nearby Activity topics are tied to the address' PWD parcel. The default PWD basemap shows when those topics are open.

The information in the Deeds topic and in the Zoning topic is information that is tied to the address' DOR parcel. The DOR basemap shows when those topics are open.

This is a basic explanation of the flow logic that exists in the router/index.js functions.

There are 2 ways to search an address in atlas.phila.gov:
1. using the address search bar over the map
2. clicking on a parcel on the map

### The initial search

#### Using the address search bar

The app attempts to geocode the search input using the city's Address Info Service (AIS), by running the GeocodeStore's fillAisData(), and stores the result as GeocodeStore.aisData

#### Clicking on the map

The app knows whether the PWD or DOR basemap is showing (which is based on which topic is open).  The app uses the longitude and latitude of the map click to check whether a parcel that matches the parcel-type of the basemap was clicked on.

If you click in the street, neither parcel dataset will have data for that [lng, lat], and the app will do nothing.

If the PWD basemap is showing, and there is a PWD parcel at the clicked [lng, lat], it will store that PWD parcel info as ParcelsStore.pwd. Then, if a DOR parcel is found at that [lng, lat], it will store that parcel info as ParcelsStore.dor.  If there is NO PWD parcel, however, it won't even check for a DOR parcel, it will consider the click is like clicking in the street, and nothing will happen.

The same thing is true in the opposite way:

If the DOR basemap is showing, and there is a DOR parcel (or multiple DOR parcels) at the clicked [lng, lat], it will store those DOR parcels' info as ParcelsStore.dor. Then, if a PWD parcel is found at that [lng, lat], it will store that parcel info as ParcelsStore.pwd.  If there is NO DOR parcel, however, it won't even check for a PWD parcel, it will consider the click is like clicking in the street, and nothing will happen.

