<template>
  <div class="app-container">
    <!-- 右上角操作按钮组 -->
    <div class="action-group">
      <button 
        v-if="hasUndoSnapshot" 
        class="undo-import-btn" 
        @click="undoLastImport"
      >
        <span class="undo-icon">↶</span>
        <span>撤销上次导入</span>
      </button>
      <button class="bulk-import-btn" @click="showImportModal = true">批量导入</button>
    </div>

    <!-- Toast 提示 -->
    <div v-if="toastMessage" class="toast" :class="{ show: toastMessage }">{{ toastMessage }}</div>

    <!-- 左侧日历 -->
    <Calendar 
      :selectedDate="selectedDate"
      :tasks="allTasks"
      :hoveredTaskId="hoveredTaskId"
      @update:selectedDate="selectedDate = $event"
    />

    <!-- 右侧任务面板 -->
    <TaskBoard 
      :tasks="currentTasks"
      :selectedDate="selectedDate"
      @add-task="handleAddTask"
      @delete-task="handleDeleteTask"
      @toggle-task="handleToggleTask"
      @update-task="handleUpdateTask"
      @show-toast="showToast"
      @move-task-date="handleMoveTaskDate"
      @move-project-range="handleMoveProjectRange"
      @add-subtask="handleAddSubtask"
      @toggle-subtask="handleToggleSubtask"
      @delete-subtask="handleDeleteSubtask"
      @update-subtask-text="handleUpdateSubtaskText"
      @set-project-progress-mode="handleSetProjectProgressMode"
      @set-project-progress="handleSetProjectProgress"
    />

    <!-- 批量导入模态框 -->
    <ImportModal 
      :show="showImportModal"
      :selectedDate="selectedDate"
      @close="showImportModal = false"
      @import="handleBulkImport"
    />
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted } from 'vue'
import Calendar from './components/Calendar.vue'
import TaskBoard from './components/TaskBoard.vue'
import ImportModal from './components/ImportModal.vue'

const STORAGE_KEY = 'todoAppData'

// 数据定义 - 使用原版的数据结构（按日期键存储）
const tasksData = ref({})
const selectedDate = ref(getTodayDate())
const hoveredTaskId = ref(null)
const showImportModal = ref(false)
const lastTaskSnapshot = ref(null)
const hasUndoSnapshot = ref(false)
const toastMessage = ref('')
const toastTimer = ref(null)

// 获取今天的日期（YYYY-MM-DD）
function getTodayDate() {
  const today = new Date()
  return formatDateKey(today)
}

// 格式化日期为 YYYY-MM-DD
function formatDateKey(date) {
  if (!date) return ''
  const d = new Date(date)
  const year = d.getFullYear()
  const month = String(d.getMonth() + 1).padStart(2, '0')
  const day = String(d.getDate()).padStart(2, '0')
  return `${year}-${month}-${day}`
}

// 跨天判定函数：判断 date 是否在任务的日期范围内
function isTaskOnDate(task, date) {
  // 确保 date 是 YYYY-MM-DD 格式
  const dateKey = typeof date === 'string' ? date : formatDateKey(date)
  
  // 获取任务的开始和结束日期
  let startDate = task.startDate
  let endDate = task.endDate
  
  // 如果没有 startDate 和 endDate，尝试从其他字段获取
  if (!startDate) {
    if (task.date) {
      startDate = typeof task.date === 'string' ? task.date : formatDateKey(new Date(task.date))
    } else if (task.dateKey) {
      startDate = task.dateKey
    }
  }
  
  if (!endDate) {
    endDate = startDate // 单日任务：结束日期等于开始日期
  }
  
  // 确保格式统一为 YYYY-MM-DD
  if (startDate && typeof startDate !== 'string') {
    startDate = formatDateKey(new Date(startDate))
  }
  if (endDate && typeof endDate !== 'string') {
    endDate = formatDateKey(new Date(endDate))
  }
  
  // 判断 date 是否在范围内
  if (!startDate || !endDate) return false
  
  return dateKey >= startDate && dateKey <= endDate
}

// 生成唯一 ID
function generateTaskId() {
  return 'task_' + Date.now() + '_' + Math.random().toString(36).substr(2, 9)
}

function generateSubtaskId() {
  if (typeof crypto !== 'undefined' && crypto.randomUUID) return crypto.randomUUID()
  return 'subtask_' + Date.now() + '_' + Math.random().toString(36).slice(2, 9)
}

function clampProgress(v) {
  const n = Number(v)
  if (Number.isNaN(n)) return 0
  return Math.max(0, Math.min(100, Math.round(n)))
}

function formatShortDate(dateKey) {
  if (!dateKey) return ''
  const d = new Date(`${dateKey}T00:00:00`)
  if (Number.isNaN(d.getTime())) return String(dateKey)
  return `${d.getMonth() + 1}.${String(d.getDate()).padStart(2, '0')}`
}

function isProjectTask(task) {
  const s = task?.startDate
  const e = task?.endDate ?? s
  return !!s && !!e && s !== e
}

function findTaskById(taskId) {
  for (const dateKey of Object.keys(tasksData.value)) {
    const list = tasksData.value[dateKey] || []
    const idx = list.findIndex(t => t && t.id === taskId)
    if (idx !== -1) return { dateKey, idx, task: list[idx] }
  }
  return null
}

function normalizeProjectComputedFields(task) {
  if (!isProjectTask(task)) return task

  const progressMode = task.progressMode || 'manual'
  const subtasks = Array.isArray(task.subtasks) ? task.subtasks : []
  const safeSubtasks = subtasks.map(st => ({
    id: st?.id || generateSubtaskId(),
    text: String(st?.text || '').trim(),
    completed: !!st?.completed,
    createdAt: st?.createdAt || new Date().toISOString()
  })).filter(st => st.text)

  let progress = clampProgress(task.progress ?? 0)
  if (progressMode === 'subtasks') {
    const total = safeSubtasks.length
    const done = safeSubtasks.filter(s => s.completed).length
    progress = total === 0 ? 0 : Math.floor((done / total) * 100)
  }

  // subtasks 模式下：有子待办就强联动；没有子待办则不强制覆盖 completed（允许你手动勾选项目）
  const completed = progressMode === 'subtasks'
    ? (safeSubtasks.length === 0 ? !!task.completed : safeSubtasks.every(s => s.completed))
    : !!task.completed

  return {
    ...task,
    progressMode,
    subtasks: safeSubtasks,
    progress,
    completed
  }
}

function updateTaskById(taskId, updater) {
  const found = findTaskById(taskId)
  if (!found) return false

  const { dateKey, idx, task } = found
  const list = tasksData.value[dateKey] || []
  const next = updater(task)
  const newList = [...list]
  newList[idx] = next
  tasksData.value[dateKey] = newList
  return true
}

// 计算属性：所有任务（扁平化）
const allTasks = computed(() => {
  const tasks = []
  Object.keys(tasksData.value).forEach(dateKey => {
    const dayTasks = tasksData.value[dateKey] || []
    dayTasks.forEach(task => {
      tasks.push({
        ...task,
        dateKey // 保留日期键用于查找
      })
    })
  })
  return tasks
})

// 计算属性：跨天项目任务（startDate !== endDate 且覆盖 selectedDate）
const projectTasks = computed(() => {
  const dateKey = selectedDate.value
  const projects = []
  
  // 遍历所有日期的任务
  Object.keys(tasksData.value).forEach(key => {
    const dayTasks = tasksData.value[key] || []
    dayTasks.forEach(task => {
      // 确保任务有 startDate 和 endDate
      let startDate = task.startDate
      let endDate = task.endDate
      
      // 如果没有，尝试从其他字段获取
      if (!startDate) {
        if (task.date) {
          startDate = typeof task.date === 'string' ? task.date : formatDateKey(new Date(task.date))
        } else if (task.dateKey) {
          startDate = task.dateKey
        } else {
          startDate = key
        }
      }
      
      if (!endDate) {
        endDate = startDate // 单日任务
      }
      
      // 确保格式统一
      if (startDate && typeof startDate !== 'string') {
        startDate = formatDateKey(new Date(startDate))
      }
      if (endDate && typeof endDate !== 'string') {
        endDate = formatDateKey(new Date(endDate))
      }
      
      // 判断是否为跨天任务且覆盖当前选中日期
      if (startDate && endDate && startDate !== endDate) {
        if (isTaskOnDate(task, dateKey)) {
          projects.push({
            ...task,
            startDate,
            endDate
          })
        }
      }
    })
  })
  
  return projects
})

// 计算属性：当前选中日期的任务（包含单日任务和跨天项目）
const currentTasks = computed(() => {
  const dateKey = selectedDate.value
  const tasks = []
  
  // 1. 获取该日期的单日任务
  const dayTasks = tasksData.value[dateKey] || []
  dayTasks.forEach(task => {
    // 确保任务有 startDate 和 endDate
    let startDate = task.startDate
    let endDate = task.endDate
    
    // 如果没有，设置为当前日期（单日任务）
    if (!startDate) {
      if (task.date) {
        startDate = typeof task.date === 'string' ? task.date : formatDateKey(new Date(task.date))
      } else {
        startDate = dateKey
      }
    }
    
    if (!endDate) {
      endDate = startDate
    }
    
    // 确保格式统一
    if (startDate && typeof startDate !== 'string') {
      startDate = formatDateKey(new Date(startDate))
    }
    if (endDate && typeof endDate !== 'string') {
      endDate = formatDateKey(new Date(endDate))
    }
    
    // 单日任务：startDate === endDate
    if (startDate === endDate || !startDate || !endDate) {
      tasks.push({
        ...task,
        startDate: startDate || dateKey,
        endDate: endDate || dateKey
      })
    }
  })
  
  // 2. 添加跨天项目（通过 isTaskOnDate 判断）
  tasks.push(...projectTasks.value)
  
  return tasks
})

// 加载数据
function loadData() {
  const saved = localStorage.getItem(STORAGE_KEY)
  if (saved) {
    try {
      tasksData.value = JSON.parse(saved)
      
      // 为旧数据添加缺失的字段
      Object.keys(tasksData.value).forEach(dateKey => {
        tasksData.value[dateKey].forEach(task => {
          if (!task.id) {
            task.id = generateTaskId()
          }
          if (!task.priority) {
            task.priority = 'medium'
          }
          
          // 统一格式：确保所有任务都有 startDate 和 endDate
          if (!task.startDate) {
            if (task.date) {
              task.startDate = typeof task.date === 'string' ? task.date : formatDateKey(new Date(task.date))
            } else {
              task.startDate = dateKey
            }
          }
          
          if (!task.endDate) {
            task.endDate = task.startDate // 单日任务：结束日期等于开始日期
          }
          
          // 确保格式统一为 YYYY-MM-DD
          if (task.startDate && typeof task.startDate !== 'string') {
            task.startDate = formatDateKey(new Date(task.startDate))
          }
          if (task.endDate && typeof task.endDate !== 'string') {
            task.endDate = formatDateKey(new Date(task.endDate))
          }
          
          // 为单日任务添加 date 字段（向后兼容）
          if (!task.date) {
            task.date = task.startDate || dateKey
          }

          // 跨天项目：补齐字段（子待办/进度模式/进度）
          if (isProjectTask(task)) {
            if (task.progress == null) task.progress = 0
            if (!task.progressMode) task.progressMode = 'manual'
            if (!Array.isArray(task.subtasks)) task.subtasks = []
            const normalized = normalizeProjectComputedFields(task)
            Object.assign(task, normalized)
          }
        })
      })
      
      saveData()
    } catch (e) {
      console.error('Failed to load tasks:', e)
      tasksData.value = {}
    }
  }
}

// 保存数据
function saveData() {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(tasksData.value))
}

// 持久化：监听 tasksData 变化，自动保存到 LocalStorage
watch(tasksData, () => {
  saveData()
}, { deep: true })

// 显示 Toast
function showToast(message) {
  toastMessage.value = message
  if (toastTimer.value) {
    clearTimeout(toastTimer.value)
  }
  toastTimer.value = setTimeout(() => {
    toastMessage.value = ''
  }, 3000)
}

// 处理添加任务
function handleAddTask(taskData) {
  // 当日任务：默认存入 selectedDate
  // 跨天任务：存入 startDate 对应的桶（对齐原版 index.html 的思路，且便于跨天渲染/编辑）
  const defaultKey = selectedDate.value
  const startDate = taskData.startDate || defaultKey
  const endDate = taskData.endDate || startDate
  const bucketKey = typeof startDate === 'string' ? startDate : formatDateKey(new Date(startDate))
  
  if (!tasksData.value[bucketKey]) {
    tasksData.value[bucketKey] = []
  }
  
  const startKey = typeof startDate === 'string' ? startDate : formatDateKey(new Date(startDate))
  const endKey = typeof endDate === 'string' ? endDate : formatDateKey(new Date(endDate))
  const isProject = startKey && endKey && startKey !== endKey

  const newTask = {
    id: generateTaskId(),
    text: taskData.name || taskData.text,
    completed: false,
    category: taskData.category || 'other',
    priority: taskData.priority || 'medium',
    startDate: startKey,
    endDate: endKey,
    date: bucketKey, // 向后兼容：存储桶日期
    createdAt: new Date().toISOString(),
    progress: isProject ? 0 : undefined,
    progressMode: isProject ? 'manual' : undefined,
    subtasks: isProject ? [] : undefined
  }
  
  // 使用数组展开确保响应式更新
  tasksData.value[bucketKey] = [...tasksData.value[bucketKey], newTask]
}


// 处理删除任务（使用索引，对齐原版逻辑）
function handleDeleteTask(payload) {
  // 单日任务：仍按 index（对齐原版）
  if (typeof payload === 'number') {
    const dateKey = selectedDate.value
    if (tasksData.value[dateKey] && tasksData.value[dateKey][payload]) {
      const newTasks = tasksData.value[dateKey].filter((_, i) => i !== payload)
      if (newTasks.length === 0) {
        const newTasksData = { ...tasksData.value }
        delete newTasksData[dateKey]
        tasksData.value = newTasksData
      } else {
        tasksData.value[dateKey] = newTasks
      }
    }
    return
  }

  // 跨天任务：按 id 在所有桶里定位并删除（保证在跨天范围内任何一天都能操作）
  const taskId = payload?.id
  if (!taskId) return

  for (const dateKey of Object.keys(tasksData.value)) {
    const list = tasksData.value[dateKey] || []
    const idx = list.findIndex(t => t && t.id === taskId)
    if (idx !== -1) {
      const newTasks = list.filter((_, i) => i !== idx)
      if (newTasks.length === 0) {
        const newTasksData = { ...tasksData.value }
        delete newTasksData[dateKey]
        tasksData.value = newTasksData
      } else {
        tasksData.value[dateKey] = newTasks
      }
      break
    }
  }
}

// 处理切换任务完成状态（使用索引，对齐原版逻辑）
function handleToggleTask(payload) {
  // 单日任务：仍按 index（对齐原版）
  if (typeof payload === 'number') {
    const dateKey = selectedDate.value
    if (tasksData.value[dateKey] && tasksData.value[dateKey][payload]) {
      const newTasks = [...tasksData.value[dateKey]]
      newTasks[payload] = {
        ...newTasks[payload],
        completed: !newTasks[payload].completed
      }
      tasksData.value[dateKey] = newTasks
    }
    return
  }

  // 按 id 定位（跨天项目 / 单日任务都可用）
  const taskId = payload?.id
  if (!taskId) return

  updateTaskById(taskId, (t) => {
    const task = normalizeProjectComputedFields(t)
    const nextCompleted = !task.completed

    // 如果是“按子待办”模式：勾选项目 = 一键全完成/全取消（更符合直觉）
    if (isProjectTask(task) && task.progressMode === 'subtasks') {
      const subtasks = Array.isArray(task.subtasks) ? task.subtasks : []
      const nextSubtasks = subtasks.map(st => ({ ...st, completed: nextCompleted }))
      return normalizeProjectComputedFields({
        ...task,
        completed: nextCompleted,
        subtasks: nextSubtasks
      })
    }

    return normalizeProjectComputedFields({ ...task, completed: nextCompleted })
  })
}

function handleAddSubtask(payload) {
  const projectId = payload?.projectId
  const text = String(payload?.text || '').trim()
  if (!projectId || !text) return

  updateTaskById(projectId, (t) => {
    const task = normalizeProjectComputedFields(t)
    const subtasks = Array.isArray(task.subtasks) ? task.subtasks : []
    const nextSubtasks = [...subtasks, {
      id: generateSubtaskId(),
      text,
      completed: false,
      createdAt: new Date().toISOString()
    }]
    return normalizeProjectComputedFields({ ...task, subtasks: nextSubtasks })
  })
}

function handleToggleSubtask(payload) {
  const projectId = payload?.projectId
  const subtaskId = payload?.subtaskId
  if (!projectId || !subtaskId) return

  updateTaskById(projectId, (t) => {
    const task = normalizeProjectComputedFields(t)
    const subtasks = Array.isArray(task.subtasks) ? task.subtasks : []
    const nextSubtasks = subtasks.map(st => (
      st.id === subtaskId ? { ...st, completed: !st.completed } : st
    ))
    return normalizeProjectComputedFields({ ...task, subtasks: nextSubtasks })
  })
}

function handleDeleteSubtask(payload) {
  const projectId = payload?.projectId
  const subtaskId = payload?.subtaskId
  if (!projectId || !subtaskId) return

  updateTaskById(projectId, (t) => {
    const task = normalizeProjectComputedFields(t)
    const subtasks = Array.isArray(task.subtasks) ? task.subtasks : []
    const nextSubtasks = subtasks.filter(st => st.id !== subtaskId)
    return normalizeProjectComputedFields({ ...task, subtasks: nextSubtasks })
  })
}

function handleUpdateSubtaskText(payload) {
  const projectId = payload?.projectId
  const subtaskId = payload?.subtaskId
  const text = String(payload?.text || '').trim()
  if (!projectId || !subtaskId || !text) return

  updateTaskById(projectId, (t) => {
    const task = normalizeProjectComputedFields(t)
    const subtasks = Array.isArray(task.subtasks) ? task.subtasks : []
    const nextSubtasks = subtasks.map(st => (
      st.id === subtaskId ? { ...st, text } : st
    ))
    return normalizeProjectComputedFields({ ...task, subtasks: nextSubtasks })
  })
}

function handleUpdateTask(payload) {
  const id = payload?.id
  const patch = payload?.patch
  if (!id || !patch || typeof patch !== 'object') return

  const nextPatch = { ...patch }
  if (typeof nextPatch.text === 'string') {
    const trimmed = nextPatch.text.trim()
    if (!trimmed) {
      showToast('标题内容不能为空')
      return
    }
    nextPatch.text = trimmed
  }

  updateTaskById(id, (t) => normalizeProjectComputedFields({ ...t, ...nextPatch }))
}

function deleteBucketIfEmpty(dateKey) {
  const list = tasksData.value[dateKey] || []
  if (list.length !== 0) return
  const next = { ...tasksData.value }
  delete next[dateKey]
  tasksData.value = next
}

function handleMoveTaskDate(payload) {
  const id = payload?.id
  const dateKey = String(payload?.dateKey || '').trim()
  if (!id || !dateKey) {
    showToast('日期不能为空')
    return
  }
  const d = new Date(`${dateKey}T00:00:00`)
  if (Number.isNaN(d.getTime())) {
    showToast('日期格式不合法')
    return
  }

  const found = findTaskById(id)
  if (!found) return

  const fromKey = found.dateKey
  const fromList = tasksData.value[fromKey] || []
  const task = found.task

  const moved = normalizeProjectComputedFields({
    ...task,
    startDate: dateKey,
    endDate: dateKey,
    date: dateKey
  })

  if (fromKey === dateKey) {
    const newFrom = [...fromList]
    newFrom[found.idx] = moved
    tasksData.value[fromKey] = newFrom
  } else {
    const newFrom = fromList.filter((_, i) => i !== found.idx)
    tasksData.value[fromKey] = newFrom
    deleteBucketIfEmpty(fromKey)

    if (!tasksData.value[dateKey]) tasksData.value[dateKey] = []
    tasksData.value[dateKey] = [...tasksData.value[dateKey], moved]
  }

  showToast(`已移动到 ${formatShortDate(dateKey)}`)
}

function handleMoveProjectRange(payload) {
  const id = payload?.id
  const startDate = String(payload?.startDate || '').trim()
  const endDate = String(payload?.endDate || '').trim()
  if (!id || !startDate || !endDate) {
    showToast('日期不能为空')
    return
  }

  const s = new Date(`${startDate}T00:00:00`)
  const e = new Date(`${endDate}T00:00:00`)
  if (Number.isNaN(s.getTime()) || Number.isNaN(e.getTime())) {
    showToast('日期格式不合法')
    return
  }
  if (endDate < startDate) {
    showToast('结束日期不能早于开始日期')
    return
  }

  const found = findTaskById(id)
  if (!found) return

  const fromKey = found.dateKey
  const fromList = tasksData.value[fromKey] || []
  const task = found.task

  const nextTask = normalizeProjectComputedFields({
    ...task,
    startDate,
    endDate,
    date: startDate
  })

  // 若 startDate 变了：需要搬家到新桶（视觉残留由 TransitionGroup 接管）
  if (fromKey !== startDate) {
    const newFrom = fromList.filter((_, i) => i !== found.idx)
    tasksData.value[fromKey] = newFrom
    deleteBucketIfEmpty(fromKey)

    if (!tasksData.value[startDate]) tasksData.value[startDate] = []
    tasksData.value[startDate] = [...tasksData.value[startDate], nextTask]
    showToast(`项目已移动到起始日 ${formatShortDate(startDate)}`)
  } else {
    const newFrom = [...fromList]
    newFrom[found.idx] = nextTask
    tasksData.value[fromKey] = newFrom
    showToast(`已更新日期范围 ${formatShortDate(startDate)} - ${formatShortDate(endDate)}`)
  }
}

function handleSetProjectProgressMode(payload) {
  const projectId = payload?.projectId
  const mode = payload?.mode
  if (!projectId || (mode !== 'manual' && mode !== 'subtasks')) return

  updateTaskById(projectId, (t) => normalizeProjectComputedFields({ ...t, progressMode: mode }))
}

function handleSetProjectProgress(payload) {
  const projectId = payload?.projectId
  const progress = clampProgress(payload?.progress)
  if (!projectId) return

  updateTaskById(projectId, (t) => {
    const task = normalizeProjectComputedFields(t)
    if (task.progressMode !== 'manual') return task
    const next = { ...task, progress }
    next.completed = progress >= 100
    return normalizeProjectComputedFields(next)
  })
}

// 处理批量导入（对齐原版 confirmBulkImport 逻辑）
function handleBulkImport(parsedTasks) {
  if (!parsedTasks || parsedTasks.length === 0) {
    return
  }
  
  // 在执行localStorage.setItem之前，备份当前的全部任务到快照（对齐原版）
  lastTaskSnapshot.value = JSON.parse(JSON.stringify(tasksData.value))
  hasUndoSnapshot.value = true
  
  // 合并任务到现有数据（对齐原版逻辑）
  // 确保使用数组合并，防止旧 ID 被新任务覆盖
  parsedTasks.forEach(task => {
    const dateKey = task.dateKey || selectedDate.value
    
    // 初始化该日期的任务数组
    if (!tasksData.value[dateKey]) {
      tasksData.value[dateKey] = []
    }
    
    // 检查是否已存在相同任务（防止重复，对齐原版）
    const exists = tasksData.value[dateKey].some(
      t => t.text === task.text && t.category === task.category && t.priority === task.priority
    )
    
    if (!exists) {
      // 统一格式：确保包含 startDate 和 endDate
      const startDate = task.startDate || task.dateKey || dateKey
      const endDate = task.endDate || task.startDate || task.dateKey || dateKey
      
      // 使用数组合并，确保响应式更新
      const newTask = {
        id: task.id,
        text: task.text,
        completed: false,
        category: task.category,
        priority: task.priority,
        startDate: typeof startDate === 'string' ? startDate : formatDateKey(new Date(startDate)),
        endDate: typeof endDate === 'string' ? endDate : formatDateKey(new Date(endDate)),
        date: task.dateKey || dateKey, // 向后兼容
        createdAt: new Date().toISOString(),
        progress: startDate !== endDate ? (task.progress ?? 0) : undefined,
        progressMode: startDate !== endDate ? (task.progressMode || 'manual') : undefined,
        subtasks: startDate !== endDate ? (Array.isArray(task.subtasks) ? task.subtasks : []) : undefined
      }

      // 跨天项目：补齐并规整一次（尤其是 subtasks 模式的进度计算）
      const normalizedNewTask = normalizeProjectComputedFields(newTask)
      
      // 使用数组展开确保响应式更新，防止旧 ID 被覆盖
      tasksData.value[dateKey] = [...tasksData.value[dateKey], normalizedNewTask]
    }
  })
  
  // 关闭模态框（对齐原版，在 confirmBulkImport 中关闭）
  showImportModal.value = false
  
  // 提示用户（对齐原版，使用 alert）
  alert(`成功导入 ${parsedTasks.length} 个待办任务`)
}

// 撤销上次导入
function undoLastImport() {
  if (!lastTaskSnapshot.value) {
    showToast('没有可撤销的操作')
    return
  }
  
  tasksData.value = JSON.parse(JSON.stringify(lastTaskSnapshot.value))
  lastTaskSnapshot.value = null
  hasUndoSnapshot.value = false
  showToast('已还原至导入前的状态')
}

// 初始化：加载数据
onMounted(() => {
  loadData()
})
</script>

<style scoped>
.app-container {
  max-width: 1400px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 400px 1fr;
  gap: 30px;
  height: calc(100vh - 40px);
  padding: 20px;
  box-sizing: border-box;
  position: relative;
}

/* 右上角操作按钮组 */
.action-group {
  position: fixed;
  top: 20px;
  right: max(24px, calc((100vw - 1400px) / 2 + 24px));
  display: flex;
  align-items: center;
  gap: 12px;
  z-index: 1000;
}

/* 批量导入按钮 */
.bulk-import-btn {
  background: linear-gradient(135deg, #6c5ce7 0%, #5a4dd6 100%);
  border: none;
  border-radius: 20px;
  padding: 10px 20px;
  color: #fff;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s;
  box-shadow: 0 4px 12px rgba(108, 92, 231, 0.3);
  height: 36px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.bulk-import-btn:hover {
  background: linear-gradient(135deg, #5a4dd6 0%, #4a3dc5 100%);
  transform: translateY(-2px);
  box-shadow: 0 6px 16px rgba(108, 92, 231, 0.4);
}

/* 撤销导入按钮 - 幽灵按钮样式 */
.undo-import-btn {
  background: transparent;
  border: 1px solid rgba(255, 71, 87, 0.3);
  border-radius: 20px;
  padding: 10px 20px;
  color: #999;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 6px;
  height: 36px;
}

.undo-import-btn:hover {
  background: rgba(255, 71, 87, 0.1);
  border-color: rgba(255, 71, 87, 0.5);
  color: #ff4757;
}

.undo-icon {
  font-size: 16px;
  line-height: 1;
}

/* Toast 提示样式 */
.toast {
  position: fixed;
  left: 50%;
  top: 86px; /* 顶部居中：避免在编辑跨天任务/子待办时被遮挡 */
  transform: translateX(-50%) translateY(-16px);
  background: rgba(45, 45, 45, 0.95);
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  color: #fff;
  padding: 14px 24px;
  border-radius: 10px;
  font-size: 14px;
  font-weight: 500;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
  z-index: 10002;
  opacity: 0;
  transition: all 0.3s ease;
  pointer-events: none;
  max-width: min(520px, calc(100vw - 40px));
  text-align: center;
}

.toast.show {
  opacity: 1;
  transform: translateX(-50%) translateY(0);
}

/* 响应式布局 */
@media (max-width: 1024px) {
  .app-container {
    grid-template-columns: 1fr;
    height: auto;
  }
}
</style>
