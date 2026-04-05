<script setup>
import { useRoute, useRouter, RouterView } from 'vue-router';
import products from '../data/products.json';

const route = useRoute();
const router = useRouter();
// console.log(route);
// console.log(router);
const productid = parseInt(route.params.id);

const product = products.find(
    (product) => product.id === productid);

function showOwner() {
    router.push({ name: 'owner', params: { id: productid} });
}
</script>

<template>
    <data v-if="product">
        <h1>Product</h1>
        <div>
            <h2>{{ product.name }} - {{ product.price }}</h2>
            <p>Year: {{ product.year }}</p>
        </div>
        <button @click="showOwner">Show Owner</button>
        <RouterView />
    </data>
    <div v-else >Product not found</div>
</template>