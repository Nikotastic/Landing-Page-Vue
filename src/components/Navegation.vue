<script setup>
import Botons from './Botons.vue';
</script>

<template>
  <nav class="nav">
    <h1 class="logo">MiLanding</h1>
    <ul class="menu">
      <li><Botons label="Inicio" /></li>
      <li><Botons label="Servicios" /></li>
      <li><Botons label="Contacto" /></li>
    </ul>
  </nav>
</template>

<style scoped>
nav {
  display: flex;
  justify-content: space-between; 
  align-items: center;
  background-color: rgb(89, 89, 250);
  padding: 2rem;
  color: #fff;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.logo {
  font-size: 1.5rem;
  font-weight: bold;
}

.menu {
  display: flex;
  gap: 1rem; 
  padding: 0;
  margin: 0;
}

li {
  list-style: none;
}
</style>
