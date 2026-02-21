<script setup>
import { computed, ref, onMounted } from "vue";
import { portfolio } from "../data/portfolio";

const mailto = computed(() => `mailto:${portfolio.email}`);

const social = computed(() => [
  { name: "Email", href: mailto.value, type: "email", external: false },
  { name: "LinkedIn", href: portfolio.links?.linkedin ?? "#", type: "linkedin", external: true },
  { name: "GitHub", href: portfolio.links?.github ?? "#", type: "github", external: true },
  { name: "Instagram", href: portfolio.links?.instagram ?? "#", type: "instagram", external: true },
]);

// ── Typing effect ──────────────────────────────────────────────
const fullText = portfolio.headline ?? "Hi, I'm Sreya Ghosh.";
const displayed = ref("");
const showCursor = ref(true);

onMounted(() => {
  let i = 0;
  const type = () => {
    if (i <= fullText.length) {
      displayed.value = fullText.slice(0, i);
      i++;
      setTimeout(type, 60);
    } else {
      // blink cursor for 2 s then hide
      setTimeout(() => (showCursor.value = false), 2000);
    }
  };
  setTimeout(type, 400); // small delay before starting
});
</script>

<template>
  <section id="home" class="relative overflow-hidden">
    <!-- background -->
    <div class="absolute inset-0 -z-10">
      <div class="mx-auto max-w-6xl px-4">
        <div class="mt-6 h-[420px] rounded-[32px] bg-slate-200/60 dark:bg-slate-800/40"></div>
      </div>
    </div>

    <div class="mx-auto max-w-5xl px-4 pt-16 pb-10 md:pt-24">
      <!-- card — fade-in + slide-up on mount -->
      <div
        class="hero-card rounded-3xl border border-slate-200/70 bg-white/75 p-6 shadow-sm backdrop-blur
               dark:border-slate-700/50 dark:bg-slate-900/30 md:p-10"
      >
        <div class="grid gap-10 md:grid-cols-[1.25fr_0.75fr] md:items-center">

          <!-- Left -->
          <div>
            <!-- Typing headline -->
            <h1 class="text-4xl font-semibold leading-tight text-slate-900 dark:text-slate-50 md:text-5xl min-h-[3.5rem]">
              {{ displayed }}<span
                v-if="showCursor"
                class="cursor-blink inline-block w-[3px] h-[1em] align-middle bg-slate-900 dark:bg-slate-50 ml-1 rounded-sm"
              ></span>
            </h1>

            <!-- bio fades in after typing delay -->
            <p class="bio-fade mt-4 max-w-2xl text-base leading-relaxed text-slate-700 dark:text-slate-200">
              {{ portfolio.bio }}
            </p>

            <!-- social icons -->
            <div class="icons-fade mt-6 flex items-center gap-3">
              <a
                v-for="s in social"
                :key="s.name"
                :href="s.href"
                v-bind="s.external ? { target: '_blank', rel: 'noreferrer' } : {}"
                class="social-icon inline-flex h-11 w-11 items-center justify-center rounded-2xl border border-slate-200 bg-white/70
                       text-slate-700 transition-all duration-300
                       hover:scale-110 hover:bg-white hover:shadow-md hover:-translate-y-1
                       dark:border-slate-700 dark:bg-slate-900/30 dark:text-slate-200 dark:hover:bg-slate-800"
                :aria-label="s.name"
                :title="s.name"
              >
                <!-- Email -->
                <svg v-if="s.type==='email'" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="h-5 w-5">
                  <path d="M1.5 6.75A3.75 3.75 0 015.25 3h13.5A3.75 3.75 0 0122.5 6.75v10.5A3.75 3.75 0 0118.75 21H5.25A3.75 3.75 0 011.5 17.25V6.75Zm3.2-.75 7.3 5.2 7.3-5.2H4.7Zm15.8 2.1-7.9 5.6a1.5 1.5 0 01-1.7 0L3 8.1v9.15c0 .414.336.75.75.75h16.5a.75.75 0 00.75-.75V8.1Z"/>
                </svg>
                <!-- LinkedIn -->
                <svg v-else-if="s.type==='linkedin'" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="h-5 w-5">
                  <path d="M4.98 3.5A2.5 2.5 0 105 8.5a2.5 2.5 0 00-.02-5zM3 21h4V9H3v12zM9 9h3.8v1.7h.06c.53-1 1.83-2.05 3.77-2.05C20.4 8.65 21 11 21 14.05V21h-4v-6.1c0-1.45-.03-3.3-2.02-3.3-2.02 0-2.33 1.57-2.33 3.2V21H9V9z"/>
                </svg>
                <!-- GitHub -->
                <svg v-else-if="s.type==='github'" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="h-5 w-5">
                  <path fill-rule="evenodd" d="M12 2C6.477 2 2 6.59 2 12.253c0 4.53 2.865 8.37 6.839 9.727.5.095.682-.223.682-.495 0-.244-.009-.892-.014-1.75-2.782.615-3.369-1.369-3.369-1.369-.454-1.18-1.11-1.494-1.11-1.494-.908-.636.069-.623.069-.623 1.004.073 1.533 1.058 1.533 1.058.892 1.565 2.341 1.113 2.91.851.091-.662.35-1.113.636-1.369-2.22-.26-4.555-1.14-4.555-5.07 0-1.12.39-2.035 1.03-2.753-.103-.26-.447-1.31.098-2.73 0 0 .84-.275 2.75 1.053A9.37 9.37 0 0112 6.844c.85.004 1.705.117 2.504.344 1.909-1.328 2.748-1.053 2.748-1.053.546 1.42.202 2.47.1 2.73.64.718 1.028 1.633 1.028 2.753 0 3.94-2.339 4.807-4.566 5.062.359.317.678.944.678 1.904 0 1.375-.012 2.485-.012 2.823 0 .275.18.596.688.495C19.138 20.62 22 16.78 22 12.253 22 6.59 17.523 2 12 2z" clip-rule="evenodd"/>
                </svg>
                <!-- Instagram -->
                <svg v-else xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="h-5 w-5">
                  <path d="M7.75 2h8.5A5.75 5.75 0 0122 7.75v8.5A5.75 5.75 0 0116.25 22h-8.5A5.75 5.75 0 012 16.25v-8.5A5.75 5.75 0 017.75 2Zm0 2A3.75 3.75 0 004 7.75v8.5A3.75 3.75 0 007.75 20h8.5A3.75 3.75 0 0020 16.25v-8.5A3.75 3.75 0 0016.25 4h-8.5ZM12 7a5 5 0 110 10 5 5 0 010-10Zm0 2a3 3 0 100 6 3 3 0 000-6Zm5.25-.75a.75.75 0 110 1.5.75.75 0 010-1.5Z"/>
                </svg>
              </a>
            </div>
          </div>

          <!-- Right: photo -->
          <div class="photo-fade flex justify-center md:justify-end">
            <div
              class="relative h-56 w-56 overflow-hidden rounded-full border border-slate-200 bg-white/70 shadow-sm
                     transition-transform duration-500 hover:scale-105
                     dark:border-slate-700 dark:bg-slate-900/20 md:h-64 md:w-64"
            >
              <img
                v-if="portfolio.photo"
                :src="portfolio.photo"
                alt="Sreya Ghosh"
                class="h-full w-full object-cover"
              />
              <div v-else class="grid h-full w-full place-items-center text-sm text-slate-500 dark:text-slate-300">
                Add photo in /public
              </div>
            </div>
          </div>

        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
/* ── Card entrance ────────────────────────────────────── */
.hero-card {
  animation: slideUp 0.7s cubic-bezier(0.22, 1, 0.36, 1) both;
}

@keyframes slideUp {
  from { opacity: 0; transform: translateY(32px); }
  to   { opacity: 1; transform: translateY(0); }
}

/* ── Bio fade (delayed) ───────────────────────────────── */
.bio-fade {
  animation: fadeIn 0.6s ease both;
  animation-delay: 1s;
  opacity: 0;
  animation-fill-mode: forwards;
}

/* ── Icons fade (more delayed) ───────────────────────── */
.icons-fade {
  animation: fadeIn 0.6s ease both;
  animation-delay: 1.4s;
  opacity: 0;
  animation-fill-mode: forwards;
}

/* ── Photo fade ───────────────────────────────────────── */
.photo-fade {
  animation: fadeInRight 0.7s cubic-bezier(0.22, 1, 0.36, 1) both;
  animation-delay: 0.2s;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(8px); }
  to   { opacity: 1; transform: translateY(0); }
}

@keyframes fadeInRight {
  from { opacity: 0; transform: translateX(24px); }
  to   { opacity: 1; transform: translateX(0); }
}

/* ── Cursor blink ─────────────────────────────────────── */
.cursor-blink {
  animation: blink 0.8s step-end infinite;
}

@keyframes blink {
  0%, 100% { opacity: 1; }
  50%       { opacity: 0; }
}
</style>