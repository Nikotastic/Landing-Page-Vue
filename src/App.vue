<script setup>
import Welcome from './components/Welcome.vue';
import Navegation from './components/Navegation.vue';
import SectionImages from './components/SectionImages.vue';
import Services from './components/Services.vue';
</script>

<template>
  <nav>
    <Navegation />
  </nav>
  <section>
    <Welcome />
  </section>
  <section>
    <SectionImages />
  </section>
  <section>
    <Services title="Nuestros Servicios" />
  </section>
</template>

<style scoped>

</style>
