App.vue contains a template that holds the TopicPanel.vue and MapPanel.vue.

<img src="https://vue3-app-images.s3.amazonaws.com/vue3-atlas/AppStructure.drawio.png" alt="app-structure" width="650"/>

### Topic Panel

Inside the TopicPanel.vue template, the component '@/components/Topic.vue' is used to create the expandable bar for each topic.

The Topic Panel contains the same set of topics as the original Atlas.

The content of each topic is an individual component, stored in '@/components/topics/', such as '@/components/topics/Property.vue'.

### Map Panel

Inside the MapPanel.vue template, there is just the '@/components/Map.vue'

The [Map.vue](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/Map.vue) component, the most complicated part of the app, holds a lot of code for disparate functionality of the map.