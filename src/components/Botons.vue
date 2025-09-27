<script setup>

defineProps({
  label: {
    type: String,
    required: true,
  },
  url: {
    type: String,
    default: '#',
  },
})
</script>

<template>
  <a :href="url" class="btn">{{ label }}</a>
</template>


<style scoped>
.btn {
  padding: 0.5rem 1rem;
  background: white;
  color: rgb(110, 110, 249);
  text-decoration: none;
  border-radius: 5px;
  transition: 0.3s;
}

.btn:hover {
  background: rgb(217, 217, 255);
}
</style>
