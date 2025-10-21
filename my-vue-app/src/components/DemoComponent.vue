<!-- src/components/DemoComponent.vue -->
<template>
  <div class="demo">
    <div class="row">
      <input v-model="text" placeholder="Type something..." />
      <button @click="addChild">Add Child</button>
      <button class="delete" @click="emitDelete">Delete</button>
    </div>

    <p class="label">Depth: {{ depth }} • Text: {{ text }}</p>

    <div class="children">
      <DemoComponent
        v-for="id in children"
        :key="id"
        :depth="depth + 1"         
        @delete-me="removeChild(id)" 
      />
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
defineOptions({ name: 'DemoComponent' })  // enable self-recursion

// 1) define the depth prop with a default of 1
const props = defineProps<{ depth?: number }>()
const depth = props.depth ?? 1

// emit to let parent remove this node (if needed)
const emit = defineEmits(['delete-me'])

const text = ref('')
const children = ref<number[]>([])

function addChild() {
  children.value.push(Date.now() + Math.random())
}

function removeChild(id: number) {
  children.value = children.value.filter(c => c !== id)
}

function emitDelete() {
  emit('delete-me')
}
</script>

<style scoped>
.demo { border: 1px solid #ccc; padding: 1rem; margin: 1rem 0; border-radius: 8px; }
.row { display: flex; gap: .5rem; align-items: center; flex-wrap: wrap; }
input { padding: 0.5rem; min-width: 220px; }
button { padding: 0.5rem 1rem; border: none; border-radius: 4px; cursor: pointer; }
button.delete { background: #b33a3a; color: white; }
button:not(.delete) { background: #2c3e50; color: white; }
.label { margin-top: 0.5rem; font-style: italic; }
.children { margin-top: 0.75rem; border-left: 2px dashed #ccc; padding-left: 1rem; }
</style>
