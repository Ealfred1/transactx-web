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
        <World :globe-config="globeConfig" :data="sampleArcs" />
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import World from '~/components/ui/World.vue'

const globeConfig = ref({
  pointSize: 4,
  globeColor: "#062056",
  showAtmosphere: true,
  atmosphereColor: "#FFFFFF",
  atmosphereAltitude: 0.1,
  emissive: "#062056",
  emissiveIntensity: 0.1,
  shininess: 0.9,
  polygonColor: "rgba(255,255,255,0.7)",
  ambientLight: "#38bdf8",
  directionalLeftLight: "#ffffff",
  directionalTopLight: "#ffffff",
  pointLight: "#ffffff",
  arcTime: 1000,
  arcLength: 0.9,
  rings: 1,
  maxRings: 3,
  initialPosition: { lat: 6.5244, lng: 3.3792 }, // Lagos, Nigeria
  autoRotate: true,
  autoRotateSpeed: 0.5,
})

const colors = ["#06b6d4", "#3b82f6", "#6366f1"]

const sampleArcs = ref([
  {
    order: 1,
    startLat: 6.5244, // Lagos, Nigeria
    startLng: 3.3792,
    endLat: 40.7128, // New York, USA
    endLng: -74.006,
    arcAlt: 0.3,
    color: colors[0]
  },
  {
    order: 1,
    startLat: 6.5244, // Lagos, Nigeria
    startLng: 3.3792,
    endLat: 51.5072, // London, UK
    endLng: -0.1276,
    arcAlt: 0.2,
    color: colors[1]
  },
  {
    order: 1,
    startLat: 6.5244, // Lagos, Nigeria
    startLng: 3.3792,
    endLat: 35.6762, // Tokyo, Japan
    endLng: 139.6503,
    arcAlt: 0.4,
    color: colors[2]
  },
  {
    order: 2,
    startLat: 6.5244, // Lagos, Nigeria
    startLng: 3.3792,
    endLat: -33.8688, // Sydney, Australia
    endLng: 151.2093,
    arcAlt: 0.5,
    color: colors[0]
  },
  {
    order: 2,
    startLat: 6.5244, // Lagos, Nigeria
    startLng: 3.3792,
    endLat: 48.8566, // Paris, France
    endLng: 2.3522,
    arcAlt: 0.2,
    color: colors[1]
  },
  {
    order: 2,
    startLat: 6.5244, // Lagos, Nigeria
    startLng: 3.3792,
    endLat: 52.52, // Berlin, Germany
    endLng: 13.405,
    arcAlt: 0.2,
    color: colors[2]
  },
  {
    order: 3,
    startLat: 6.5244, // Lagos, Nigeria
    startLng: 3.3792,
    endLat: 1.3521, // Singapore
    endLng: 103.8198,
    arcAlt: 0.3,
    color: colors[0]
  },
  {
    order: 3,
    startLat: 6.5244, // Lagos, Nigeria
    startLng: 3.3792,
    endLat: 22.3193, // Hong Kong
    endLng: 114.1694,
    arcAlt: 0.3,
    color: colors[1]
  },
  {
    order: 3,
    startLat: 6.5244, // Lagos, Nigeria
    startLng: 3.3792,
    endLat: -34.6037, // Buenos Aires, Argentina
    endLng: -58.3816,
    arcAlt: 0.6,
    color: colors[2]
  }
])
</script>
