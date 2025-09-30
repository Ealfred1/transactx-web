<template>
  <div class="h-60 md:h-60 flex flex-col items-center relative bg-transparent dark:bg-transparent mt-10">
    <div class="absolute -right-10 md:-right-10 -bottom-80 md:-bottom-72">
      <World :globe-config="globeConfig" :data="sampleArcs" />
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
  }
])
</script>
