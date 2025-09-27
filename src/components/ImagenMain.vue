<script setup>
import image from '@/assets/img/image.png';

defineProps({
  title: {
    type: String,
    required: true,
  },
  parrafo: {
    type: String,
    required: true,
  },
});
</script>

<template>
  <article class="card">
    <img :src="image" alt="Imagen principal" class="card-img" />
    <h2>{{ title }}</h2>
    <p>{{ parrafo }}</p>
  </article>
</template>

<style scoped>
.card {
  background: white;
  border-radius: 12px;
  height: 300px;
  padding: 1.5rem;
  text-align: center;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s;
}
.card:hover {
  transform: translateY(-5px);
}
.card-img {
  width: 200px;
  height: 200px;
  object-fit: cover;
  margin: 0 auto 1rem auto;
  border-radius: 50%;
}
h2{
    font-size: 1.5rem;
    font-weight: bold;
    margin-bottom: 1rem;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}
p{
    font-size: 1rem;
    color: #666;
    margin-bottom: 1rem;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}
</style>
