<template>
  <div class="border border-gray-200 rounded-lg overflow-hidden transition-all duration-300 hover:shadow-md">
    <button
      @click="$emit('toggle')"
      class="w-full px-6 py-4 text-left bg-white hover:bg-gray-50 transition-colors duration-200 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-inset"
    >
      <div class="flex items-center justify-between">
        <h3 class="text-lg font-medium text-gray-900 pr-4">
          {{ question }}
        </h3>
        <div class="flex-shrink-0">
          <svg
            class="w-5 h-5 text-gray-500 transition-transform duration-300"
            :class="{ 'rotate-180': isOpen }"
            fill="none"
            stroke="currentColor"
            viewBox="0 0 24 24"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M19 9l-7 7-7-7"
            />
          </svg>
        </div>
      </div>
    </button>
    
    <Transition
      enter-active-class="transition-all duration-300 ease-out"
      enter-from-class="opacity-0 max-h-0"
      enter-to-class="opacity-100 max-h-96"
      leave-active-class="transition-all duration-300 ease-in"
      leave-from-class="opacity-100 max-h-96"
      leave-to-class="opacity-0 max-h-0"
    >
      <div v-if="isOpen" class="overflow-hidden">
        <div class="px-6 pb-4">
          <div class="text-gray-600 leading-relaxed">
            {{ answer }}
          </div>
        </div>
      </div>
    </Transition>
  </div>
</template>

<script setup lang="ts">
interface Props {
  question: string
  answer: string
  isOpen: boolean
}

defineProps<Props>()

defineEmits<{
  toggle: []
}>()
</script>
