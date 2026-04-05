<script setup>
import products from '../data/products.json';
import { RouterLink } from 'vue-router';
</script>

<template>
    <div>Home</div>
    <div class="products">
        <RouterLink v-for="product in products" :key="product.id" :to="`/products/${product.id}`">
            {{ product.name }}
        </RouterLink>
    </div>
</template>

<style scoped>
.products {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    padding: 1rem;
}
</style>