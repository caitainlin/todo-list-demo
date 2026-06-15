<script setup lang="ts">
defineProps<{
  totalCount: number
  todoCount: number
  doingCount: number
  doneCount: number
}>()
</script>

<template>
  <section class="summary">
    <div class="summary-item">
      <span>全部任务</span>
      <strong>{{ totalCount }}</strong>
    </div>

    <div class="summary-item">
      <span>待开始</span>
      <strong>{{ todoCount }}</strong>
    </div>

    <div class="summary-item">
      <span>进行中</span>
      <strong>{{ doingCount }}</strong>
    </div>

    <div class="summary-item">
      <span>已完成</span>
      <strong>{{ doneCount }}</strong>
    </div>
  </section>
</template>