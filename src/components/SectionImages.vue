<script setup>
import ImagenMain from './ImagenMain.vue';
</script>

<template>
    <section class="cards">
        <ImagenMain title="Componente Card" parrafo="Este es un ejemplo de tarjeta reutilizable" />
        <ImagenMain title="Componente Card" parrafo="Este es un ejemplo de tarjeta reutilizable" />
        <ImagenMain title="Componente Card" parrafo="Este es un ejemplo de tarjeta reutilizable" />
    </section>
</template>
   
<style scoped>
    .cards {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
        gap: 1.5rem;
        padding: 2rem;
        background: #f5f7fb;
    }
    
    
</style>
