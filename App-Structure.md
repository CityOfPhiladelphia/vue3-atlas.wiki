App.vue contains a template that holds the TopicPanel.vue and MapPanel.vue.

<img src="<img src=https://vue3-app-images.s3.amazonaws.com/vue3-atlas/atlas_intro.png" alt="atlas-intro" width="350"/>" alt="atlas-intro" width="650"/>

### Topic Panel

Inside the TopicPanel.vue template, the component '@/components/Topic.vue' is used for each topic.

The Topic Panel contains the same set of topics as the original Atlas, however each is now a component, in '@/components/topics/'.

### Map Panel

Inside the MapPanel.vue template, there is just the '@/components/Map.vue'

The [Map.vue](https://github.com/CityOfPhiladelphia/vue3-atlas/wiki/Map.vue) component holds much of the code.