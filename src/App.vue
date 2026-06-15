<script setup lang="ts">
import { computed, ref, watch } from 'vue'
import TodoHeader from './components/TodoHeader.vue'
import TodoSummary from './components/TodoSummary.vue'
import TodoInput from './components/TodoInput.vue'
import TodoList from './components/TodoList.vue'

type TaskStatus = 'todo' | 'doing' | 'done'
type Priority = 'high' | 'medium' | 'low'

interface Task {
  id: number
  title: string
  time: string
  status: TaskStatus
  priority: Priority
}

const STORAGE_KEY = 'todo-list-demo-tasks'

const defaultTasks: Task[] = [
  {
    id: 1,
    title: '整理今天的工作计划',
    time: '09:00',
    status: 'done',
    priority: 'high',
  },
  {
    id: 2,
    title: '和开发确认接口字段',
    time: '10:30',
    status: 'doing',
    priority: 'high',
  },
  {
    id: 3,
    title: '完善待办事项页面原型',
    time: '14:00',
    status: 'todo',
    priority: 'medium',
  },
  {
    id: 4,
    title: '复盘今天的前端学习内容',
    time: '18:00',
    status: 'todo',
    priority: 'low',
  },
]

function loadTasks(): Task[] {
  const savedTasks = localStorage.getItem(STORAGE_KEY)

  if (!savedTasks) {
    return defaultTasks
  }

  try {
    const parsedTasks = JSON.parse(savedTasks)

    if (Array.isArray(parsedTasks)) {
      return parsedTasks
    }

    return defaultTasks
  } catch {
    return defaultTasks
  }
}

const tasks = ref<Task[]>(loadTasks())

const totalCount = computed(() => tasks.value.length)
const doneCount = computed(() => tasks.value.filter((task) => task.status === 'done').length)
const doingCount = computed(() => tasks.value.filter((task) => task.status === 'doing').length)
const todoCount = computed(() => tasks.value.filter((task) => task.status === 'todo').length)

watch(
  tasks,
  (newTasks) => {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(newTasks))
  },
  { deep: true },
)

function addTask(title: string) {
  const trimmedTitle = title.trim()

  if (!trimmedTitle) {
    return
  }

  const newTask: Task = {
    id: Date.now(),
    title: trimmedTitle,
    time: '今天',
    status: 'todo',
    priority: 'medium',
  }

  tasks.value.push(newTask)
}

function toggleTaskStatus(task: Task) {
  if (task.status === 'done') {
    task.status = 'todo'
    return
  }

  task.status = 'done'
}

function deleteTask(taskId: number) {
  tasks.value = tasks.value.filter((task) => task.id !== taskId)
}
</script>

<template>
  <main class="page">
    <section class="todo-card">
      <TodoHeader stage="阶段 8" />

      <TodoSummary
        :total-count="totalCount"
        :todo-count="todoCount"
        :doing-count="doingCount"
        :done-count="doneCount"
      />

      <TodoInput @add-task="addTask" />

      <TodoList
        :tasks="tasks"
        @toggle-task-status="toggleTaskStatus"
        @delete-task="deleteTask"
      />
    </section>
  </main>
</template>

<style>
.page {
  min-height: 100vh;
  background: #f3f6fb;
  padding: 48px 20px;
}

.todo-card {
  width: 100%;
  max-width: 960px;
  margin: 0 auto;
  background: #ffffff;
  border-radius: 24px;
  padding: 32px;
  box-shadow: 0 20px 60px rgba(31, 45, 61, 0.12);
}

.page-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 16px;
  margin-bottom: 28px;
}

.sub-title {
  margin: 0 0 8px;
  color: #64748b;
  font-size: 14px;
}

h1 {
  margin: 0;
  color: #1e293b;
  font-size: 36px;
}

.date-box {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  background: #eef6ff;
  border-radius: 16px;
  padding: 14px 18px;
  color: #2563eb;
}

.date-box span {
  font-size: 13px;
}

.date-box strong {
  font-size: 18px;
}

.summary {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 16px;
  margin-bottom: 28px;
}

.summary-item {
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  border-radius: 18px;
  padding: 18px;
}

.summary-item span {
  display: block;
  color: #64748b;
  font-size: 14px;
  margin-bottom: 8px;
}

.summary-item strong {
  color: #0f172a;
  font-size: 28px;
}

.input-area {
  display: flex;
  gap: 12px;
  margin-bottom: 24px;
}

.input-area input {
  flex: 1;
  height: 48px;
  border: 1px solid #cbd5e1;
  border-radius: 14px;
  padding: 0 16px;
  font-size: 15px;
  outline: none;
}

.input-area input:focus {
  border-color: #2563eb;
}

.input-area button {
  width: 96px;
  border: none;
  border-radius: 14px;
  background: #2563eb;
  color: white;
  font-size: 15px;
  cursor: pointer;
}

.input-area button:hover {
  background: #1d4ed8;
}

.task-list {
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.task-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 16px;
  border: 1px solid #e2e8f0;
  border-radius: 18px;
  padding: 18px;
}

.task-left {
  display: flex;
  align-items: center;
  gap: 14px;
}

.check-circle {
  width: 28px;
  height: 28px;
  border-radius: 50%;
  border: 2px solid #cbd5e1;
  background: white;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  font-weight: bold;
  flex-shrink: 0;
  cursor: pointer;
  padding: 0;
}

.check-circle.checked {
  background: #22c55e;
  border-color: #22c55e;
}

.task-item h3 {
  margin: 0 0 6px;
  color: #1e293b;
  font-size: 17px;
}

.task-item h3.finished {
  color: #94a3b8;
  text-decoration: line-through;
}

.task-item p {
  margin: 0;
  color: #64748b;
  font-size: 14px;
}

.task-actions {
  display: flex;
  align-items: center;
  gap: 12px;
}

.task-tags {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
  justify-content: flex-end;
}

.status-tag,
.priority-tag {
  display: inline-flex;
  align-items: center;
  height: 28px;
  border-radius: 999px;
  padding: 0 10px;
  font-size: 13px;
}

.status-tag.todo {
  background: #f1f5f9;
  color: #475569;
}

.status-tag.doing {
  background: #fff7ed;
  color: #ea580c;
}

.status-tag.done {
  background: #ecfdf5;
  color: #16a34a;
}

.priority-tag.high {
  background: #fef2f2;
  color: #dc2626;
}

.priority-tag.medium {
  background: #fffbeb;
  color: #d97706;
}

.priority-tag.low {
  background: #f0fdf4;
  color: #16a34a;
}

.delete-btn {
  height: 30px;
  border: none;
  border-radius: 999px;
  background: #fee2e2;
  color: #dc2626;
  padding: 0 12px;
  font-size: 13px;
  cursor: pointer;
  flex-shrink: 0;
}

.delete-btn:hover {
  background: #fecaca;
}

.empty-box {
  border: 1px dashed #cbd5e1;
  border-radius: 18px;
  padding: 28px;
  text-align: center;
  color: #64748b;
  background: #f8fafc;
}

@media (max-width: 720px) {
  .page {
    padding: 24px 12px;
  }

  .todo-card {
    padding: 22px;
  }

  .page-header {
    align-items: flex-start;
    flex-direction: column;
  }

  .date-box {
    align-items: flex-start;
  }

  .summary {
    grid-template-columns: repeat(2, 1fr);
  }

  .input-area {
    flex-direction: column;
  }

  .input-area button {
    width: 100%;
    height: 46px;
  }

  .task-item {
    align-items: flex-start;
    flex-direction: column;
  }

  .task-actions {
    width: 100%;
    align-items: flex-start;
    justify-content: space-between;
  }

  .task-tags {
    justify-content: flex-start;
  }
}
</style>