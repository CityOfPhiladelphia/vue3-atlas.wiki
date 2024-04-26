The app uses [Vue Router 4](https://router.vuejs.org/).

We are attempting to make nearly all actions make changes to the route, and then all changes to the app follow the route change (except for changes such as showing imagery or opening cyclomedia, which are not reflected in the route).

There are 3 ways to change the route:
1. Search an address or OPA number using the address search bar on the map
2. Click on the map where there is a PWD or DOR parcel
3. Change the topic

There is only 1 change from how the original Atlas routed: while in the Nearby Activity topic, the selected activity is added to the route.  This was requested for the original Atlas, but was impossible to implement.