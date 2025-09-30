<template>
  <div class="py-10 sm:py-15 bg-white" id="Features">
    <div class="relative z-20 py-10 lg:py-40 max-w-7xl mx-auto">
      <div class="px-8">
        <h4 class="text-3xl lg:text-5xl lg:leading-tight max-w-5xl mx-auto text-center tracking-tight font-bold text-black dark:text-white hover:scale-105 transition-transform duration-500" data-aos="fade-up" data-aos-duration="1000">
          Packed with powerful features
        </h4>
        <p class="text-sm lg:text-base max-w-2xl my-4 mx-auto text-neutral-600 text-center font-semibold dark:text-neutral-200 hover:text-neutral-800 dark:hover:text-neutral-100 transition-colors duration-300" data-aos="fade-up" data-aos-delay="250" data-aos-duration="1000">
          From real-time transaction monitoring to secure banking integration, TransactX has everything you need to manage your finances like never before.
        </p>
      </div>

      <div class="relative">
        <div class="grid grid-cols-1 lg:grid-cols-6 mt-12 xl:border rounded-md dark:border-neutral-800">
          <FeatureCard
            v-for="feature in features"
            :key="feature.title"
            :class="feature.className"
            data-aos="fade-up"
            data-aos-duration="2000"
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
    title: "Real-Time Account Sync",
    description: "Do you run a POS business or tired of manually tracking your transactions across multiple platforms? With TransactX, you can sync all your accounts in real-time, giving you a comprehensive view of your financial health at your fingertips. - Our platform provides an up-to-the-minute snapshot of your financial activity.",
    skeleton: SkeletonOne,
    className: "col-span-1 lg:col-span-4 border-b lg:border-r dark:border-neutral-800"
  },
  {
    title: "Bill Payment Service",
    description: "Tired of juggling various bills from different service providers? TransactX has got you covered with our comprehensive Bill Payment Service. We understand that life's expenses come in all shapes and sizes, from essential utilities like electricity and water to entertainment options like airtime top-ups and betting accounts.",
    skeleton: SkeletonTwo,
    className: "border-b col-span-1 lg:col-span-2 dark:border-neutral-800"
  },
  {
    title: "Personal Wallet with NUBAN",
    description: "TransactX Personal Wallet with a dedicated NUBAN offers you security, speed, and flexibility. Your funds are protected, and transactions are encrypted for your peace of mind. Plus, with the ability to receive payments, it's not just a wallet; it's a everything. With your wallet, you can pay bills, do P2P transactions, receive payments for services or withdraw to your bank account.",
    skeleton: SkeletonThree,
    className: "col-span-1 lg:col-span-3 lg:border-r dark:border-neutral-800"
  },
  {
    title: "Real-Time Network Status Checker",
    description: "We understand that the frustration of failed transactions can disrupt your financial activities and cause unnecessary stress. That's why TransactX is proud to introduce the Network Strength Tracker, a cutting-edge feature that empowers you to confirm the strength of your bank's network before carrying out transactions. Say goodbye to failed transactions and hello to hassle-free banking",
    skeleton: SkeletonFour,
    className: "col-span-1 lg:col-span-3 border-b lg:border-none"
  }
]
</script>


