<template>
  <div>
    <LandingNavBar />
    <LandingProductUsers />
    <LandingFooter />
  </div>
</template>

<script setup lang="ts">
import LandingNavBar from '~/components/Landing/NavBar.vue'
import LandingProductUsers from '~/components/Landing/ProductUsers.vue'
import LandingFooter from '~/components/Footer.vue'

// Set page title and meta
useHead({
  title: 'Stories - TransactX',
  meta: [
    { name: 'description', content: 'Learn about TransactX success stories and how our platform serves POS businesses, individuals, unbanked populations, and side hustle entrepreneurs.' }
  ]
})
</script>
