<script setup>
import { ref, onMounted, onBeforeUnmount } from "vue";

const props = defineProps({
  delay: { type: Number, default: 0 },
});

const el = ref(null);
const shown = ref(false);
let observer = null;

onMounted(() => {
  observer = new IntersectionObserver(
    ([entry]) => {
      if (entry.isIntersecting) {
        shown.value = true;
        observer?.disconnect();
        observer = null;
      }
    },
    { threshold: 0.12 }
  );

  if (el.value) observer.observe(el.value);
});

onBeforeUnmount(() => {
  observer?.disconnect();
});
</script>

<template>
  <div
    ref="el"
    class="transition-all duration-700 will-change-transform"
    :style="{
      transitionDelay: props.delay + 'ms',
      opacity: shown ? 1 : 0,
      transform: shown ? 'translateY(0px)' : 'translateY(16px)',
    }"
  >
    <slot />
  </div>
</template>