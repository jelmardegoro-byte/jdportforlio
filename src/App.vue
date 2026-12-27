<script setup>
import { ref } from "vue";
import { useRouter, RouterView } from "vue-router";
import PageLoader from "@/components/PageLoader.vue";

const isAppLoading = ref(true);
const router = useRouter();

// Disable automatic browser scroll restoration on refresh when no hash is present
if (typeof window !== "undefined") {
  if ("scrollRestoration" in history) {
    history.scrollRestoration = "manual";
  }
  if (!window.location.hash) {
    window.scrollTo(0, 0);
  }
}

router.isReady().then(() => {
  setTimeout(() => {
    isAppLoading.value = false;
    const hash = window.location.hash;
    if (hash) {
      const target = document.querySelector(hash);
      if (target) {
        target.scrollIntoView({ behavior: "smooth" });
      }
    } else {
      window.scrollTo(0, 0);
    }
  }, 650);
});
</script>

<style>
/* Focus-visible states for better accessibility */
*:focus-visible {
  outline: 2px solid #d63384 !important;
  outline-offset: 2px;
}

/* Reduce motion for reduced-preference */
@media (prefers-reduced-motion: reduce) {
  * {
    transition: none !important;
  }
}
</style>

<template>
  <div>
    <Transition name="fade">
      <PageLoader v-if="isAppLoading" />
    </Transition>

    <RouterView />
  </div>
</template>


