<template>
  <div :class="['h-full relative bg-white w-full', containerClassName]">
    <div class="h-full w-full">
      <div class="absolute inset-0 bg-gradient-to-r from-blue-500/20 via-purple-500/20 to-blue-500/20 animate-pulse" />
      <div class="absolute inset-0 bg-gradient-to-br from-transparent via-blue-500/10 to-purple-500/10" />
    </div>
    <div v-if="showGradient" class="absolute inset-0 bg-gradient-to-t from-gray-950 to-[84%]" />
  </div>
</template>

<script setup lang="ts">
interface Props {
  animationSpeed?: number
  opacities?: number[]
  colors?: number[][]
  containerClassName?: string
  dotSize?: number
  showGradient?: boolean
}

withDefaults(defineProps<Props>(), {
  animationSpeed: 0.4,
  opacities: () => [0.3, 0.3, 0.3, 0.5, 0.5, 0.5, 0.8, 0.8, 0.8, 1],
  colors: () => [[0, 255, 255]],
  containerClassName: '',
  dotSize: 3,
  showGradient: true
})
</script>
