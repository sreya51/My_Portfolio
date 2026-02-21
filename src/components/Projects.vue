<script setup>
import { portfolio } from "../data/portfolio";
import Reveal from "./Reveal.vue";
</script>

<template>
  <section id="projects" class="mx-auto max-w-5xl px-4 pt-14">
    <Reveal :delay="0">
      <div class="rounded-3xl border border-espresso/15 bg-white/60 p-8 backdrop-blur dark:border-peony/15 dark:bg-zinc-900/20">

        <h2 class="text-xl font-semibold">Projects</h2>

        <div class="mt-6 grid gap-4 md:grid-cols-3">
          <Reveal
            v-for="(p, i) in portfolio.projects"
            :key="p.title"
            :delay="i * 100"
          >
            <a
              :href="p.link"
              target="_blank"
              class="project-card group relative block overflow-hidden rounded-3xl bg-peony/35 p-5
                     ring-1 ring-espresso/10 transition-all duration-300
                     hover:-translate-y-2 hover:shadow-xl hover:ring-espresso/25
                     dark:bg-espresso/35 dark:ring-peony/10 dark:hover:ring-peony/25"
              :style="{ animationDelay: `${i * 120}ms` }"
            >
              <!-- Shine sweep on hover -->
              <span class="shine pointer-events-none absolute inset-0 rounded-3xl"></span>

              <h3 class="font-semibold transition-colors duration-200 group-hover:text-slate-900 dark:group-hover:text-slate-50">
                {{ p.title }}
              </h3>
              <p class="mt-2 text-sm opacity-80">{{ p.desc }}</p>

              <div class="mt-4 flex flex-wrap gap-2">
                <span
                  v-for="t in p.tags"
                  :key="t"
                  class="rounded-xl border border-espresso/15 bg-white/50 px-2 py-1 text-xs
                         transition-colors duration-200 group-hover:bg-white/70
                         dark:border-peony/15 dark:bg-zinc-900/30"
                >
                  {{ t }}
                </span>
              </div>

              <p class="mt-4 text-xs opacity-70 transition-all duration-200 group-hover:opacity-100 group-hover:translate-x-1">
                Open →
              </p>
            </a>
          </Reveal>
        </div>

      </div>
    </Reveal>
  </section>
</template>

<style scoped>
/* ── Card entrance ────────────────────────────────────── */
.project-card {
  animation: cardRise 0.55s cubic-bezier(0.22, 1, 0.36, 1) both;
}

@keyframes cardRise {
  from { opacity: 0; transform: translateY(24px) scale(0.96); }
  to   { opacity: 1; transform: translateY(0)    scale(1); }
}

/* ── Shine sweep effect ───────────────────────────────── */
.shine::after {
  content: "";
  position: absolute;
  top: 0; left: -75%;
  width: 50%;
  height: 100%;
  background: linear-gradient(
    120deg,
    transparent 30%,
    rgba(255, 255, 255, 0.25) 50%,
    transparent 70%
  );
  transform: skewX(-20deg);
  transition: none;
}

.project-card:hover .shine::after {
  animation: shineSweep 0.55s ease forwards;
}

@keyframes shineSweep {
  from { left: -75%; }
  to   { left: 130%; }
}
</style>