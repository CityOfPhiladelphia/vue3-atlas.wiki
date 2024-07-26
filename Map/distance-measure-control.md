the distance measure control is [added in the template with a ref](https://vuejs.org/guide/essentials/template-refs.html), so that functions within the component can be called from this file

    const distanceMeasureControlRef = ref(null)
    const drawCreate = (e) => {
      distanceMeasureControlRef.value.getDrawDistances(e);
    }

