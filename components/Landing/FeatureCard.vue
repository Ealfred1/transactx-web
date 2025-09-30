<template>
  <div class="p-4 sm:p-8 relative overflow-hidden hover:shadow-lg hover:shadow-blue-500/20 transition-all duration-300 hover:scale-105" :class="className">
    <slot />
  </div>
</template>

<script setup lang="ts">
interface Props {
  className?: string
}

defineProps<Props>()
</script>
