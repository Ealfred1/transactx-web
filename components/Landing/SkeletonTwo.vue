<template>
  <div class="relative flex flex-col items-start p-8 gap-10 h-full overflow-hidden">
    <div class="flex flex-row -ml-20">
      <div
        v-for="(image, idx) in images"
        :key="'images-first-' + idx"
        class="rounded-xl -mr-4 mt-4 p-1 bg-white dark:bg-neutral-800 dark:border-neutral-700 border border-neutral-100 shrink-0 overflow-hidden hover:scale-110 hover:z-50 transition-all duration-200"
        :style="{ transform: `rotate(${getRandomRotation()}deg)` }"
      >
        <img
          :src="image"
          alt="Bill payment services"
          width="500"
          height="500"
          class="rounded-lg h-20 w-20 md:h-40 md:w-40 object-cover shrink-0"
        />
      </div>
    </div>
    <div class="flex flex-row">
      <div
        v-for="(image, idx) in images"
        :key="'images-second-' + idx"
        class="rounded-xl -mr-4 mt-4 p-1 bg-white dark:bg-neutral-800 dark:border-neutral-700 border border-neutral-100 shrink-0 overflow-hidden hover:scale-110 hover:z-50 transition-all duration-200"
        :style="{ transform: `rotate(${getRandomRotation()}deg)` }"
      >
        <img
          :src="image"
          alt="Bill payment services"
          width="500"
          height="500"
          class="rounded-lg h-20 w-20 md:h-40 md:w-40 object-cover shrink-0"
        />
      </div>
    </div>
    <div class="absolute left-0 z-[100] inset-y-0 w-20 bg-gradient-to-r from-white dark:from-black to-transparent h-full pointer-events-none" />
    <div class="absolute right-0 z-[100] inset-y-0 w-20 bg-gradient-to-l from-white dark:from-black to-transparent h-full pointer-events-none" />
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const images = [
  "https://images.unsplash.com/photo-1554224155-6726b3ff858f?q=80&w=3000&auto=format&fit=crop&ixlib=rb-4.0.3",
  "https://images.unsplash.com/photo-1551288049-bebda4e38f71?q=80&w=3000&auto=format&fit=crop&ixlib=rb-4.0.3",
  "https://images.unsplash.com/photo-1559526324-4b87b5e36e44?q=80&w=3000&auto=format&fit=crop&ixlib=rb-4.0.3",
  "https://images.unsplash.com/photo-1551288049-bebda4e38f71?q=80&w=3000&auto=format&fit=crop&ixlib=rb-4.0.3",
  "https://images.unsplash.com/photo-1554224155-6726b3ff858f?q=80&w=3000&auto=format&fit=crop&ixlib=rb-4.0.3"
]

const getRandomRotation = () => {
  return Math.random() * 20 - 10
}
</script>
