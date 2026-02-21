<script setup>
import { portfolio } from "../data/portfolio";

const getTime = (e) => {
  if (e.start && e.end) return `${e.start} — ${e.end}`;
  if (e.year) return e.year;
  return "";
};
</script>

<template>
  <section id="education" class="mx-auto max-w-5xl px-4 pt-14">
    <div
      class="rounded-3xl border border-slate-200/70 bg-white/75 p-8 shadow-sm backdrop-blur
             dark:border-slate-700/50 dark:bg-slate-900/30"
    >
      <h2 class="text-xl font-semibold text-slate-900 dark:text-slate-50">
        Education
      </h2>

      <ol class="mt-6 space-y-5 border-l border-slate-200 pl-6 dark:border-slate-700">
        <li
          v-for="(e, idx) in portfolio.education"
          :key="e.title + idx"
          class="relative"
        >
          <!-- timeline dot -->
          <span
            class="absolute -left-[10px] top-2 h-3 w-3 rounded-full bg-slate-900 dark:bg-slate-50"
          ></span>

          <!-- card -->
          <div
            class="rounded-2xl border border-slate-200/70 bg-slate-50/70 p-4
                   dark:border-slate-700/50 dark:bg-slate-900/40"
          >
            <p class="text-xs text-slate-500 dark:text-slate-300">
              {{ getTime(e) }}
            </p>

            <p class="mt-1 font-semibold text-slate-900 dark:text-slate-50">
              {{ e.title }}
            </p>

            <p class="text-sm text-slate-700 dark:text-slate-200">
              {{ e.institution }}
            </p>

            <p v-if="e.cgpa" class="mt-1 text-xs text-slate-600 dark:text-slate-300">
              {{ e.cgpa }}
            </p>
          </div>
        </li>
      </ol>
    </div>
  </section>
</template>
