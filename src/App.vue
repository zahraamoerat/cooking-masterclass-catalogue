<template>
  <CatalogueComp />
</template>

<script>
import CatalogueComp from './components/CatalogueComp.vue'

export default {
  name: 'App',
  components: {
    CatalogueComp
  }
}
</script>

<style>
/* Reset and base layouts for the entire page */
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
  background-color: #f8fafc;
  color: #2d3748;
}
</style>