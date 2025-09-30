<template>
  <div>
    <LandingNavBar />
    <LandingPricing />
    <LandingFooter />
  </div>
</template>

<script setup lang="ts">
import LandingNavBar from '~/components/Landing/NavBar.vue'
import LandingPricing from '~/components/Landing/Pricing.vue'
import LandingFooter from '~/components/Footer.vue'

// Set page title and meta
useHead({
  title: 'Pricing - TransactX',
  meta: [
    { name: 'description', content: 'View TransactX pricing plans - Hydrogen, Helium, and Lithium. Choose the perfect plan for your financial needs.' }
  ]
})
</script>
