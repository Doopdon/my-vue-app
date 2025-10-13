<template>
  <div class="demo">
    <input v-model="text" placeholder="Type something..." />
    <button @click="addChild">Add Child Component</button>

    <p class="label">You typed: {{ text }}</p>

    <div class="children">
      <!-- self-recursive -->
      <DemoComponent
        v-for="id in children"
        :key="id"
      />
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

// 👇 This is the key for self-recursion to work in <script setup>
defineOptions({ name: 'DemoComponent' })

const text = ref('')
const children = ref<number[]>([])

function addChild() {
  // unique-ish id for keying
  children.value.push(Date.now() + Math.random())
}
</script>

<style scoped>
.demo { border: 1px solid #ccc; padding: 1rem; margin: 1rem 0; border-radius: 8px; }
input { padding: 0.5rem; margin-right: 0.5rem; }
button { padding: 0.5rem 1rem; background: #2c3e50; color: white; border: none; border-radius: 4px; cursor: pointer; }
button:hover { background: #3b536e; }
.label { margin-top: 0.75rem; font-style: italic; }
.children { margin-top: 1rem; margin-left: 1rem; border-left: 2px dashed #ccc; padding-left: 1rem; }
</style>
