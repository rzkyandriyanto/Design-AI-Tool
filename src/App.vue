<template>
  <div id="app-root">
    <NavBar />
    <main>
      <HeroSection />
      <FeaturesSection />
      <HowItWorks />
      <GallerySection />
      <CtaSection />
    </main>
    <FooterSection />
  </div>
</template>

<script setup>
import NavBar from './components/NavBar.vue'
import HeroSection from './components/HeroSection.vue'
import FeaturesSection from './components/FeaturesSection.vue'
import HowItWorks from './components/HowItWorks.vue'
import GallerySection from './components/GallerySection.vue'
import CtaSection from './components/CtaSection.vue'
import FooterSection from './components/FooterSection.vue'
</script>

<style>
#app-root {
  width: 100%;
  min-height: 100vh;
}

main {
  display: flex;
  flex-direction: column;
}
</style>
