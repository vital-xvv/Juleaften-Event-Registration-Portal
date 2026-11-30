<script setup>
    defineProps({
        text: {
            type: String,
            required: true,
        },
    })
</script>

<template>
    <p class="info-note" role="note">{{ text }}</p>
</template>

<style scoped>
.info-note {
    margin: 0;
    padding: 0.85rem 1rem;
    border-left: 3px solid #e5b454;
    border-radius: 0.25rem 0.65rem 0.65rem 0.25rem;
    background-color: #fff4d8;
    color: #5d4a20;
    font-family: 'Montserrat', sans-serif;
    font-size: 0.9rem;
    font-weight: 500;
    line-height: 1.6;
}
</style>
