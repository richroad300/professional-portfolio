<script setup>
import Header from './components/Header.vue'
import TopButton from './components/TopButton.vue'
import Home from './pages/Home.vue'
</script>

<template>
  <div class="app">
    <Header />
    <Home />
    <TopButton />
  </div>
</template>

<style>
*, *::before, *::after {
  box-sizing: border-box;
}
body {
  margin: 0;
}
html {
  scroll-behavior: smooth;
}
.app {
  max-width: 1200px;
  margin: 0 auto;
  padding: 40px;
  color: #111827;
  font-family:
    -apple-system,
    BlinkMacSystemFont,
    "Pretendard",
    "Segoe UI",
    sans-serif;
}

@media (max-width: 768px) {
  .app {
    padding: 24px;
  }
}

/* Allow flex/grid children to shrink without widening the viewport. */
#app .hero-left,
#app .hero-right,
#app .info,
#app .right-menu,
#app .project-card,
#app .skill-card,
#app .contact-card,
#app .career-item > *,
#app .project-info dd {
  min-width: 0;
}
#app .hero-right { max-width: 100%; }
#app .hero-item strong,
#app .contact-card strong,
#app .project-info dd,
#app .site-link {
  overflow-wrap: anywhere;
}
#app .project-list { grid-template-columns: repeat(2, minmax(0, 1fr)); }
#app .skill-list,
#app .contact-list { grid-template-columns: repeat(3, minmax(0, 1fr)); }
#app .project-info div { grid-template-columns: 70px minmax(0, 1fr); }
#app .career-item { grid-template-columns: 180px minmax(0, 1fr); }
#app .project-head,
#app .nav,
#app .actions { flex-wrap: wrap; }
@media (min-width: 769px) and (max-width: 1024px) {
  #app .hero { gap: 32px; }
  #app .hero-right { width: 36%; }
  #app .hero-card { padding: 28px; }
  #app .skill-list,
  #app .contact-list { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}
@media (max-width: 768px) {
  #app .project-list,
  #app .skill-list,
  #app .contact-list,
  #app .career-item { grid-template-columns: minmax(0, 1fr); }
  #app .right-menu { width: 100%; }
  #app .experience { min-width: 0; }
}
@media (max-width: 480px) {
  .app { padding: 16px; }
  #app .project-card,
  #app .skill-card,
  #app .contact-card,
  #app .hero-card { padding: 20px; }
}
</style>