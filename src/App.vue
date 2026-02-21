<script setup>
import { computed } from "vue";

import Navbar from "./components/Navbar.vue";
import Hero from "./components/Hero.vue";
import About from "./components/About.vue";
import Skills from "./components/Skills.vue";
import Projects from "./components/Projects.vue";
import Education from "./components/Education.vue";
import Contact from "./components/Contact.vue";

const year = computed(() => new Date().getFullYear());
</script>

<template>
  <Navbar />

  <!-- Keep content aligned; sections already use max-w-5xl -->
  <main class="pb-16">
    <!-- consistent section spacing -->
    <Hero />

    <div class="space-y-14">
      <About />
      <Skills />
      <Projects />
      <Education />
      <Contact />
    </div>
  </main>

  <footer class="mx-auto max-w-5xl px-4 pb-10 text-sm text-slate-600 dark:text-slate-300">
    © {{ year }} Sreya Ghosh
  </footer>
</template>