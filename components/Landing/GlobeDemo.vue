<template>
  <div class="flex flex-row items-center justify-center py-20 h-screen md:h-auto dark:bg-black bg-white relative w-full">
    <div class="max-w-7xl mx-auto w-full relative overflow-hidden h-full md:h-[40rem] px-4">
      <div 
        class="div"
        data-aos="fade-up"
        data-aos-duration="1000"
      >
        <h2 class="text-center text-xl md:text-4xl font-bold text-black dark:text-white">
          TransactX Global Network
        </h2>
        <p class="text-center text-base md:text-lg font-normal text-neutral-700 dark:text-neutral-200 max-w-md mt-2 mx-auto">
          Our network spans across continents, connecting financial institutions worldwide with real-time transaction monitoring and secure banking integration.
        </p>
      </div>
      <div class="absolute w-full bottom-0 inset-x-0 h-40 bg-gradient-to-b pointer-events-none select-none from-transparent dark:to-black to-white z-40" />
      <div class="absolute w-full -bottom-20 h-72 md:h-full z-10">
        <Globe />
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import Globe from './Globe.vue'
</script>
