<template>
  <div class="about">
    <h1>This is a Component Demo Page</h1>
    <DemoComponent />
  </div>
</template>

<script setup lang="ts">
import DemoComponent from '@/components/CompDemoView.vue'
</script>

<style scoped>
.about { padding: 2rem; font-family: system-ui, sans-serif; }
</style>
