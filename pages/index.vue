<script setup lang="ts">
import Footer from '~/components/Footer.vue'

// Set page title and meta
useHead({
  title: 'TransactX - Monitor Bank Account Transactions in Real Time',
  meta: [
    { name: 'description', content: 'Monitor your bank account transactions in real-time, pay bills seamlessly, and manage your personal wallet with TransactX. Join our comprehensive financial platform today.' }
  ]
})
</script>

<template>
  <div>
  <LandingNavBanner/>
  <LandingNavBar/>
  <LandingHero/>
  <LandingFeatures/>
  <LandingProductUsers/>
  <LandingCTA/>
  <LandingNewsLetter/>
  <LandingPricing/>
  <LandingCEOMessage/>
  <LandingFAQ/>
  <Footer/>
  </div>
</template>