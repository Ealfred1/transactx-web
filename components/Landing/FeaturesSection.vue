<template>
  <div class="relative z-20 py-10 lg:py-40 max-w-7xl mx-auto">
    <div class="px-8">
      <h4 class="text-3xl lg:text-5xl lg:leading-tight max-w-5xl mx-auto text-center tracking-tight font-medium text-black dark:text-white">
        Packed with powerful features
      </h4>
      <p class="text-sm lg:text-base max-w-2xl my-4 mx-auto text-neutral-500 text-center font-normal dark:text-neutral-300">
        From real-time transaction monitoring to AI-powered insights, TransactX has everything you need to manage your finances like never before.
      </p>
    </div>

    <div class="relative">
      <div class="grid grid-cols-1 lg:grid-cols-6 mt-12 xl:border rounded-md dark:border-neutral-800">
        <FeatureCard
          v-for="feature in features"
          :key="feature.title"
          :class="feature.className"
        >
          <FeatureTitle>{{ feature.title }}</FeatureTitle>
          <FeatureDescription>{{ feature.description }}</FeatureDescription>
          <div class="h-full w-full">
            <component :is="feature.skeleton" />
          </div>
        </FeatureCard>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import FeatureCard from './FeatureCard.vue'
import FeatureTitle from './FeatureTitle.vue'
import FeatureDescription from './FeatureDescription.vue'
import SkeletonOne from './SkeletonOne.vue'
import SkeletonTwo from './SkeletonTwo.vue'
import SkeletonThree from './SkeletonThree.vue'
import SkeletonFour from './SkeletonFour.vue'

const features = [
  {
    title: "Real-time Transaction Monitoring",
    description: "Track all your bank transactions in real-time with instant notifications and detailed insights.",
    skeleton: SkeletonOne,
    className: "col-span-1 lg:col-span-4 border-b lg:border-r dark:border-neutral-800"
  },
  {
    title: "AI-Powered Financial Insights",
    description: "Get personalized financial recommendations and spending analysis powered by advanced AI.",
    skeleton: SkeletonTwo,
    className: "border-b col-span-1 lg:col-span-2 dark:border-neutral-800"
  },
  {
    title: "Secure Multi-Bank Integration",
    description: "Connect multiple bank accounts securely and manage all your finances from one dashboard.",
    skeleton: SkeletonThree,
    className: "col-span-1 lg:col-span-3 lg:border-r dark:border-neutral-800"
  },
  {
    title: "Smart Bill Payments",
    description: "Automate your bill payments and never miss a due date with our intelligent payment system.",
    skeleton: SkeletonFour,
    className: "col-span-1 lg:col-span-3 border-b lg:border-none"
  }
]
</script>
