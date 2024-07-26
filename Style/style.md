The main styling of the app is [phila-ui-3](https://github.com/CityOfPhiladelphia/phila-ui-3)

Because phila-ui-3 uses [Bulma](https://bulma.io/documentation/), [Bulma's spacing helpers](https://bulma.io/documentation/helpers/spacing-helpers/) are used throughout the css of the app.

For tables, [vue-good-table-next](https://borisflesch.github.io/vue-good-table-next/) is used.

For pagination of tables, the [basic vue-good-table-next pagination](https://borisflesch.github.io/vue-good-table-next/guide/configuration/pagination-options.html) could not be used, because I wanted to have the "next" and "prev" buttons have no text (to save space), and there was no way to hide the text and have it pass the WAVE inspector.

So I copied the [pagination files of vue-good-table-next](https://github.com/borisflesch/vue-good-table-next/tree/master/src/components/pagination) into '@/components/pagination/' and gave the buttons titles so that they could be read by screen readers.

There are also files used for styling in [the util folder](https://github.com/borisflesch/vue-good-table-next/tree/master/src/components/the-util-folder):
* is-mac.js
* is-mobile-device.js