<template>
  <div class="relative w-full h-full">
    <canvas
      ref="globeCanvas"
      class="w-full h-full"
      :style="{ width: '100%', height: '100%', maxWidth: '100%', aspectRatio: 1 }"
    />
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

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

const globeCanvas = ref<HTMLCanvasElement>()
let animationId: number | null = null

// TransactX-specific arc data for global network
const transactXArcs = [
  // Lagos to major financial centers
  {
    order: 1,
    startLat: 6.5244, // Lagos, Nigeria
    startLng: 3.3792,
    endLat: 40.7128, // New York, USA
    endLng: -74.006,
    arcAlt: 0.3,
    color: "#06b6d4"
  },
  {
    order: 1,
    startLat: 6.5244, // Lagos, Nigeria
    startLng: 3.3792,
    endLat: 51.5072, // London, UK
    endLng: -0.1276,
    arcAlt: 0.2,
    color: "#3b82f6"
  },
  {
    order: 1,
    startLat: 6.5244, // Lagos, Nigeria
    startLng: 3.3792,
    endLat: 35.6762, // Tokyo, Japan
    endLng: 139.6503,
    arcAlt: 0.4,
    color: "#6366f1"
  },
  {
    order: 2,
    startLat: 6.5244, // Lagos, Nigeria
    startLng: 3.3792,
    endLat: -33.8688, // Sydney, Australia
    endLng: 151.2093,
    arcAlt: 0.5,
    color: "#06b6d4"
  },
  {
    order: 2,
    startLat: 6.5244, // Lagos, Nigeria
    startLng: 3.3792,
    endLat: 48.8566, // Paris, France
    endLng: 2.3522,
    arcAlt: 0.2,
    color: "#3b82f6"
  },
  {
    order: 2,
    startLat: 6.5244, // Lagos, Nigeria
    startLng: 3.3792,
    endLat: 52.52, // Berlin, Germany
    endLng: 13.405,
    arcAlt: 0.2,
    color: "#6366f1"
  },
  {
    order: 3,
    startLat: 6.5244, // Lagos, Nigeria
    startLng: 3.3792,
    endLat: 1.3521, // Singapore
    endLng: 103.8198,
    arcAlt: 0.3,
    color: "#06b6d4"
  },
  {
    order: 3,
    startLat: 6.5244, // Lagos, Nigeria
    startLng: 3.3792,
    endLat: 22.3193, // Hong Kong
    endLng: 114.1694,
    arcAlt: 0.3,
    color: "#3b82f6"
  },
  {
    order: 3,
    startLat: 6.5244, // Lagos, Nigeria
    startLng: 3.3792,
    endLat: -34.6037, // Buenos Aires, Argentina
    endLng: -58.3816,
    arcAlt: 0.6,
    color: "#6366f1"
  }
]

const createGlobe = () => {
  if (!globeCanvas.value) return

  const canvas = globeCanvas.value
  const ctx = canvas.getContext('2d')
  if (!ctx) return

  // Set canvas size
  const rect = canvas.getBoundingClientRect()
  canvas.width = rect.width * window.devicePixelRatio
  canvas.height = rect.height * window.devicePixelRatio
  ctx.scale(window.devicePixelRatio, window.devicePixelRatio)

  // Globe properties
  const centerX = rect.width / 2
  const centerY = rect.height / 2
  const radius = Math.min(rect.width, rect.height) * 0.3
  let rotation = 0

  // Animation loop
  const animate = () => {
    ctx.clearRect(0, 0, rect.width, rect.height)
    
    // Draw globe
    drawGlobe(ctx, centerX, centerY, radius, rotation)
    
    // Draw arcs
    drawArcs(ctx, centerX, centerY, radius, rotation)
    
    // Draw points
    drawPoints(ctx, centerX, centerY, radius, rotation)
    
    rotation += props.globeConfig.autoRotateSpeed || 0.5
    
    animationId = requestAnimationFrame(animate)
  }

  animate()
}

const drawGlobe = (ctx: CanvasRenderingContext2D, centerX: number, centerY: number, radius: number, rotation: number) => {
  // Main globe
  const gradient = ctx.createRadialGradient(centerX - radius * 0.3, centerY - radius * 0.3, 0, centerX, centerY, radius)
  gradient.addColorStop(0, props.globeConfig.globeColor || "#062056")
  gradient.addColorStop(1, "#000814")
  
  ctx.save()
  ctx.translate(centerX, centerY)
  ctx.rotate(rotation * Math.PI / 180)
  ctx.beginPath()
  ctx.arc(0, 0, radius, 0, Math.PI * 2)
  ctx.fillStyle = gradient
  ctx.fill()
  
  // Atmosphere
  if (props.globeConfig.showAtmosphere) {
    const atmosphereRadius = radius * 1.1
    const atmosphereGradient = ctx.createRadialGradient(0, 0, radius, 0, 0, atmosphereRadius)
    atmosphereGradient.addColorStop(0, "rgba(255,255,255,0)")
    atmosphereGradient.addColorStop(1, "rgba(255,255,255,0.1)")
    ctx.beginPath()
    ctx.arc(0, 0, atmosphereRadius, 0, Math.PI * 2)
    ctx.fillStyle = atmosphereGradient
    ctx.fill()
  }
  
  ctx.restore()
}

const drawArcs = (ctx: CanvasRenderingContext2D, centerX: number, centerY: number, radius: number, rotation: number) => {
  const arcs = props.data.length > 0 ? props.data : transactXArcs
  
  arcs.forEach((arc, index) => {
    const startPos = latLngToPosition(arc.startLat, arc.startLng, radius)
    const endPos = latLngToPosition(arc.endLat, arc.endLng, radius)
    
    if (startPos && endPos) {
      ctx.save()
      ctx.translate(centerX, centerY)
      ctx.rotate(rotation * Math.PI / 180)
      
      // Arc path
      ctx.beginPath()
      ctx.moveTo(startPos.x, startPos.y)
      
      // Create curved arc
      const midX = (startPos.x + endPos.x) / 2
      const midY = (startPos.y + endPos.y) / 2 - arc.arcAlt * 50
      
      ctx.quadraticCurveTo(midX, midY, endPos.x, endPos.y)
      
      ctx.strokeStyle = arc.color
      ctx.lineWidth = 2
      ctx.globalAlpha = 0.8
      ctx.stroke()
      
      ctx.restore()
    }
  })
}

const drawPoints = (ctx: CanvasRenderingContext2D, centerX: number, centerY: number, radius: number, rotation: number) => {
  const arcs = props.data.length > 0 ? props.data : transactXArcs
  const uniquePoints = new Set<string>()
  
  arcs.forEach(arc => {
    const startKey = `${arc.startLat},${arc.startLng}`
    const endKey = `${arc.endLat},${arc.endLng}`
    
    if (!uniquePoints.has(startKey)) {
      uniquePoints.add(startKey)
      const pos = latLngToPosition(arc.startLat, arc.startLng, radius)
      if (pos) {
        ctx.save()
        ctx.translate(centerX, centerY)
        ctx.rotate(rotation * Math.PI / 180)
        
        ctx.beginPath()
        ctx.arc(pos.x, pos.y, 3, 0, Math.PI * 2)
        ctx.fillStyle = arc.color
        ctx.fill()
        
        ctx.restore()
      }
    }
    
    if (!uniquePoints.has(endKey)) {
      uniquePoints.add(endKey)
      const pos = latLngToPosition(arc.endLat, arc.endLng, radius)
      if (pos) {
        ctx.save()
        ctx.translate(centerX, centerY)
        ctx.rotate(rotation * Math.PI / 180)
        
        ctx.beginPath()
        ctx.arc(pos.x, pos.y, 3, 0, Math.PI * 2)
        ctx.fillStyle = arc.color
        ctx.fill()
        
        ctx.restore()
      }
    }
  })
}

const latLngToPosition = (lat: number, lng: number, radius: number) => {
  const phi = (90 - lat) * Math.PI / 180
  const theta = (lng + 180) * Math.PI / 180
  
  const x = radius * Math.sin(phi) * Math.cos(theta)
  const y = radius * Math.cos(phi)
  const z = radius * Math.sin(phi) * Math.sin(theta)
  
  // Simple orthographic projection
  return { x, y, z }
}

onMounted(() => {
  createGlobe()
  
  const handleResize = () => {
    createGlobe()
  }
  
  window.addEventListener('resize', handleResize)
  
  onUnmounted(() => {
    window.removeEventListener('resize', handleResize)
    if (animationId) {
      cancelAnimationFrame(animationId)
    }
  })
})
</script>
