<script setup lang="ts">
import { useRouter } from 'vue-router';
import StarsBackground from './components/ui/StarsBackground.vue';

const route = useRouter()

</script>

<template>
    <StarsBackground />
    <router-view/>
</template>

<style scoped>

</style>