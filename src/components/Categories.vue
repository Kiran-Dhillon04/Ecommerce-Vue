<template>
  <section id="catergories" class="py-16 scrol-mt-20 bg-white">
    <div class="container mx-auto px-4">
      <!-- Section Header -->
      <div class="text-center mb-12">
        <h2 class="text-3xl font-bold text-amber-950 mb-3">
          Explore Our Fragrance Collections
        </h2>
        <p class="text-lg text-gray-800 max-w-2xl mx-auto">
          Discover scents that match your personality
        </p>
      </div>

      <!-- Catergories Grid -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
        <div
          v-for="(catergory, index) in catergories"
          :key="index"
          class="relative group overflow-hidden rounded-lg shadow-md hover:shadow-lg transition-shadow duration-300"
        >
          <div class="h-64 overflow-hidden">
            <img
              :src="catergory.image"
              :alt="catergory.alt"
              class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
            />
          </div>
          <div class="absoulte inset-0 bg-gradient-to-t from-black/60 via-transparent to-transparent">
            <div class="absolute bottom-0 left-0 p-6">
                <h3 class="text-xl font-semibold text-white">{{ catergory.title }}</h3>
                <p class="text-gray-200 mt-1">{{ catergory.description }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import product8 from "../assets/product8.jpg";
import product9 from "../assets/product9.jpg";
import product10 from "../assets/product10.jpg";
import product11 from "../assets/product11.jpg";
import product12 from "../assets/product12.jpg";
import product13 from "../assets/product13.jpg";
import { ref } from "vue";

const catergories = ref([
  {
    image: product8,
    title: "Men's Collection",
    description: "Bold & masculine scents",
    alt: "Men's Collection",
  },
  {
    image: product9,
    title: "Women's Collection",
    description: "Fresh Blooming Essence",
    alt: "Women's Collection",
  },
  {
    image: product10,
    title: "Women's Collection",
    description: "Soft Floral Elegance",
    alt: "Women's Collection",
  },
  {
    image: product11,
    title: "Men's Collection",
    description: "Bold & masculine scents",
    alt: "Men's Collection",
  },
  {
    image: product12,
    title: "Men's Collection",
    description: "Bold & masculine scents",
    alt: "Men's Collection",
  },
  {
    image: product13,
    title: "Men's Collection",
    description: "Bold & masculine scents",
    alt: "Men's Collection",
  },
]);
</script>
