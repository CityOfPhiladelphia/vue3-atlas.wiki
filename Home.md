Welcome to the vue3-atlas2 wiki!

This project is a remake of atlas.phila.gov using Vue 3.  Most of the .vue files are written using the Vue3 Composition API.

It uses [Vue Router 4](https://router.vuejs.org/), and we are attempting to make nearly all actions make changes to the route, and then all changes to the app follow the route change (except for changes such as showing imagery or opening cyclomedia, which are not reflected in the route).

App.vue contains a template that holds the TopicPanel.vue and MapPanel.vue.

It uses [Pinia](https://pinia.vuejs.org/) for creating multiple [stores](https://github.com/ajrothwell/vue3-atlas2/wiki/Stores).


