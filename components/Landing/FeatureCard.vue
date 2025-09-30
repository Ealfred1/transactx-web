<template>
  <div class="p-4 sm:p-8 relative overflow-hidden" :class="className">
    <slot />
  </div>
</template>

<script setup lang="ts">
interface Props {
  className?: string
}

defineProps<Props>()
</script>
