<script setup>
import Hero from '../components/Hero.vue'
import About from '../components/About.vue'
import Career from '../components/Career.vue'
import Projects from '../components/Projects.vue'
import Skills from '../components/Skills.vue'
import Contact from '../components/Contact.vue'
import Footer from '../components/Footer.vue'
</script>

<template>
  <Hero />

  <div class="section-bg">
    <About />
  </div>

  <Career />

  <div class="section-bg">
    <Projects />
  </div>

  <Skills />

  <div class="section-bg">
    <Contact />
  </div>

  <Footer />
</template>

<style scoped>
.section-bg {
  position: relative;
  isolation: isolate;
}
.section-bg::before {
  content: "";
  position: absolute;
  inset: 0;
  z-index: -1;
  pointer-events: none;
  background: #f9fafb;
  /* Full-bleed paint without 100vw layout overflow. */
  box-shadow: 0 0 0 100vmax #f9fafb;
  clip-path: inset(0 -100vmax);
}
</style>