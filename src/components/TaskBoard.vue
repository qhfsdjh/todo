<template>
  <div class="tasks-section">
    <div class="tasks-header">
      <div class="tasks-date">{{ formatSelectedDate }}</div>
      <div class="tasks-count">{{ tasksCountText }}</div>
    </div>
    
    <form class="task-input-form" @submit.prevent="handleAddTask">
      <input 
        type="text" 
        class="task-input" 
        v-model="taskInput"
        placeholder="输入新任务..."
        autocomplete="off"
      >
      <button type="submit" class="add-task-btn">添加</button>
    </form>
    
    <!-- 跨天项目切换（对齐原版 index.html） -->
    <div class="project-toggle-section">
      <label class="project-toggle">
        <input type="checkbox" v-model="isProject">
        <span class="toggle-slider"></span>
        <span class="toggle-label">跨天项目</span>
      </label>

      <div v-if="isProject" class="project-dates">
        <div class="date-input-group">
          <label class="date-label">开始日期</label>
          <input type="date" class="date-input" v-model="projectStartDate">
        </div>
        <div class="date-input-group">
          <label class="date-label">结束日期</label>
          <input type="date" class="date-input" v-model="projectEndDate">
        </div>
      </div>
    </div>

    <div class="task-options">
      <div class="category-buttons">
        <button 
          type="button" 
          class="category-btn"
          :class="{ active: selectedCategory === 'work' }"
          @click="selectedCategory = 'work'"
        >
          <span class="emoji">💼</span>
          <span>工作</span>
        </button>
        <button 
          type="button" 
          class="category-btn"
          :class="{ active: selectedCategory === 'study' }"
          @click="selectedCategory = 'study'"
        >
          <span class="emoji">📚</span>
          <span>学习</span>
        </button>
        <button 
          type="button" 
          class="category-btn"
          :class="{ active: selectedCategory === 'life' }"
          @click="selectedCategory = 'life'"
        >
          <span class="emoji">🏠</span>
          <span>生活</span>
        </button>
        <button 
          type="button" 
          class="category-btn"
          :class="{ active: selectedCategory === 'other' }"
          @click="selectedCategory = 'other'"
        >
          <span class="emoji">✨</span>
          <span>其他</span>
        </button>
      </div>
      <div class="priority-selector">
        <span class="priority-label">优先级：</span>
        <button 
          type="button" 
          class="priority-dot priority-high"
          :class="{ active: selectedPriority === 'high' }"
          @click="selectedPriority = 'high'"
          title="高优先级"
        >高</button>
        <button 
          type="button" 
          class="priority-dot priority-medium"
          :class="{ active: selectedPriority === 'medium' }"
          @click="selectedPriority = 'medium'"
          title="中优先级"
        >中</button>
        <button 
          type="button" 
          class="priority-dot priority-low"
          :class="{ active: selectedPriority === 'low' }"
          @click="selectedPriority = 'low'"
          title="低优先级"
        >低</button>
      </div>
    </div>
    
    <!-- 右侧分区：跨天项目 / 单日待办（对齐原版 index.html） -->
    <div class="tasks-list-container">
      <div class="project-section">
        <div class="section-header">跨天项目</div>
        <TransitionGroup name="task-fade" tag="div" class="project-list" v-if="sortedProjectTasks.length > 0">
          <div
            v-for="task in sortedProjectTasks"
            :key="task.id"
            class="task-item project-card"
            :class="`priority-${task.priority || 'low'}`"
          >
            <div class="project-main">
              <!-- 只读：按子待办模式下不允许直接切换项目完成（避免误触/逻辑混乱） -->
              <div
                v-if="(task.progressMode || 'manual') !== 'subtasks'"
                class="task-checkbox"
                :class="{ 'checked': task.completed }"
                @click.stop="handleToggleTaskByTask(task)"
              ></div>
              <div
                v-else
                class="task-checkbox readonly"
                :class="{ 'checked': task.completed }"
                title="按子待办模式：项目完成状态只读（由子待办决定）"
              ></div>
              <InlineEdit
                class="task-category-icon"
                :value="task.category || 'other'"
                type="select"
                :options="categoryOptions"
                :display="() => getCategoryIcon(task.category)"
                @commit="handleCategoryCommit(task, $event)"
                @invalid="handleTitleInvalid"
              />
              <InlineEdit
                class="task-text"
                :class="{ completed: task.completed }"
                :value="task.text"
                type="text"
                :readonly="false"
                :validate="validateNonEmptyTitle"
                placeholder="输入标题..."
                @commit="handleTitleCommit(task, $event)"
                @invalid="handleTitleInvalid"
              />
              <div class="project-date-badge">
                <InlineEdit
                  type="date-range"
                  :startDate="task.startDate"
                  :endDate="task.endDate"
                  :display="() => `${formatShortDate(task.startDate)} - ${formatShortDate(task.endDate)}`"
                  :validate="validateDateRangeFactory()"
                  @commit="handleMoveProjectRange(task, $event)"
                  @invalid="handleTitleInvalid"
                />
              </div>
              <div class="priority-pill" :class="`p-${task.priority || 'low'}`">
                <InlineEdit
                  :value="task.priority || 'low'"
                  type="select"
                  :options="priorityOptions"
                  :display="(v) => getPriorityLabel(v)"
                  @commit="handlePriorityCommit(task, $event)"
                  @invalid="handleTitleInvalid"
                />
              </div>
              <button class="task-delete" @click.stop="handleDeleteTaskByTask(task)">×</button>
            </div>

            <!-- 进度条 + 模式切换 -->
            <div class="project-progress">
              <div class="project-progress-top">
                <div class="project-progress-text">
                  <span class="project-progress-percent">{{ getProjectProgress(task) }}%</span>
                  <span class="project-progress-sub" v-if="(task.progressMode || 'manual') === 'subtasks'">
                    （子待办：{{ getSubtaskStats(task).done }}/{{ getSubtaskStats(task).total }}）
                  </span>
                </div>
                <div class="progress-mode">
                  <button
                    type="button"
                    class="mode-btn"
                    :class="{ active: (task.progressMode || 'manual') === 'manual' }"
                    @click.stop="setProgressMode(task, 'manual')"
                  >手动</button>
                  <button
                    type="button"
                    class="mode-btn"
                    :class="{ active: (task.progressMode || 'manual') === 'subtasks' }"
                    @click.stop="setProgressMode(task, 'subtasks')"
                  >按子待办</button>
                </div>
              </div>

              <div
                class="progress-bar"
                :class="{ disabled: (task.progressMode || 'manual') !== 'manual' }"
                @click.stop="handleProgressClick(task, $event)"
                title="点击设置进度（手动模式）"
              >
                <div class="progress-fill" :style="{ width: getProjectProgress(task) + '%' }"></div>
              </div>
            </div>

            <!-- 子待办 -->
            <div class="subtasks">
              <button
                type="button"
                class="subtasks-toggle"
                @click.stop="toggleProjectExpand(task.id)"
              >
                子待办 {{ getSubtaskStats(task).done }}/{{ getSubtaskStats(task).total }}
                <span class="chevron" :class="{ open: !!expandedProjects[task.id] }">▾</span>
              </button>

              <div v-if="!!expandedProjects[task.id]" class="subtasks-panel">
                <div class="subtasks-input-row">
                  <input
                    class="subtask-input"
                    type="text"
                    :value="subtaskDrafts[task.id] || ''"
                    @input="subtaskDrafts = { ...subtaskDrafts, [task.id]: $event.target.value }"
                    @keydown.enter.prevent="addSubtask(task.id)"
                    placeholder="新增子待办..."
                    autocomplete="off"
                  >
                  <button type="button" class="subtask-add-btn" @click.stop="addSubtask(task.id)">添加</button>
                </div>

                <div v-if="getSubtasks(task).length === 0" class="subtasks-empty">暂无子待办</div>

                <div v-else class="subtasks-list">
                  <div
                    v-for="st in getSubtasks(task)"
                    :key="st.id"
                    class="subtask-item"
                    tabindex="0"
                    @keydown="handleSubtaskKeydown"
                  >
                    <div
                      class="subtask-checkbox"
                      :class="{ checked: st.completed }"
                      @click.stop="!isEditing(task.id, st.id) && toggleSubtask(task.id, st.id)"
                    ></div>
                    <div
                      v-if="!isEditing(task.id, st.id)"
                      class="subtask-text"
                      :class="{ completed: st.completed }"
                      @dblclick.stop="startEditSubtask(task.id, st)"
                      title="双击编辑"
                    >{{ st.text }}</div>
                    <input
                      v-else
                      class="subtask-edit"
                      type="text"
                      v-model="editingDraft"
                      @keydown.enter.prevent.stop="commitEditSubtask(task.id, st.id)"
                      @keydown.esc.prevent.stop="cancelEditSubtask()"
                      @blur="commitEditSubtask(task.id, st.id)"
                      autocomplete="off"
                    >
                    <button
                      type="button"
                      class="subtask-del-btn"
                      @click.stop="deleteSubtask(task.id, st.id)"
                    >×</button>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </TransitionGroup>
        <div v-else class="empty-state" style="padding: 16px 0;">
          <div class="empty-state-text" style="font-size: 13px; color: #666;">暂无跨天项目</div>
        </div>
      </div>

      <div class="daily-section">
        <div class="section-header">单日待办</div>
        <TransitionGroup name="task-fade" tag="div" class="daily-list" v-if="sortedDailyTasks.length > 0">
          <div
            v-for="(task, index) in sortedDailyTasks"
            :key="task.id"
            class="task-item"
            :class="`priority-${task.priority || 'low'}`"
          >
            <div 
              class="task-checkbox"
              :class="{ 'checked': task.completed }"
              @click="handleToggleTaskByTask(task)"
            ></div>
            <InlineEdit
              class="task-category-icon"
              :value="task.category || 'other'"
              type="select"
              :options="categoryOptions"
              :display="() => getCategoryIcon(task.category)"
              @commit="handleCategoryCommit(task, $event)"
              @invalid="handleTitleInvalid"
            />
            <InlineEdit
              class="task-text"
              :class="{ completed: task.completed }"
              :value="task.text"
              type="text"
              :readonly="false"
              :validate="validateNonEmptyTitle"
              placeholder="输入标题..."
              @commit="handleTitleCommit(task, $event)"
              @invalid="handleTitleInvalid"
            />
            <div class="daily-date-badge">
              <InlineEdit
                :value="task.startDate"
                type="date"
                :display="(v) => formatShortDate(v)"
                :validate="validateDateKey"
                @commit="handleMoveDailyDate(task, $event)"
                @invalid="handleTitleInvalid"
              />
            </div>
            <div class="priority-pill" :class="`p-${task.priority || 'low'}`">
              <InlineEdit
                :value="task.priority || 'low'"
                type="select"
                :options="priorityOptions"
                :display="(v) => getPriorityLabel(v)"
                @commit="handlePriorityCommit(task, $event)"
                @invalid="handleTitleInvalid"
              />
            </div>
            <button class="task-delete" @click="handleDeleteTaskByTask(task)">×</button>
          </div>
        </TransitionGroup>
        <div v-else class="empty-state" style="padding: 24px 0;">
          <div class="empty-state-icon">📝</div>
          <div class="empty-state-text">这一天还没有任务</div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'
import InlineEdit from './InlineEdit.vue'

const props = defineProps({
  tasks: {
    type: Array,
    default: () => []
  },
  selectedDate: {
    type: String,
    required: true
  }
})

const emit = defineEmits([
  'add-task',
  'delete-task',
  'toggle-task',
  'update-task',
  'show-toast',
  'move-task-date',
  'move-project-range',
  'add-subtask',
  'toggle-subtask',
  'delete-subtask',
  'update-subtask-text',
  'set-project-progress-mode',
  'set-project-progress'
])

function formatShortDate(dateKey) {
  if (!dateKey) return ''
  const d = new Date(`${dateKey}T00:00:00`)
  if (Number.isNaN(d.getTime())) return String(dateKey)
  return `${d.getMonth() + 1}.${String(d.getDate()).padStart(2, '0')}`
}

function validateDateKey(v) {
  const s = String(v || '').trim()
  if (!s) return { ok: false, message: '日期不能为空' }
  const d = new Date(`${s}T00:00:00`)
  if (Number.isNaN(d.getTime())) return { ok: false, message: '日期格式不合法' }
  return { ok: true }
}

function validateDateRangeFactory() {
  return ({ startDate, endDate }) => {
    const start = String(startDate || '').trim()
    const end = String(endDate || '').trim()
    if (!start || !end) return { ok: false, message: '日期不能为空' }
    if (end < start) return { ok: false, message: '结束日期不能早于开始日期' }
    return { ok: true }
  }
}

function handleMoveDailyDate(task, nextDateKey) {
  const dateKey = String(nextDateKey || '').trim()
  emit('move-task-date', { id: task.id, dateKey })
}

function handleMoveProjectRange(task, payload) {
  emit('move-project-range', {
    id: task.id,
    startDate: payload?.startDate,
    endDate: payload?.endDate
  })
}

// 注：当前 props.tasks 是“单日 + 跨天混排”（来自 App 的 currentTasks）
// 若仍用 index 去操作 tasksData[selectedDate] 会错位，所以统一用 id 操作。

// 输入相关
const taskInput = ref('')
const selectedCategory = ref('work')
const selectedPriority = ref('high')
const isProject = ref(false)
const projectStartDate = ref('')
const projectEndDate = ref('')
const expandedProjects = ref({})
const subtaskDrafts = ref({})
const editingSubtaskKey = ref(null)
const editingDraft = ref('')

// 分类图标映射
const categories = {
  work: { name: '工作', icon: '💼' },
  study: { name: '学习', icon: '📚' },
  life: { name: '生活', icon: '🏠' },
  other: { name: '其他', icon: '✨' }
}

const categoryOptions = [
  { value: 'work', label: '工作', icon: '💼' },
  { value: 'study', label: '学习', icon: '📚' },
  { value: 'life', label: '生活', icon: '🏠' },
  { value: 'other', label: '其他', icon: '✨' }
]

const priorityOptions = [
  { value: 'high', label: '高' },
  { value: 'medium', label: '中' },
  { value: 'low', label: '低' }
]

// 获取分类图标
function getCategoryIcon(category) {
  return categories[category]?.icon || categories.other.icon
}

function getPriorityLabel(priority) {
  if (priority === 'high') return '高'
  if (priority === 'medium') return '中'
  return '低'
}

// 格式化选中日期
const formatSelectedDate = computed(() => {
  const date = new Date(props.selectedDate)
  const weekdays = ['星期日', '星期一', '星期二', '星期三', '星期四', '星期五', '星期六']
  const year = date.getFullYear()
  const month = date.getMonth() + 1
  const day = date.getDate()
  const weekday = weekdays[date.getDay()]
  return `${year}年${month}月${day}日 ${weekday}`
})

// 任务计数文本
const tasksCountText = computed(() => {
  return `共 ${props.tasks.length} 个任务（${projectTasks.value.length} 个项目，${dailyTasks.value.length} 个待办）`
})

// 优先级排序权重
function getPriorityWeight(priority) {
  const weights = { high: 3, medium: 2, low: 1 }
  return weights[priority] || 1
}

const projectTasks = computed(() => {
  return props.tasks.filter(t => {
    const start = t.startDate || t.dateKey || t.date
    const end = t.endDate || start
    return !!start && !!end && start !== end
  })
})

const dailyTasks = computed(() => {
  return props.tasks.filter(t => {
    const start = t.startDate || t.dateKey || t.date
    const end = t.endDate || start
    return !start || !end || start === end
  })
})

const sortedProjectTasks = computed(() => {
  return [...projectTasks.value].sort((a, b) => {
    // 先按优先级，再按结束日期
    const p = getPriorityWeight(b.priority) - getPriorityWeight(a.priority)
    if (p !== 0) return p
    return String(a.endDate || '').localeCompare(String(b.endDate || ''))
  })
})

function getSubtasks(task) {
  return Array.isArray(task?.subtasks) ? task.subtasks : []
}

function getSubtaskStats(task) {
  const list = getSubtasks(task)
  const total = list.length
  const done = list.filter(s => s.completed).length
  return { total, done }
}

function getProjectProgress(task) {
  const mode = task?.progressMode || 'manual'
  if (mode === 'subtasks') {
    const { total, done } = getSubtaskStats(task)
    return total === 0 ? 0 : Math.floor((done / total) * 100)
  }
  const n = Number(task?.progress ?? 0)
  if (Number.isNaN(n)) return 0
  return Math.max(0, Math.min(100, Math.round(n)))
}

function toggleProjectExpand(projectId) {
  expandedProjects.value = {
    ...expandedProjects.value,
    [projectId]: !expandedProjects.value[projectId]
  }
}

function setProgressMode(task, mode) {
  emit('set-project-progress-mode', { projectId: task.id, mode })
}

function handleProgressClick(task, event) {
  const mode = task?.progressMode || 'manual'
  if (mode !== 'manual') return
  const el = event.currentTarget
  if (!el) return
  const rect = el.getBoundingClientRect()
  const ratio = (event.clientX - rect.left) / rect.width
  const progress = Math.max(0, Math.min(100, Math.round(ratio * 100)))
  emit('set-project-progress', { projectId: task.id, progress })
}

function addSubtask(projectId) {
  const text = String(subtaskDrafts.value[projectId] || '').trim()
  if (!text) return
  emit('add-subtask', { projectId, text })
  subtaskDrafts.value = { ...subtaskDrafts.value, [projectId]: '' }
}

function toggleSubtask(projectId, subtaskId) {
  emit('toggle-subtask', { projectId, subtaskId })
}

function deleteSubtask(projectId, subtaskId) {
  emit('delete-subtask', { projectId, subtaskId })
}

function validateNonEmptyTitle(v) {
  if (String(v || '').trim().length === 0) {
    return { ok: false, message: '标题内容不能为空' }
  }
  return { ok: true }
}

function handleTitleCommit(task, nextText) {
  const text = String(nextText || '').trim()
  emit('update-task', { id: task.id, patch: { text } })
}

function handleTitleInvalid(message) {
  emit('show-toast', message || '标题内容不能为空')
}

function handleCategoryCommit(task, v) {
  emit('update-task', { id: task.id, patch: { category: String(v) } })
}

function handlePriorityCommit(task, v) {
  emit('update-task', { id: task.id, patch: { priority: String(v) } })
}

function getEditKey(projectId, subtaskId) {
  return `${projectId}::${subtaskId}`
}

function isEditing(projectId, subtaskId) {
  return editingSubtaskKey.value === getEditKey(projectId, subtaskId)
}

function startEditSubtask(projectId, st) {
  if (!projectId || !st?.id) return
  editingSubtaskKey.value = getEditKey(projectId, st.id)
  editingDraft.value = st.text || ''
}

function cancelEditSubtask() {
  editingSubtaskKey.value = null
  editingDraft.value = ''
}

function commitEditSubtask(projectId, subtaskId) {
  const text = String(editingDraft.value || '').trim()
  if (!projectId || !subtaskId) return cancelEditSubtask()
  if (!text) return cancelEditSubtask()
  emit('update-subtask-text', { projectId, subtaskId, text })
  cancelEditSubtask()
}

function handleSubtaskKeydown(e) {
  const key = e.key
  if (key !== 'ArrowUp' && key !== 'ArrowDown') return
  e.preventDefault()
  const el = e.currentTarget
  if (!el || !el.parentElement) return
  const items = Array.from(el.parentElement.querySelectorAll('.subtask-item[tabindex="0"]'))
  const idx = items.indexOf(el)
  if (idx === -1) return
  const next = key === 'ArrowUp' ? items[idx - 1] : items[idx + 1]
  if (next) next.focus()
}

const sortedDailyTasks = computed(() => {
  return [...dailyTasks.value].sort((a, b) => {
    const priorityA = getPriorityWeight(a.priority || 'low')
    const priorityB = getPriorityWeight(b.priority || 'low')
    return priorityB - priorityA
  })
})

function formatDateRange(startDate, endDate) {
  if (!startDate || !endDate) return ''
  const s = new Date(`${startDate}T00:00:00`)
  const e = new Date(`${endDate}T00:00:00`)
  const ss = `${s.getMonth() + 1}.${String(s.getDate()).padStart(2, '0')}`
  const ee = `${e.getMonth() + 1}.${String(e.getDate()).padStart(2, '0')}`
  return `${ss} - ${ee}`
}

function getDefaultProjectDates(dateKey) {
  const start = dateKey
  const d = new Date(`${dateKey}T00:00:00`)
  d.setDate(d.getDate() + 1)
  const end = `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`
  return { start, end }
}

watch(
  () => props.selectedDate,
  (d) => {
    if (!d) return
    if (isProject.value) {
      // 跨天创建：首次进入默认填充开始日期为当前选中日期，结束日期保持为空（由用户选择）
      if (!projectStartDate.value) projectStartDate.value = d
    }
  },
  { immediate: true }
)

watch(isProject, (v) => {
  if (v) {
    // 重置效果：每次切到“跨天项目”，开始日期自动填当前选中日，结束日期置空
    projectStartDate.value = props.selectedDate
    projectEndDate.value = ''
  } else {
    projectStartDate.value = ''
    projectEndDate.value = ''
  }
})

// 添加任务
function handleAddTask() {
  if (!taskInput.value.trim()) return
  
  const taskData = {
    name: taskInput.value.trim(),
    text: taskInput.value.trim(),
    category: selectedCategory.value,
    priority: selectedPriority.value
  }

  // 跨天项目：带上开始/结束日期
  if (isProject.value) {
    if (!projectStartDate.value || !projectEndDate.value) {
      alert('请选择开始日期和结束日期')
      return
    }
    if (projectEndDate.value < projectStartDate.value) {
      alert('结束日期不能早于开始日期')
      return
    }
    taskData.startDate = projectStartDate.value
    taskData.endDate = projectEndDate.value
  }
  
  emit('add-task', taskData)
  
  // 清空输入
  taskInput.value = ''
}

function handleToggleTaskByTask(task) {
  if (!task) return
  emit('toggle-task', { id: task.id })
}

function handleDeleteTaskByTask(task) {
  if (!task) return
  emit('delete-task', { id: task.id })
}
</script>

<style scoped>
.tasks-section {
  background: #2d2d2d;
  border-radius: 16px;
  padding: 24px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.tasks-header {
  margin-bottom: 24px;
}

.tasks-date {
  font-size: 24px;
  font-weight: 700;
  color: #ffffff;
  margin-bottom: 8px;
}

.tasks-count {
  font-size: 14px;
  color: #888;
}

.task-input-form {
  display: flex;
  gap: 12px;
  margin-bottom: 16px;
}

/* 跨天项目切换（对齐原版 index.html） */
.project-toggle-section {
  margin-bottom: 16px;
}

.project-toggle {
  display: flex;
  align-items: center;
  gap: 10px;
  cursor: pointer;
  user-select: none;
  margin-bottom: 12px;
}

.project-toggle input[type="checkbox"] {
  display: none;
}

.toggle-slider {
  position: relative;
  width: 44px;
  height: 24px;
  background: #3d3d3d;
  border-radius: 12px;
  transition: all 0.3s ease;
  border: 2px solid #4d4d4d;
}

.toggle-slider::before {
  content: '';
  position: absolute;
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: #888;
  top: 1px;
  left: 1px;
  transition: all 0.3s ease;
}

.project-toggle input[type="checkbox"]:checked + .toggle-slider {
  background: #6c5ce7;
  border-color: #6c5ce7;
}

.project-toggle input[type="checkbox"]:checked + .toggle-slider::before {
  transform: translateX(20px);
  background: #fff;
}

.toggle-label {
  font-size: 14px;
  color: #e0e0e0;
  font-weight: 500;
}

.project-dates {
  display: flex;
  gap: 12px;
  margin-top: 12px;
  padding: 12px;
  background: rgba(61, 61, 61, 0.5);
  border-radius: 10px;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.date-input-group {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.date-label {
  font-size: 12px;
  color: #888;
  font-weight: 500;
}

.date-input {
  background: #3d3d3d;
  border: 2px solid #4d4d4d;
  border-radius: 8px;
  padding: 8px 12px;
  color: #e0e0e0;
  font-size: 14px;
  transition: all 0.2s;
  font-family: inherit;
}

.date-input:focus {
  outline: none;
  border-color: #6c5ce7;
  background: #404040;
}

.date-input::-webkit-calendar-picker-indicator {
  filter: invert(0.8);
  cursor: pointer;
}

.task-input {
  flex: 1;
  background: #3d3d3d;
  border: 2px solid #4d4d4d;
  border-radius: 10px;
  padding: 14px 18px;
  color: #e0e0e0;
  font-size: 15px;
  transition: all 0.2s;
}

.task-input:focus {
  outline: none;
  border-color: #6c5ce7;
  background: #404040;
}

.task-input::placeholder {
  color: #666;
}

.add-task-btn {
  background: #6c5ce7;
  border: none;
  border-radius: 10px;
  padding: 14px 28px;
  color: #fff;
  font-size: 15px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s;
}

.add-task-btn:hover {
  background: #5a4dd6;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(108, 92, 231, 0.4);
}

/* 分类和优先级选择器 */
.task-options {
  margin-bottom: 24px;
}

.category-buttons {
  display: flex;
  gap: 10px;
  margin-bottom: 12px;
}

.category-btn {
  flex: 1;
  background: #3d3d3d;
  border: 2px solid #4d4d4d;
  border-radius: 10px;
  padding: 10px 12px;
  color: #e0e0e0;
  font-size: 14px;
  cursor: pointer;
  transition: all 0.2s;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
}

.category-btn:hover {
  background: #404040;
  border-color: #5d5d5d;
}

.category-btn.active {
  background: #6c5ce7;
  border-color: #8b7ff0;
  color: #fff;
}

.category-btn .emoji {
  font-size: 16px;
}

.priority-selector {
  display: flex;
  gap: 8px;
  align-items: center;
}

.priority-label {
  font-size: 13px;
  color: #888;
  margin-right: 4px;
}

.priority-dot {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  border: 2px solid #4d4d4d;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
  color: rgba(136, 136, 136, 0.6);
  background: transparent;
  font-weight: 500;
}

.priority-dot:hover {
  transform: scale(1.1);
}

.priority-dot.priority-high {
  border-color: rgba(255, 71, 87, 0.4);
}

.priority-dot.priority-high:hover {
  border-color: rgba(255, 71, 87, 0.6);
  color: rgba(255, 71, 87, 0.8);
}

.priority-dot.priority-high.active {
  background: #ff4757;
  border-color: #ff4757;
  color: #fff;
  font-weight: 600;
  box-shadow: 0 0 12px rgba(255, 71, 87, 0.5), 0 0 24px rgba(255, 71, 87, 0.3);
}

.priority-dot.priority-medium {
  border-color: rgba(255, 193, 7, 0.4);
}

.priority-dot.priority-medium:hover {
  border-color: rgba(255, 193, 7, 0.6);
  color: rgba(255, 193, 7, 0.8);
}

.priority-dot.priority-medium.active {
  background: #ffc107;
  border-color: #ffc107;
  color: #fff;
  font-weight: 600;
  box-shadow: 0 0 12px rgba(255, 193, 7, 0.5), 0 0 24px rgba(255, 193, 7, 0.3);
}

.priority-dot.priority-low {
  border-color: rgba(33, 150, 243, 0.4);
}

.priority-dot.priority-low:hover {
  border-color: rgba(33, 150, 243, 0.6);
  color: rgba(33, 150, 243, 0.8);
}

.priority-dot.priority-low.active {
  background: #2196f3;
  border-color: #2196f3;
  color: #fff;
  font-weight: 600;
  box-shadow: 0 0 12px rgba(33, 150, 243, 0.5), 0 0 24px rgba(33, 150, 243, 0.3);
}

.tasks-list {
  flex: 1;
  overflow-y: auto;
  padding-right: 8px;
}

/* 分区容器 */
.tasks-list-container {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 24px;
  overflow-y: auto;
  padding-right: 8px;
}

.project-section,
.daily-section {
  display: flex;
  flex-direction: column;
}

.section-header {
  font-size: 16px;
  font-weight: 600;
  color: #fff;
  margin-bottom: 12px;
  padding-bottom: 8px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.project-list,
.daily-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.project-card {
  cursor: default;
  flex-direction: column;
  align-items: stretch;
  gap: 12px;
  padding: 14px 16px;
}

.project-main {
  display: flex;
  align-items: center;
  gap: 12px;
}

.project-progress {
  background: rgba(61, 61, 61, 0.35);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 12px;
  padding: 10px 12px;
}

.project-progress-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 8px;
}

.project-progress-text {
  display: flex;
  align-items: baseline;
  gap: 10px;
}

.project-progress-percent {
  font-size: 14px;
  font-weight: 700;
  color: #fff;
}

.project-progress-sub {
  font-size: 12px;
  color: rgba(224, 224, 224, 0.75);
}

.progress-mode {
  display: flex;
  gap: 8px;
}

.mode-btn {
  border: 1px solid rgba(255, 255, 255, 0.14);
  background: rgba(0, 0, 0, 0.15);
  color: rgba(224, 224, 224, 0.8);
  border-radius: 999px;
  padding: 6px 10px;
  font-size: 12px;
  cursor: pointer;
  transition: all 0.2s ease;
}

.mode-btn:hover {
  background: rgba(255, 255, 255, 0.08);
}

.mode-btn.active {
  background: rgba(108, 92, 231, 0.9);
  border-color: rgba(108, 92, 231, 0.9);
  color: #fff;
  box-shadow: 0 6px 18px rgba(108, 92, 231, 0.28);
}

.progress-bar {
  height: 10px;
  border-radius: 999px;
  background: rgba(0, 0, 0, 0.25);
  overflow: hidden;
  cursor: pointer;
}

.progress-bar.disabled {
  cursor: not-allowed;
  opacity: 0.65;
}

.progress-fill {
  height: 100%;
  width: 0%;
  border-radius: 999px;
  background: linear-gradient(90deg, rgba(108, 92, 231, 0.95), rgba(24, 144, 255, 0.9));
  transition: width 0.2s ease;
}

.subtasks {
  border-top: 1px solid rgba(255, 255, 255, 0.06);
  padding-top: 10px;
}

.subtasks-toggle {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  border: none;
  background: transparent;
  color: rgba(224, 224, 224, 0.85);
  font-size: 13px;
  cursor: pointer;
  padding: 6px 0;
}

.chevron {
  transition: transform 0.2s ease;
  opacity: 0.7;
}

.chevron.open {
  transform: rotate(180deg);
}

.subtasks-panel {
  margin-top: 10px;
  background: rgba(0, 0, 0, 0.16);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 12px;
  padding: 12px;
}

.subtasks-input-row {
  display: flex;
  gap: 10px;
  margin-bottom: 10px;
}

.subtask-input {
  flex: 1;
  background: #3d3d3d;
  border: 2px solid #4d4d4d;
  border-radius: 10px;
  padding: 10px 12px;
  color: #e0e0e0;
  font-size: 13px;
  transition: all 0.2s;
}

.subtask-input:focus {
  outline: none;
  border-color: #6c5ce7;
  background: #404040;
}

.subtask-add-btn {
  background: rgba(108, 92, 231, 0.9);
  border: none;
  border-radius: 10px;
  padding: 10px 14px;
  color: #fff;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.subtask-add-btn:hover {
  transform: translateY(-1px);
  box-shadow: 0 6px 16px rgba(108, 92, 231, 0.25);
}

.subtasks-empty {
  font-size: 12px;
  color: rgba(224, 224, 224, 0.55);
  padding: 6px 0 2px;
}

.subtasks-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.subtask-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px 10px;
  border-radius: 10px;
  background: rgba(61, 61, 61, 0.35);
  border: 1px solid rgba(255, 255, 255, 0.06);
  cursor: default;
  outline: none;
}

.subtask-item:focus {
  box-shadow: 0 0 0 2px rgba(108, 92, 231, 0.35);
}

.subtask-checkbox {
  width: 16px;
  height: 16px;
  border-radius: 4px;
  border: 2px solid rgba(255, 255, 255, 0.25);
  cursor: pointer;
  position: relative;
  flex: 0 0 auto;
}

.subtask-checkbox.checked {
  background: #6c5ce7;
  border-color: #6c5ce7;
}

.subtask-checkbox.checked::after {
  content: '';
  position: absolute;
  width: 6px;
  height: 10px;
  border: 2px solid #fff;
  border-top: none;
  border-left: none;
  transform: rotate(45deg);
  left: 4px;
  top: 0px;
}

.subtask-text {
  flex: 1;
  font-size: 13px;
  color: rgba(240, 240, 240, 0.92);
  line-height: 1.4;
  word-break: break-word;
}

.subtask-text.completed {
  color: rgba(224, 224, 224, 0.5);
  text-decoration: line-through;
}

.subtask-edit {
  flex: 1;
  background: rgba(0, 0, 0, 0.12);
  border: 1px solid rgba(255, 255, 255, 0.14);
  border-radius: 10px;
  padding: 8px 10px;
  color: rgba(240, 240, 240, 0.95);
  font-size: 13px;
  outline: none;
}

.subtask-edit:focus {
  border-color: rgba(108, 92, 231, 0.7);
  box-shadow: 0 0 0 2px rgba(108, 92, 231, 0.22);
}

.subtask-del-btn {
  width: 26px;
  height: 26px;
  border-radius: 8px;
  border: none;
  background: rgba(255, 77, 79, 0.12);
  color: rgba(255, 77, 79, 0.9);
  cursor: pointer;
  transition: all 0.2s ease;
  opacity: 0;
  pointer-events: none;
}

.subtask-item:hover .subtask-del-btn,
.subtask-item:focus .subtask-del-btn {
  opacity: 1;
  pointer-events: auto;
}

.subtask-del-btn:hover {
  background: rgba(255, 77, 79, 0.2);
}

.task-checkbox.readonly {
  opacity: 0.55;
  cursor: not-allowed;
}

.project-date-badge {
  font-size: 12px;
  color: #888;
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 6px 10px;
  background: rgba(0, 0, 0, 0.18);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 999px;
  white-space: nowrap;
  margin-left: auto;
}

.project-date-part {
  color: rgba(224, 224, 224, 0.85);
}

.project-date-sep {
  color: rgba(224, 224, 224, 0.35);
  user-select: none;
}

.daily-date-badge {
  margin-left: auto;
  display: inline-flex;
  align-items: center;
  padding: 6px 10px;
  background: rgba(0, 0, 0, 0.16);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 999px;
  color: rgba(224, 224, 224, 0.75);
}

.priority-pill {
  display: inline-flex;
  align-items: center;
  padding: 6px 10px;
  border-radius: 999px;
  border: 1px solid rgba(255, 255, 255, 0.08);
  background: rgba(0, 0, 0, 0.14);
  color: rgba(224, 224, 224, 0.85);
}

.priority-pill.p-high {
  border-color: rgba(255, 77, 79, 0.35);
  background: rgba(255, 77, 79, 0.12);
}

.priority-pill.p-medium {
  border-color: rgba(255, 193, 7, 0.35);
  background: rgba(255, 193, 7, 0.10);
}

.priority-pill.p-low {
  border-color: rgba(24, 144, 255, 0.35);
  background: rgba(24, 144, 255, 0.10);
}

.task-category-icon.inline-edit {
  cursor: default;
}

/* 列表“视觉残留”离场动画：左滑渐隐 */
.task-fade-leave-active {
  transition: transform 0.18s ease, opacity 0.18s ease;
}
.task-fade-leave-from {
  opacity: 1;
  transform: translateX(0);
}
.task-fade-leave-to {
  opacity: 0;
  transform: translateX(-14px);
}

.tasks-list::-webkit-scrollbar {
  width: 8px;
}

.tasks-list::-webkit-scrollbar-track {
  background: #2d2d2d;
  border-radius: 4px;
}

.tasks-list::-webkit-scrollbar-thumb {
  background: #4d4d4d;
  border-radius: 4px;
}

.tasks-list::-webkit-scrollbar-thumb:hover {
  background: #5d5d5d;
}

.task-item {
  background: #3d3d3d;
  border-radius: 12px;
  padding: 16px 20px;
  margin-bottom: 12px;
  display: flex;
  align-items: center;
  gap: 16px;
  transition: all 0.2s;
  border: 2px solid transparent;
  border-left: 4px solid transparent;
}

.task-item:hover {
  background: #404040;
  border-color: #4d4d4d;
  transform: translateX(4px);
}

.task-item.priority-high {
  background: rgba(255, 71, 87, 0.15);
  border-left-color: #ff4757;
}

.task-item.priority-high:hover {
  background: rgba(255, 71, 87, 0.2);
}

.task-item.priority-medium {
  background: rgba(255, 193, 7, 0.1);
  border-left-color: #ffc107;
}

.task-item.priority-medium:hover {
  background: rgba(255, 193, 7, 0.15);
}

.task-item.priority-low {
  background: rgba(33, 150, 243, 0.1);
  border-left-color: #2196f3;
}

.task-item.priority-low:hover {
  background: rgba(33, 150, 243, 0.15);
}

.task-category-icon {
  font-size: 18px;
  flex-shrink: 0;
}

.task-checkbox {
  width: 22px;
  height: 22px;
  border-radius: 6px;
  border: 2px solid #5d5d5d;
  cursor: pointer;
  position: relative;
  flex-shrink: 0;
  transition: all 0.2s;
}

.task-checkbox:hover {
  border-color: #6c5ce7;
}

.task-checkbox.checked {
  background: #6c5ce7;
  border-color: #6c5ce7;
}

.task-checkbox.checked::after {
  content: '✓';
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  color: #fff;
  font-size: 14px;
  font-weight: bold;
}

.task-text {
  flex: 1;
  font-size: 15px;
  color: #e0e0e0;
  word-break: break-word;
}

.task-text.completed {
  text-decoration: line-through;
  color: #888;
}

.task-delete {
  background: transparent;
  border: none;
  color: #ff6b6b;
  font-size: 18px;
  cursor: pointer;
  padding: 4px 8px;
  border-radius: 6px;
  transition: all 0.2s;
  opacity: 0;
}

.task-item:hover .task-delete {
  opacity: 1;
}

.task-delete:hover {
  background: rgba(255, 107, 107, 0.1);
  transform: scale(1.1);
}

.empty-state {
  text-align: center;
  padding: 60px 20px;
  color: #666;
}

.empty-state-icon {
  font-size: 48px;
  margin-bottom: 16px;
  opacity: 0.5;
}

.empty-state-text {
  font-size: 16px;
}
</style>
