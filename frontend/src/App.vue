<script setup>
import { ref } from 'vue'

const showDescription = ref(false)

function toggleDescription() {
    showDescription.value = !showDescription.value
}
</script>

<template>
    <main>
        <h1>Платформа хакатонов</h1>
        <button
            type="button"
            @click="toggleDescription"
        >
            {{ showDescription ? 'Скрыть описание' : 'О платформе' }}
        </button>
        <p v-if="showDescription">
            Здесь организаторы публикуют хакатоны,
            а участники находят события и подают заявки.
        </p>
    </main>
</template>
