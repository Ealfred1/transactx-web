<template>
  <div class="w-full bg-white dark:bg-neutral-950 font-sans" ref="containerRef">
    <div class="max-w-7xl mx-auto py-20 px-4 md:px-8 lg:px-10">
      <h2 class="text-lg md:text-4xl mb-4 text-black dark:text-white max-w-4xl">
        {{ title }}
      </h2>
      <p class="text-neutral-700 dark:text-neutral-300 text-sm md:text-base max-w-sm">
        {{ description }}
      </p>
    </div>

    <div ref="timelineRef" class="relative max-w-7xl mx-auto pb-20">
      <div
        v-for="(item, index) in data"
        :key="index"
        class="flex justify-start pt-10 md:pt-40 md:gap-10"
      >
        <div class="sticky flex flex-col md:flex-row z-40 items-center top-40 self-start max-w-xs lg:max-w-sm md:w-full">
          <div class="h-10 absolute left-3 md:left-3 w-10 rounded-full bg-white dark:bg-black flex items-center justify-center">
            <div class="h-4 w-4 rounded-full bg-neutral-200 dark:bg-neutral-800 border border-neutral-300 dark:border-neutral-700 p-2" />
          </div>
          <h3 class="hidden md:block text-xl md:pl-20 md:text-5xl font-bold text-neutral-500 dark:text-neutral-500">
            {{ item.title }}
          </h3>
        </div>

        <div class="relative pl-20 pr-4 md:pl-4 w-full">
          <h3 class="md:hidden block text-2xl mb-4 text-left font-bold text-neutral-500 dark:text-neutral-500">
            {{ item.title }}
          </h3>
          <div v-html="item.content"></div>
        </div>
      </div>
      
      <div
        :style="{ height: height + 'px' }"
        class="absolute md:left-8 left-8 top-0 overflow-hidden w-[2px] bg-[linear-gradient(to_bottom,var(--tw-gradient-stops))] from-transparent from-[0%] via-neutral-200 dark:via-neutral-700 to-transparent to-[99%] [mask-image:linear-gradient(to_bottom,transparent_0%,black_10%,black_90%,transparent_100%)]"
      >
        <div
          :style="{
            height: heightTransform + 'px',
            opacity: opacityTransform
          }"
          class="absolute inset-x-0 top-0 w-[2px] bg-gradient-to-t from-purple-500 via-blue-500 to-transparent from-[0%] via-[10%] rounded-full"
        />
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted, computed } from 'vue'

interface TimelineEntry {
  title: string
  content: any
}

interface Props {
  data: TimelineEntry[]
  title?: string
  description?: string
}

const props = withDefaults(defineProps<Props>(), {
  title: 'TransactX Journey',
  description: 'Discover how TransactX is revolutionizing financial technology with innovative solutions and cutting-edge features.'
})

const containerRef = ref<HTMLDivElement>()
const timelineRef = ref<HTMLDivElement>()
const height = ref(0)
const scrollY = ref(0)

const heightTransform = computed(() => {
  const progress = Math.min(scrollY.value / (height.value || 1), 1)
  return progress * height.value
})

const opacityTransform = computed(() => {
  const progress = Math.min(scrollY.value / (height.value || 1), 1)
  return Math.min(progress * 10, 1)
})

const updateHeight = () => {
  if (timelineRef.value) {
    const rect = timelineRef.value.getBoundingClientRect()
    height.value = rect.height
  }
}

const handleScroll = () => {
  if (containerRef.value) {
    const rect = containerRef.value.getBoundingClientRect()
    const windowHeight = window.innerHeight
    const elementTop = rect.top
    const elementHeight = rect.height
    
    // Calculate scroll progress
    const start = elementTop - windowHeight * 0.1
    const end = elementTop + elementHeight - windowHeight * 0.5
    const progress = Math.max(0, Math.min(1, -start / (end - start)))
    
    scrollY.value = progress * height.value
  }
}

onMounted(() => {
  updateHeight()
  window.addEventListener('scroll', handleScroll)
  window.addEventListener('resize', updateHeight)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
  window.removeEventListener('resize', updateHeight)
})
</script>
