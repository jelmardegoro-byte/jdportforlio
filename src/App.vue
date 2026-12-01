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

<template>
  <div>
    <Transition name="fade">
      <PageLoader v-if="isAppLoading" />
    </Transition>

    <RouterView />
  </div>
</template>


