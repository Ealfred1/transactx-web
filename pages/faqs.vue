<template>
  <div>
    <LandingNavBar />
    <LandingFAQ />
    <LandingFooter />
  </div>
</template>

<script setup lang="ts">
import LandingNavBar from '~/components/Landing/NavBar.vue'
import LandingFAQ from '~/components/Landing/FAQ.vue'
import LandingFooter from '~/components/Footer.vue'

// Set page title and meta
useHead({
  title: 'FAQs - TransactX',
  meta: [
    { name: 'description', content: 'Find answers to frequently asked questions about TransactX services, security, pricing, and features.' }
  ]
})
</script>
