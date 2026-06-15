<script setup lang="ts">
import { ref } from 'vue'

const emit = defineEmits<{
  'add-task': [title: string]
}>()

const newTaskTitle = ref('')

function submitTask() {
  const title = newTaskTitle.value.trim()

  if (!title) {
    alert('请输入日程内容')
    return
  }

  emit('add-task', title)

  newTaskTitle.value = ''
}
</script>

<template>
  <section class="input-area">
    <input
      v-model="newTaskTitle"
      type="text"
      placeholder="请输入新的日程，例如：学习 Vue 组件"
      @keyup.enter="submitTask"
    />
    <button @click="submitTask">添加</button>
  </section>
</template>