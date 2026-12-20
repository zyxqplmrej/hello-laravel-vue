<script setup>
import { ref, onMounted } from 'vue';

const message = ref('Loading...');
const error = ref('');

onMounted(async () => {
    try {
        const response = await fetch('/api/hello');
        if (!response.ok) {
            throw new Error(`HTTP ${response.status}`);
        }
        const data = await response.json();
        message.value = data.message;
    } catch (err) {
        error.value = 'Failed to load data from Laravel API.';
        console.error(err);
    }
});
</script>

<template>
    <main style="font-family: system-ui, sans-serif; max-width: 600px; margin: 4rem auto; padding: 2rem; text-align: center;">
        <h1>{{ error || message }}</h1>
        <p v-if="!error">Loaded from Laravel via <code>/api/hello</code></p>
    </main>
</template>