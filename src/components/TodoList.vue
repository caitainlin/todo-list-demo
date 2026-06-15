<script setup lang="ts">
type TaskStatus = 'todo' | 'doing' | 'done'
type Priority = 'high' | 'medium' | 'low'

interface Task {
  id: number
  title: string
  time: string
  status: TaskStatus
  priority: Priority
}

defineProps<{
  tasks: Task[]
}>()

const emit = defineEmits<{
  'toggle-task-status': [task: Task]
  'delete-task': [taskId: number]
}>()

const statusTextMap: Record<TaskStatus, string> = {
  todo: '待开始',
  doing: '进行中',
  done: '已完成',
}

const priorityTextMap: Record<Priority, string> = {
  high: '高',
  medium: '中',
  low: '低',
}
</script>

<template>
  <section class="task-list">
    <article v-for="task in tasks" :key="task.id" class="task-item">
      <div class="task-left">
        <button
          class="check-circle"
          :class="{ checked: task.status === 'done' }"
          @click="emit('toggle-task-status', task)"
        >
          {{ task.status === 'done' ? '✓' : '' }}
        </button>

        <div>
          <h3 :class="{ finished: task.status === 'done' }">
            {{ task.title }}
          </h3>
          <p>{{ task.time }}</p>
        </div>
      </div>

      <div class="task-actions">
        <div class="task-tags">
          <span class="status-tag" :class="task.status">
            {{ statusTextMap[task.status] }}
          </span>

          <span class="priority-tag" :class="task.priority">
            优先级：{{ priorityTextMap[task.priority] }}
          </span>
        </div>

        <button class="delete-btn" @click="emit('delete-task', task.id)">删除</button>
      </div>
    </article>

    <div v-if="tasks.length === 0" class="empty-box">
      暂无任务，请先添加一条新的日程
    </div>
  </section>
</template>