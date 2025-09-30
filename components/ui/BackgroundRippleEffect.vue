<template>
  <div
    ref="rippleContainer"
    class="absolute inset-0 h-full w-full overflow-hidden"
  >
    <div class="relative h-auto w-auto overflow-hidden">
      <div class="pointer-events-none absolute inset-0 z-[2] h-full w-full overflow-hidden" />
      <DivGrid
        :key="`base-${rippleKey}`"
        class="opacity-60"
        :rows="rows"
        :cols="cols"
        :cell-size="cellSize"
        border-color="#d4d4d8"
        fill-color="#f5f5f5"
        :clicked-cell="clickedCell"
        :interactive="true"
        @cell-click="handleCellClick"
      />
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

interface Props {
  rows?: number
  cols?: number
  cellSize?: number
}

const props = withDefaults(defineProps<Props>(), {
  rows: 8,
  cols: 27,
  cellSize: 56
})

const rippleContainer = ref<HTMLElement>()
const clickedCell = ref<{ row: number; col: number } | null>(null)
const rippleKey = ref(0)

const handleCellClick = (row: number, col: number) => {
  clickedCell.value = { row, col }
  rippleKey.value += 1
}
</script>

<style scoped>
:root {
  --color-neutral-300: #d4d4d8;
  --color-neutral-100: #f5f5f5;
  --color-neutral-500: #737373;
}

.dark {
  --color-neutral-300: #404040;
  --color-neutral-100: #171717;
  --color-neutral-500: #262626;
}

.mask-radial-from-20% {
  mask: radial-gradient(ellipse at center, transparent 20%, black 100%);
}

.mask-radial-at-top {
  mask-position: center top;
}

@keyframes cell-ripple {
  0% {
    opacity: 0.4;
    transform: scale(1);
  }
  50% {
    opacity: 0.8;
    transform: scale(1.05);
  }
  100% {
    opacity: 0.4;
    transform: scale(1);
  }
}

.animate-cell-ripple {
  animation: cell-ripple var(--duration, 200ms) ease-out var(--delay, 0ms);
  animation-fill-mode: none;
}
</style>
