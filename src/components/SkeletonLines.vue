<script setup>
defineProps({ lines: { type: Number, default: 3 } });
</script>

<template>
  <div class="skeleton-lines" role="status" aria-label="콘텐츠 로딩 중" aria-busy="true">
    <span v-for="line in lines" :key="line" class="skeleton-bar" aria-hidden="true"
      :style="{ width: line === 1 ? '100%' : line === lines ? '72%' : '88%' }"></span>
  </div>
</template>

<style scoped>
.skeleton-lines { display: grid; gap: 12px; min-width: 0; padding: 4px 0; }
.skeleton-bar { position: relative; display: block; height: 16px; border-radius: 8px; background: #3d3d42; overflow: hidden; }
.skeleton-bar::after { content: ''; position: absolute; inset: 0; background: linear-gradient(90deg, transparent, #ffffff24, transparent); transform: translateX(-100%); animation: skeleton-shimmer 1.6s ease-in-out infinite; }
@keyframes skeleton-shimmer { to { transform: translateX(100%); } }
@media (prefers-reduced-motion: reduce) { .skeleton-bar::after { animation: none; transform: none; opacity: .35; } }
</style>
