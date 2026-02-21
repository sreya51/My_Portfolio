<script setup>
import { ref, onMounted, onUnmounted } from "vue";

const open = ref(false);
const isDark = ref(false);
const scrolled = ref(false); // for shadow on scroll

const links = [
  { label: "About", href: "#about" },
  { label: "Skills", href: "#skills" },
  { label: "Projects", href: "#projects" },
  { label: "Education", href: "#education" },
  { label: "Contact", href: "#contact" },
];

function applyTheme(dark) {
  const root = document.documentElement;
  root.classList.toggle("dark", dark);
  localStorage.setItem("theme", dark ? "dark" : "light");
  isDark.value = dark;
}

function onScroll() {
  scrolled.value = window.scrollY > 10;
}

onMounted(() => {
  const saved = localStorage.getItem("theme");
  applyTheme(saved === "dark");
  window.addEventListener("scroll", onScroll, { passive: true });
});

onUnmounted(() => {
  window.removeEventListener("scroll", onScroll);
});
</script>

<template>
  <header
    class="sticky top-0 z-50 border-b border-slate-200/70 bg-white/70 backdrop-blur
           dark:border-slate-700/60 dark:bg-slate-950/50 transition-shadow duration-300"
    :class="scrolled ? 'shadow-md shadow-slate-900/5 dark:shadow-black/20' : 'shadow-none'"
  >
    <nav class="mx-auto flex max-w-5xl items-center justify-between px-4 py-4">

      <!-- Signature Logo — subtle float on hover -->
      <a
        href="#home"
        class="signature-logo select-none text-3xl leading-none text-slate-900
               transition-all duration-300 hover:opacity-80 hover:-translate-y-[2px]
               dark:text-slate-100 sm:text-4xl"
        @click="open = false"
      >
        Sreya Ghosh
      </a>

      <!-- Desktop links -->
      <div class="hidden items-center gap-2 md:flex">
        <a
          v-for="l in links"
          :key="l.href"
          :href="l.href"
          class="nav-link relative rounded-xl px-3 py-2 text-sm font-medium text-slate-600
                 transition-colors duration-200
                 hover:text-slate-900
                 dark:text-slate-300 dark:hover:text-slate-50"
        >
          {{ l.label }}
          <!-- animated underline -->
          <span class="nav-underline absolute bottom-1 left-3 right-3 h-[2px] rounded-full
                       bg-slate-900 dark:bg-slate-50 scale-x-0 origin-left
                       transition-transform duration-300"></span>
        </a>

        <button
          class="ml-2 inline-flex items-center gap-2 rounded-xl border border-slate-300/70 bg-white/60 px-4 py-2 text-sm font-medium
                 text-slate-800 shadow-sm transition-all duration-200
                 hover:bg-white hover:shadow hover:scale-105
                 dark:border-slate-700/70 dark:bg-slate-900/30 dark:text-slate-100 dark:hover:bg-slate-900/50"
          @click="applyTheme(!isDark)"
        >
          <span
            class="h-2 w-2 rounded-full transition-colors duration-300"
            :class="isDark ? 'bg-slate-200' : 'bg-slate-800'"
          ></span>
          {{ isDark ? "Light" : "Dark" }}
        </button>
      </div>

      <!-- Mobile menu button -->
      <button
        class="md:hidden rounded-xl border border-slate-300/70 px-3 py-2 text-sm font-medium text-slate-700
               transition-all duration-200 hover:bg-slate-100 hover:scale-105
               dark:border-slate-700/70 dark:text-slate-200 dark:hover:bg-slate-900/40"
        @click="open = !open"
      >
        <span class="hamburger-icon block" :class="open ? 'open' : ''">
          <span></span><span></span><span></span>
        </span>
      </button>
    </nav>

    <!-- Mobile dropdown — slide down -->
    <Transition name="mobile-menu">
      <div v-if="open" class="md:hidden border-t border-slate-200/70 dark:border-slate-700/60 overflow-hidden">
        <div class="mx-auto flex max-w-5xl flex-col gap-2 px-4 py-3">
          <a
            v-for="l in links"
            :key="l.href"
            :href="l.href"
            class="rounded-xl px-3 py-2 text-sm font-medium text-slate-700
                   transition-all duration-200 hover:bg-slate-100 hover:translate-x-1 hover:text-slate-900
                   dark:text-slate-200 dark:hover:bg-slate-900/40 dark:hover:text-slate-50"
            @click="open = false"
          >
            {{ l.label }}
          </a>

          <button
            class="mt-1 w-fit inline-flex items-center gap-2 rounded-xl border border-slate-300/70 bg-white/60 px-4 py-2 text-sm font-medium
                   text-slate-800 shadow-sm transition-all duration-200 hover:bg-white hover:shadow
                   dark:border-slate-700/70 dark:bg-slate-900/30 dark:text-slate-100 dark:hover:bg-slate-900/50"
            @click="applyTheme(!isDark)"
          >
            <span class="h-2 w-2 rounded-full" :class="isDark ? 'bg-slate-200' : 'bg-slate-800'"></span>
            {{ isDark ? "Light" : "Dark" }}
          </button>
        </div>
      </div>
    </Transition>
  </header>
</template>

<style scoped>
/* ── Navbar slide-down entrance ───────────────────────── */
header {
  animation: navSlideDown 0.5s cubic-bezier(0.22, 1, 0.36, 1) both;
}

@keyframes navSlideDown {
  from { opacity: 0; transform: translateY(-100%); }
  to   { opacity: 1; transform: translateY(0); }
}

/* ── Underline hover on nav links ─────────────────────── */
.nav-link:hover .nav-underline {
  transform: scaleX(1);
}

/* ── Mobile menu slide transition ─────────────────────── */
.mobile-menu-enter-active,
.mobile-menu-leave-active {
  transition: max-height 0.3s ease, opacity 0.3s ease;
  max-height: 300px;
}
.mobile-menu-enter-from,
.mobile-menu-leave-to {
  max-height: 0;
  opacity: 0;
}

/* ── Hamburger icon → X animation ────────────────────── */
.hamburger-icon {
  display: flex;
  flex-direction: column;
  gap: 4px;
  width: 18px;
}
.hamburger-icon span {
  display: block;
  height: 2px;
  background: currentColor;
  border-radius: 2px;
  transition: transform 0.3s ease, opacity 0.3s ease;
  transform-origin: center;
}
.hamburger-icon.open span:nth-child(1) { transform: translateY(6px) rotate(45deg); }
.hamburger-icon.open span:nth-child(2) { opacity: 0; }
.hamburger-icon.open span:nth-child(3) { transform: translateY(-6px) rotate(-45deg); }
</style>