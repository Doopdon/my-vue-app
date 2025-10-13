<template>
  <div class="demo">
    <input v-model="text" placeholder="Type something..." />
    <button @click="addChild">Add Child Component</button>
    <button class="delete" @click="emitDelete">Delete</button>

    <p class="label">Text: {{ text }}</p>

    <div class="children">
      <DemoComponent
        v-for="id in children"
        :key="id"
        @delete-me="removeChild(id)"
      />
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
defineOptions({ name: 'DemoComponent' }) // enables self-recursion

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
.demo {
  border: 1px solid #ccc;
  padding: 1rem;
  margin: 1rem 0;
  border-radius: 8px;
  position: relative;
}
input {
  padding: 0.5rem;
  margin-right: 0.5rem;
}
button {
  padding: 0.5rem 1rem;
  margin-right: 0.5rem;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}
button:hover {
  opacity: 0.9;
}
button.delete {
  background: #b33a3a;
  color: white;
}
button:not(.delete) {
  background: #2c3e50;
  color: white;
}
.label {
  margin-top: 0.75rem;
  font-style: italic;
}
.children {
  margin-top: 1rem;
  margin-left: 1rem;
  border-left: 2px dashed #ccc;
  padding-left: 1rem;
}
</style>
