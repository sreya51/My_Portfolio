<script setup>
import { computed } from "vue";
import { portfolio } from "../data/portfolio";
import Reveal from "./Reveal.vue";

const title = computed(() => portfolio.aboutTitle || "Defining the Future of Data Products.");
const figure = computed(() => portfolio.aboutFigure || "/figure.jpeg");
const paragraphs = computed(() =>
  (portfolio.aboutText ||
    "Write your about text in portfolio.js (aboutText)."
  ).split("\n\n").filter(Boolean)
);
</script>

<template>
  <section id="about" class="mx-auto max-w-5xl px-4 pt-14">
    <Reveal :delay="0">
      <div
        class="rounded-3xl border border-slate-200/70 bg-white/75 p-6 shadow-sm backdrop-blur
               dark:border-slate-700/50 dark:bg-slate-900/30 md:p-10"
      >
        <div class="grid gap-10 md:grid-cols-[0.9fr_1.1fr] md:items-start">

          <!-- LEFT: FIGURE -->
          <Reveal :delay="100">
            <figure class="space-y-3">
              <div
                class="overflow-hidden rounded-3xl border border-slate-200 bg-white/70 shadow-sm
                       dark:border-slate-700 dark:bg-slate-900/20"
              >
                <img
                  :src="figure"
                  alt="About figure"
                  class="h-[320px] w-full object-cover md:h-[420px]
                         transition-transform duration-700 ease-out hover:scale-105"
                  loading="lazy"
                />
              </div>

              <figcaption class="flex items-center justify-between text-xs text-slate-500 dark:text-slate-300">
                <span class="font-medium tracking-wide">Fig. 01</span>
                <span class="opacity-80">Studio-inspired mood</span>
              </figcaption>
            </figure>
          </Reveal>

          <!-- RIGHT: ABOUT TEXT -->
          <Reveal :delay="200">
            <div>
              <p class="text-xs font-semibold tracking-[0.25em] text-slate-500 dark:text-slate-300">
                ABOUT
              </p>

              <h2 class="mt-3 text-3xl font-semibold leading-tight text-slate-900 dark:text-slate-50 md:text-4xl">
                {{ title }}
              </h2>

              <div class="mt-5 space-y-4 text-[15px] leading-relaxed text-slate-700 dark:text-slate-200">
                <Reveal
                  v-for="(p, i) in paragraphs"
                  :key="i"
                  :delay="300 + i * 100"
                >
                  <p>{{ p }}</p>
                </Reveal>
              </div>
            </div>
          </Reveal>

        </div>
      </div>
    </Reveal>
  </section>
</template>