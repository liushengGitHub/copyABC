<script setup lang="ts">
import NavBar from '../components/NavBar.vue'
import HeroSection from '../components/HeroSection.vue'
import ComponentGallery from '../components/ComponentGallery.vue'
import Footer from '../components/Footer.vue'
</script>

<template>
  <div class="min-h-screen">
    <NavBar />
    <main>
      <HeroSection />
      <ComponentGallery />
    </main>
    <Footer />
  </div>
</template>
