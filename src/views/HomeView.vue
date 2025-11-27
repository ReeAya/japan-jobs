<script setup>
import Hero from "@/assets/components/Hero.vue";
import HomeCards from "@/assets/components/HomeCards.vue";
import JobListings from "@/assets/components/JobListings.vue";
</script>

<template>
  <div>
    <Hero />
    <HomeCards />
    <JobListings :limit="3" :showButton="true" />
  </div>
</template>
