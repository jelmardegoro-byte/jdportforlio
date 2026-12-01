<template>
  <div
    class="relative min-h-screen overflow-hidden bg-[#0a1628] flex items-center justify-center"
  >
    <!-- Background Image -->
    <img
      src="@/assets/bg-header.png"
      class="absolute inset-0 z-0 object-cover object-center w-full h-full"
      alt="background"
    />

    <!-- Dark Overlay -->
    <div class="absolute inset-0 z-0 bg-[#0a1628]/70"></div>

    <!-- Subtle blue radial glow -->
    <div
      class="absolute inset-0 z-0 pointer-events-none"
      style="background: radial-gradient(ellipse at center, rgba(59,130,246,0.14) 0%, transparent 65%);"
    ></div>

    <!-- Content -->
    <div class="z-10 relative flex flex-col items-center text-center px-6 max-w-2xl mx-auto">

      <!-- Error label -->
      <span
        class="text-[11px] font-semibold tracking-[0.28em] text-[#3b82f6] uppercase mb-6 block"
      >
        PAGE NOT FOUND
      </span>

      <!-- Big decorative number -->
      <p
        class="font-sans text-[120px] sm:text-[160px] font-extrabold leading-none text-white/10 select-none mb-0 -mt-4"
      >
        404
      </p>

      <!-- Headline -->
      <h1
        class="font-sans text-3xl sm:text-4xl md:text-5xl text-white font-extrabold leading-tight tracking-tight -mt-6 mb-4"
      >
        Oops! Page not found.
      </h1>

      <!-- Subtext -->
      <p class="text-[#94a3b8] text-sm sm:text-base font-sans max-w-md leading-relaxed mb-10">
        The page you're looking for doesn't exist or has been moved.
      </p>

      <!-- CTA Button -->
      <router-link to="/">
        <button
          class="px-8 py-3.5 rounded-full bg-[#3b82f6] hover:bg-[#2563eb] text-white font-semibold text-sm sm:text-base transition-all duration-200 shadow-lg shadow-blue-900/30 hover:scale-105 active:scale-95"
        >
          Back to Portfolio
        </button>
      </router-link>

    </div>
  </div>
</template>

<script>
import { defineComponent } from "vue";

export default defineComponent({
  name: "ErrorView",
});
</script>
