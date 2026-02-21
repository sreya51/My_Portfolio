<script setup>
import { computed, ref, onMounted } from "vue";
import { portfolio } from "../data/portfolio";
import Reveal from "./Reveal.vue";

const name = ref("");
const email = ref("");
const subject = "Portfolio Contact";
const message = ref("");

const mailto = computed(() => {
  const to = portfolio.email;
  const body = `Name: ${name.value}\nEmail: ${email.value}\n\n${message.value}`;
  const params = new URLSearchParams({ subject, body });
  return `mailto:${to}?${params.toString()}`;
});

const socials = computed(() => [
  { label: "LinkedIn", href: portfolio.links.linkedin, type: "linkedin" },
  { label: "GitHub", href: portfolio.links.github, type: "github" },
  { label: "Instagram", href: portfolio.links.instagram, type: "instagram" },
]);

// --- Typewriter ---
const headingFull = "Let's build something meaningful.";
const descFull = "Want to collaborate, discuss product ideas, or research? Send a message — it will open your email app with everything filled in.";

const headingText = ref("");
const descText = ref("");
const showDescCursor = ref(false);
const headingDone = ref(false);

function typeWriter(text, target, speed, onDone) {
  let i = 0;
  const interval = setInterval(() => {
    target.value += text[i];
    i++;
    if (i >= text.length) {
      clearInterval(interval);
      if (onDone) onDone();
    }
  }, speed);
}

onMounted(() => {
  // Heading starts after 400ms, types at 38ms/char
  setTimeout(() => {
    typeWriter(headingFull, headingText, 38, () => {
      headingDone.value = true;
      // Description starts 300ms after heading finishes, types at 18ms/char
      setTimeout(() => {
        showDescCursor.value = true;
        typeWriter(descFull, descText, 18, () => {
          showDescCursor.value = false;
        });
      }, 300);
    });
  }, 400);
});
</script>

<template>
  <Reveal :delay="0">
    <section id="contact" class="relative mx-auto max-w-5xl px-4 pt-14 pb-16">

      <div
        class="rounded-3xl border border-slate-200/70 bg-white/75 p-6 shadow-sm backdrop-blur
               dark:border-slate-700/50 dark:bg-slate-900/30 md:p-10"
        v-motion
        :initial="{ opacity: 0, y: 20 }"
        :enter="{ opacity: 1, y: 0, transition: { duration: 500 } }"
      >
        <div class="grid gap-10 md:grid-cols-[1fr_1.05fr] md:items-start">

          <!-- LEFT -->
          <div>
            <p class="text-xs font-semibold tracking-[0.25em] text-slate-500 dark:text-slate-300">
              CONTACT
            </p>

            <!-- Heading with typewriter -->
            <h2 class="mt-3 min-h-[2.5em] text-3xl font-semibold leading-tight text-slate-900 dark:text-slate-50 md:text-4xl">
              {{ headingText }}<span class="cursor" :class="{ invisible: headingDone }">|</span>
            </h2>

            <!-- Description with typewriter -->
            <p class="mt-4 min-h-[4em] text-[15px] leading-relaxed text-slate-700 dark:text-slate-200">
              {{ descText }}<span class="cursor" :class="{ invisible: !showDescCursor }">|</span>
            </p>

            <!-- Contact cards -->
            <div class="mt-6 space-y-4">
              <div class="rounded-2xl border border-slate-200/70 bg-slate-50/70 p-4 dark:border-slate-700/50 dark:bg-slate-900/40">
                <p class="text-xs font-semibold text-slate-500 dark:text-slate-300">Email</p>
                <a
                  class="mt-1 inline-block font-semibold text-slate-900 hover:opacity-70 transition-opacity dark:text-slate-50"
                  :href="`mailto:${portfolio.email}`"
                >
                  {{ portfolio.email }}
                </a>
              </div>

              <div class="rounded-2xl border border-slate-200/70 bg-slate-50/70 p-4 dark:border-slate-700/50 dark:bg-slate-900/40">
                <p class="text-xs font-semibold text-slate-500 dark:text-slate-300">Social</p>
                <div class="mt-3 flex flex-wrap gap-2">
                  <a
                    v-for="s in socials"
                    :key="s.label"
                    :href="s.href"
                    target="_blank"
                    rel="noreferrer"
                    class="group inline-flex items-center gap-2 rounded-xl border border-slate-200 bg-white/70 px-3 py-2 text-sm
                           text-slate-700 transition-colors hover:bg-white hover:shadow-sm
                           dark:border-slate-700 dark:bg-slate-900/30 dark:text-slate-200 dark:hover:bg-slate-900/50"
                  >
                    <span class="inline-flex h-7 w-7 items-center justify-center rounded-lg bg-slate-100 text-slate-700 dark:bg-slate-800 dark:text-slate-200">
                      <svg v-if="s.type==='linkedin'" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="h-4 w-4">
                        <path d="M4.98 3.5A2.5 2.5 0 105 8.5a2.5 2.5 0 00-.02-5zM3 21h4V9H3v12zM9 9h3.8v1.7h.06c.53-1 1.83-2.05 3.77-2.05C20.4 8.65 21 11 21 14.05V21h-4v-6.1c0-1.45-.03-3.3-2.02-3.3-2.02 0-2.33 1.57-2.33 3.2V21H9V9z"/>
                      </svg>
                      <svg v-else-if="s.type==='github'" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="h-4 w-4">
                        <path fill-rule="evenodd" d="M12 2C6.477 2 2 6.59 2 12.253c0 4.53 2.865 8.37 6.839 9.727.5.095.682-.223.682-.495 0-.244-.009-.892-.014-1.75-2.782.615-3.369-1.369-3.369-1.369-.454-1.18-1.11-1.494-1.11-1.494-.908-.636.069-.623.069-.623 1.004.073 1.533 1.058 1.533 1.058.892 1.565 2.341 1.113 2.91.851.091-.662.35-1.113.636-1.369-2.22-.26-4.555-1.14-4.555-5.07 0-1.12.39-2.035 1.03-2.753-.103-.26-.447-1.31.098-2.73 0 0 .84-.275 2.75 1.053A9.37 9.37 0 0112 6.844c.85.004 1.705.117 2.504.344 1.909-1.328 2.748-1.053 2.748-1.053.546 1.42.202 2.47.1 2.73.64.718 1.028 1.633 1.028 2.753 0 3.94-2.339 4.807-4.566 5.062.359.317.678.944.678 1.904 0 1.375-.012 2.485-.012 2.823 0 .275.18.596.688.495C19.138 20.62 22 16.78 22 12.253 22 6.59 17.523 2 12 2z" clip-rule="evenodd"/>
                      </svg>
                      <svg v-else xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="h-4 w-4">
                        <path d="M7.75 2h8.5A5.75 5.75 0 0122 7.75v8.5A5.75 5.75 0 0116.25 22h-8.5A5.75 5.75 0 012 16.25v-8.5A5.75 5.75 0 017.75 2Zm0 2A3.75 3.75 0 004 7.75v8.5A3.75 3.75 0 007.75 20h8.5A3.75 3.75 0 0020 16.25v-8.5A3.75 3.75 0 0016.25 4h-8.5ZM12 7a5 5 0 110 10 5 5 0 010-10Zm0 2a3 3 0 100 6 3 3 0 000-6Zm5.25-.75a.75.75 0 110 1.5.75.75 0 010-1.5Z"/>
                      </svg>
                    </span>
                    <span class="font-medium">{{ s.label }}</span>
                  </a>
                </div>
              </div>
            </div>
          </div>

          <!-- RIGHT: FORM CARD -->
          <div class="rounded-3xl border border-slate-200/70 bg-slate-50/70 p-6 shadow-sm dark:border-slate-700/50 dark:bg-slate-900/40 md:p-8">
            <p class="text-xs font-semibold tracking-[0.25em] text-slate-500 dark:text-slate-300">
              GET IN TOUCH
            </p>

            <div class="mt-5 space-y-4">
              <input v-model="name" type="text" placeholder="Your name" class="field" />
              <input v-model="email" type="email" placeholder="Your email" class="field" />

              <textarea v-model="message" rows="5" placeholder="Message" class="field"></textarea>

              <a
                :href="mailto"
                class="inline-flex w-full items-center justify-center rounded-2xl
                       bg-slate-900 px-5 py-3 text-sm font-semibold text-white
                       transition-opacity hover:opacity-80 active:scale-[0.99]
                       dark:bg-slate-50 dark:text-slate-900"
              >
                Send Message
              </a>


            </div>
          </div>

        </div>
      </div>
    </section>
  </Reveal>
</template>

<style scoped>
/* Blinking cursor */
.cursor {
  display: inline-block;
  margin-left: 1px;
  animation: blink 0.75s step-end infinite;
}
.cursor.invisible {
  visibility: hidden;
}
@keyframes blink {
  0%, 100% { opacity: 1; }
  50%       { opacity: 0; }
}

.field {
  width: 100%;
  border-radius: 1rem;
  border: 1px solid rgba(226, 232, 240, 0.9);
  background: rgba(255, 255, 255, 0.7);
  padding: 0.75rem 1rem;
  font-size: 0.875rem;
  color: rgb(30 41 59);
  outline: none;
  transition: box-shadow 0.2s ease, border-color 0.2s ease;
}
.field:focus {
  box-shadow: 0 0 0 3px rgba(203, 213, 225, 0.7);
  border-color: rgba(148, 163, 184, 0.9);
}
:global(.dark) .field {
  border-color: rgba(51, 65, 85, 0.9);
  background: rgba(2, 6, 23, 0.35);
  color: rgb(241 245 249);
}
:global(.dark) .field:focus {
  box-shadow: 0 0 0 3px rgba(30, 41, 59, 0.75);
  border-color: rgba(71, 85, 105, 0.9);
}
</style>