<script setup lang="ts">
defineProps<{
  stage: string
}>()
</script>

<template>
  <header class="page-header">
    <div>
      <p class="sub-title">Todo List Demo</p>
      <h1>我的个人日程</h1>
    </div>

    <div class="date-box">
      <span>今天</span>
      <strong>{{ stage }}</strong>
    </div>
  </header>
</template>