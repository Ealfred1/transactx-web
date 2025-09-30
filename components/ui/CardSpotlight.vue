<template>
  <div
    :class="[
      'group/spotlight p-10 rounded-md relative border border-neutral-800 bg-black dark:border-neutral-800',
      className
    ]"
    @mousemove="handleMouseMove"
    @mouseenter="handleMouseEnter"
    @mouseleave="handleMouseLeave"
    v-bind="$attrs"
  >
    <div
      class="pointer-events-none absolute z-0 -inset-px rounded-md opacity-0 transition duration-300 group-hover/spotlight:opacity-100"
      :style="{
        backgroundColor: color,
        maskImage: `radial-gradient(${radius}px circle at ${mouseX}px ${mouseY}px, white, transparent 80%)`
      }"
    >
      <CanvasRevealEffect
        v-if="isHovering"
        :animation-speed="5"
        container-class-name="bg-transparent absolute inset-0 pointer-events-none"
        :colors="[[59, 130, 246], [139, 92, 246]]"
        :dot-size="3"
      />
    </div>
    <slot />
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import CanvasRevealEffect from './CanvasRevealEffect.vue'

interface Props {
  radius?: number
  color?: string
  className?: string
}

const props = withDefaults(defineProps<Props>(), {
  radius: 350,
  color: '#262626',
  className: ''
})

const mouseX = ref(0)
const mouseY = ref(0)
const isHovering = ref(false)

const handleMouseMove = (event: MouseEvent) => {
  const rect = (event.currentTarget as HTMLElement).getBoundingClientRect()
  mouseX.value = event.clientX - rect.left
  mouseY.value = event.clientY - rect.top
}

const handleMouseEnter = () => {
  isHovering.value = true
}

const handleMouseLeave = () => {
  isHovering.value = false
}
</script>
