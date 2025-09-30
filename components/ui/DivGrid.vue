<template>
  <div
    class="relative z-[3]"
    :class="className"
    :style="gridStyle"
  >
    <div
      v-for="(cell, idx) in cells"
      :key="idx"
      class="cell relative border border-gray-300 opacity-60 transition-all duration-150 will-change-transform hover:opacity-100 hover:bg-gray-200 cursor-pointer"
      :class="{
        'animate-cell-ripple': clickedCell,
        'pointer-events-none': !interactive
      }"
      :style="getCellStyle(idx)"
      @click="interactive ? handleCellClick(idx) : undefined"
    />
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'

interface Props {
  className?: string
  rows: number
  cols: number
  cellSize: number
  borderColor: string
  fillColor: string
  clickedCell: { row: number; col: number } | null
  interactive?: boolean
}

const props = withDefaults(defineProps<Props>(), {
  interactive: true
})

const emit = defineEmits<{
  cellClick: [row: number, col: number]
}>()

const cells = computed(() => 
  Array.from({ length: props.rows * props.cols }, (_, idx) => idx)
)

const gridStyle = computed(() => ({
  display: 'grid',
  gridTemplateColumns: `repeat(${props.cols}, ${props.cellSize}px)`,
  gridTemplateRows: `repeat(${props.rows}, ${props.cellSize}px)`,
  width: `${props.cols * props.cellSize}px`,
  height: `${props.rows * props.cellSize}px`,
  marginInline: 'auto'
}))

const getCellStyle = (idx: number) => {
  const rowIdx = Math.floor(idx / props.cols)
  const colIdx = idx % props.cols
  
  if (!props.clickedCell) {
    return {
      backgroundColor: '#f8f9fa',
      borderColor: '#d1d5db'
    }
  }
  
  const distance = Math.hypot(
    props.clickedCell.row - rowIdx, 
    props.clickedCell.col - colIdx
  )
  const delay = Math.max(0, distance * 55) // ms
  const duration = 200 + distance * 80 // ms
  
  return {
    backgroundColor: '#f8f9fa',
    borderColor: '#d1d5db',
    '--delay': `${delay}ms`,
    '--duration': `${duration}ms`
  }
}

const handleCellClick = (idx: number) => {
  const rowIdx = Math.floor(idx / props.cols)
  const colIdx = idx % props.cols
  emit('cellClick', rowIdx, colIdx)
}
</script>

<style scoped>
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
