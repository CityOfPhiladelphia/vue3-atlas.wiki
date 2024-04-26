This project is a remake of atlas.phila.gov using [Vue 3](https://vuejs.org/guide/introduction.html).  Most of the vue files are written using the Vue3 Composition API.

A demo of the app can be seen at [https://ajrothwell.github.io/vue3-atlas2/#/](https://ajrothwell.github.io/vue3-atlas2/#/).

It uses [Vue Router 4](https://router.vuejs.org/), and as noted on the [Router](https://github.com/ajrothwell/vue3-atlas2/wiki/Router) page, we are attempting to make nearly all actions make changes to the route, and then all changes to the app follow the route change (except for changes such as showing imagery or opening cyclomedia, which are not reflected in the route).

It uses [Pinia](https://pinia.vuejs.org/) for creating multiple [Stores](https://github.com/ajrothwell/vue3-atlas2/wiki/Stores).

Here is the page for the [App Structure](https://github.com/ajrothwell/vue3-atlas2/wiki/AppStructure)


