Router

The app uses [Vue Router 4](https://router.vuejs.org/).

We are attempting to make nearly all actions make changes to the route, and then all changes to the app follow the route change (except for changes such as showing imagery or opening cyclomedia, which are not reflected in the route).