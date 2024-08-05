[Eagleview](https://www.eagleview.com/) is the new name (formerly Pictometry) of the company that provides oblique aerial imagery (imagery that is not straight down, you can see the sides of the buildings).

Contacts we have with them:

    Blake Senft - Blake.Senft@eagleview.com

We used part of their [Quick Start Guide](https://embedded-explorer.eagleview.com/static/docs/) and [Embedded Explorer API](https://embedded-explorer.eagleview.com/static/docs/module-Embedded-Explorer-API.html).

There are only 2 places in the code that Eagleview is addressed:

<img src="https://vue3-app-images.s3.amazonaws.com/vue3-atlas/Eagleview2.drawio.png" alt="atlas-intro" width="650"/>

### Initialization

An axios.post based on the [Quick Start Guide](https://embedded-explorer.eagleview.com/static/docs/) is run in EagleviewPanel.vue's onMounted.

### Pictometry

Their old [pictometry.pol documentation](https://pol.pictometry.com/ipa/v1/docs/index.html#) is not used in vue3-atlas, but that link should be kept around a while until all apps that used it are replaced.