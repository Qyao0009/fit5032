<script setup>
import Form from "../../fit5032-week3/src/components/Form.vue"
</script>

<!-- App.vue -->
<template>
  <div id="app">
    <Form />
  </div>
</template>


<style scoped>
header {
  line-height: 1.5;
}




.logo {
  display: block;
  margin: 0 auto 2rem;
}

@media (min-width: 1024px) {
  header {
    display: flex;
    place-items: center;
    padding-right: calc(var(--section-gap) / 2);
  }

  .logo {
    margin: 0 2rem 0 0;
  }

  header .wrapper {
    display: flex;
    place-items: flex-start;
    flex-wrap: wrap;
  }
}
</style>