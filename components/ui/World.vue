<template>
  <div class="relative w-full h-full">
    <AdvancedGlobe 
      :globe-config="globeConfig"
      :data="arcData"
    />
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import AdvancedGlobe from './AdvancedGlobe.vue'

interface GlobeConfig {
  pointSize?: number
  globeColor?: string
  showAtmosphere?: boolean
  atmosphereColor?: string
  atmosphereAltitude?: number
  emissive?: string
  emissiveIntensity?: number
  shininess?: number
  polygonColor?: string
  ambientLight?: string
  directionalLeftLight?: string
  directionalTopLight?: string
  pointLight?: string
  arcTime?: number
  arcLength?: number
  rings?: number
  maxRings?: number
  initialPosition?: {
    lat: number
    lng: number
  }
  autoRotate?: boolean
  autoRotateSpeed?: number
}

interface ArcData {
  order: number
  startLat: number
  startLng: number
  endLat: number
  endLng: number
  arcAlt: number
  color: string
}

interface Props {
  globeConfig?: GlobeConfig
  data?: ArcData[]
}

const props = withDefaults(defineProps<Props>(), {
  globeConfig: () => ({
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
  }),
  data: () => []
})

const arcData = ref<ArcData[]>([])

onMounted(async () => {
  // Load globe.json data
  try {
    const response = await fetch('/globe.json')
    const globeData = await response.json()
    
    // Create arc data from globe.json features
    const arcs: ArcData[] = []
    const colors = ["#06b6d4", "#3b82f6", "#6366f1"]
    
    // Create connections from Lagos to major financial centers
    const majorCities = [
      { lat: 40.7128, lng: -74.006, name: "New York" },
      { lat: 51.5072, lng: -0.1276, name: "London" },
      { lat: 35.6762, lng: 139.6503, name: "Tokyo" },
      { lat: -33.8688, lng: 151.2093, name: "Sydney" },
      { lat: 48.8566, lng: 2.3522, name: "Paris" },
      { lat: 52.52, lng: 13.405, name: "Berlin" },
      { lat: 1.3521, lng: 103.8198, name: "Singapore" },
      { lat: 22.3193, lng: 114.1694, name: "Hong Kong" }
    ]
    
    majorCities.forEach((city, index) => {
      arcs.push({
        order: Math.floor(index / 3) + 1,
        startLat: 6.5244, // Lagos, Nigeria
        startLng: 3.3792,
        endLat: city.lat,
        endLng: city.lng,
        arcAlt: 0.1 + (index * 0.1),
        color: colors[index % colors.length]
      })
    })
    
    arcData.value = arcs
  } catch (error) {
    console.error('Error loading globe data:', error)
    // Fallback to default arcs
    arcData.value = props.data
  }
})
</script>
