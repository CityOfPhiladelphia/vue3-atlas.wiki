* previous - [Second Search - dataFetch()](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/Second-Search-dataFetch())

At the end of dataFetch, router/index.js should have what is available for a geocode, parcels, and condos.

It will then run <b>topicDataFetch()</b> as a callback.  <b>topicDataFetch()</b> is a separate function, so that it can run independently of <b>datafetch()</b>, as the topic is changed.

Each topic (e.g. LI.vue), has a corresponding store (e.g. LIStore.js).  When <b>topicDataFetch()<b> is run (either by <b>datafetch()</b> or by clicking a topic), it runs all of the filldata functions in the corresponding store.

For any address searched, the topic data that has been fetched is kept track of in MainStore.dataSourcesLoadedArray.  If you click off a topic and then back onto it, the app will check that array, and it will not run the fillData functions for that topic again, since the topic name is in the array.

