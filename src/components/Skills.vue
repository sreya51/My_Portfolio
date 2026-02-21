<script setup>
import { ref, onMounted } from "vue";
import { portfolio } from "../data/portfolio";
import Reveal from "./Reveal.vue";

const badgeClass = (lvl) => {
  if (lvl === "Research") return "bg-slate-900 text-white dark:bg-slate-50 dark:text-slate-900";
  if (lvl === "Intermediate") return "bg-slate-100 text-slate-800 dark:bg-slate-900/40 dark:text-slate-100";
  return "bg-white/70 text-slate-700 border border-slate-200 dark:bg-slate-900/20 dark:text-slate-200 dark:border-slate-700";
};

const progressWidth = (lvl) => {
  if (lvl === "Research")     return "92%";
  if (lvl === "Intermediate") return "75%";
  return "55%";
};

// Trigger bar animation after mount (slight delay so Reveal is visible)
const animate = ref(false);
onMounted(() => {
  setTimeout(() => (animate.value = true), 300);
});
</script>

<template>
  <Reveal :delay="0">
    <section id="skills" class="mx-auto max-w-5xl px-4 pt-14">
      <div
        class="rounded-3xl border border-slate-200/70 bg-white/75 p-6 shadow-sm backdrop-blur
               dark:border-slate-700/50 dark:bg-slate-900/30 md:p-10"
      >
        <p class="text-xs font-semibold tracking-[0.25em] text-slate-500 dark:text-slate-300">
          SKILLS
        </p>
        <h2 class="mt-3 text-3xl font-semibold text-slate-900 dark:text-slate-50 md:text-4xl">
          Data Science Skills & Tools
        </h2>

        <!-- Skills grid -->
        <div class="mt-8 grid gap-4 sm:grid-cols-2">
          <div
            v-for="(s, i) in (portfolio.skills || [])"
            :key="s.name"
            class="skill-card rounded-2xl border border-slate-200/70 bg-slate-50/60 p-4
                   transition-all duration-300
                   hover:bg-white hover:shadow-md hover:-translate-y-1
                   dark:border-slate-700/50 dark:bg-slate-900/40 dark:hover:bg-slate-900/55"
            :style="{ animationDelay: `${i * 80}ms` }"
          >
            <div class="flex items-center justify-between gap-3">
              <p class="font-semibold text-slate-900 dark:text-slate-50">{{ s.name }}</p>
              <span class="rounded-full px-3 py-1 text-xs font-semibold" :class="badgeClass(s.level)">
                {{ s.level }}
              </span>
            </div>

            <!-- Animated progress bar -->
            <div class="mt-3 h-2 w-full rounded-full bg-slate-200/70 dark:bg-slate-700/50 overflow-hidden">
              <div
                class="h-2 rounded-full bg-slate-900/80 dark:bg-slate-50/80 transition-all duration-700 ease-out"
                :style="{
                  width: animate ? progressWidth(s.level) : '0%',
                  transitionDelay: `${i * 80 + 200}ms`
                }"
              ></div>
            </div>
          </div>
        </div>

        <!-- Tools -->
        <div class="mt-10">
          <h3 class="text-sm font-semibold text-slate-700 dark:text-slate-200">
            Tools I use
          </h3>

          <div class="mt-4 flex flex-wrap gap-2">
            <span
              v-for="(t, i) in (portfolio.tools || [])"
              :key="t"
              class="tool-chip rounded-full border border-slate-200/80 bg-white/70 px-3 py-1 text-xs text-slate-700
                     transition-all duration-200
                     hover:bg-slate-900 hover:text-white hover:border-slate-900
                     dark:border-slate-700/60 dark:bg-slate-900/30 dark:text-slate-200
                     dark:hover:bg-slate-50 dark:hover:text-slate-900"
              :style="{ animationDelay: `${i * 50}ms` }"
            >
              {{ t }}
            </span>
          </div>
        </div>
      </div>
    </section>
  </Reveal>
</template>

<style scoped>
/* ── Skill card stagger entrance ──────────────────────── */
.skill-card {
  animation: cardPop 0.5s cubic-bezier(0.22, 1, 0.36, 1) both;
}

@keyframes cardPop {
  from { opacity: 0; transform: translateY(16px) scale(0.97); }
  to   { opacity: 1; transform: translateY(0)   scale(1); }
}

/* ── Tool chip entrance ───────────────────────────────── */
.tool-chip {
  animation: chipFade 0.4s ease both;
}

@keyframes chipFade {
  from { opacity: 0; transform: scale(0.85); }
  to   { opacity: 1; transform: scale(1); }
}
</style>