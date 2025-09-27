<script setup>
import Botons from './Botons.vue';
</script>

<template>
  <section class="welcome">
    <div class="details">
      <h1>Bienvenido a nuestra Landing Page</h1>
      <p>Ejemplo de reutilizacion de componentes con HTML, CSS y un poquito de JS</p>
      <Botons label="¡Conoce mas!" />
    </div>
  </section>
</template>

<style scoped>
.welcome {
  display: flex;
  position: relative;
  background-color: rgb(23, 148, 211);
  padding: 2rem;
  color: #fff;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}
h1{
    font-size: 2.5rem;
    text-align: center;
}
p{
    font-size: 1.2rem;
    text-align: center;
    
}
.details {
    flex: 1;
    padding: 3rem;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 10px;
}
.btn {
    padding: 0.7rem 1.5rem;
    border-radius: 6px;
    border: none;
    cursor: pointer;
    justify-content: center;
    margin-top: 1rem;
}
</style>
