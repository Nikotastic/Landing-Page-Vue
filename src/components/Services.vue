<script setup>
import SectionImages from './SectionImages.vue';
    defineProps({
        title: {
            type: String,
            required: true,
        },
    })
</script>

<template>
    <section class="services">
        <h2>{{ title }}</h2>
        <SectionImages />
    </section>
</template>

<style scoped>

</style>
