We use [Pinia](https://pinia.vuejs.org/) for the stores.

The stores are:

* AddressStore.js - holds the AIS data that does not include units that corresponds to the address search or map click
* CondosStore.js - holds AIS data that does include units
* DorStore.js - holds all the data for the Deeds topic
* LiStore.js - holds all the data for the L&I topic
* MainStore.js - holds variables used for data collection that are not suitable for other stores
* MapStore.js - holds the maplibre-gl map object and other map variables
* NearbyActivityStore.js - holds all the data for the Nearby Activity topic
* OpaStore.js - holds all the data for the Property topic
* ParcelsStore.js - holds the PWD and DOR parcels that correspond to the address search or map click

### AddressStore.js

### ParcelsStore.js

### Topic Store Files

Each of the store files that correspond with a topic contain empty objects in the state for each data source used by that topic, and an action for filling that object.

For instance, LiStore.js contains 'liInspections: {}' in the state, and 'fillLiInspections()' in the actions.

Often the contents of the action are copied directly over from the corresponding data source file of the original atlas.phila.gov.

These functions are eventually called from within 'TopicDataFetch()' of '@/router/index.js', after an address has been searched, the map clicked, or the topic changed.


