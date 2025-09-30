<template>
  <div>
    <LandingNavBar />
    <LandingFeatures />
    <LandingFooter />
  </div>
</template>

<script setup lang="ts">
import LandingNavBar from '~/components/Landing/NavBar.vue'
import LandingFeatures from '~/components/Landing/Features.vue'
import LandingFooter from '~/components/Footer.vue'

// Set page title and meta
useHead({
  title: 'Features - TransactX',
  meta: [
    { name: 'description', content: 'Discover TransactX powerful features including real-time account sync, bill payment services, personal wallet with NUBAN, and network strength tracker.' }
  ]
})
</script>
