<template>
  <div class="calendar-section">
    <div class="calendar-header">
      <button class="calendar-nav-btn" @click="prevMonth">‹</button>
      <div class="calendar-title">{{ currentMonth }}</div>
      <button class="calendar-nav-btn" @click="nextMonth">›</button>
    </div>
    
    <div class="calendar-weekdays">
      <div class="weekday" v-for="day in weekdays" :key="day">{{ day }}</div>
    </div>
    
    <!-- 月视图：保持现有 42 格，但跨天条按“每周一层跨列条”渲染（最多 3 行，溢出右下角 +N） -->
    <div class="calendar-weeks">
      <div
        v-for="(week, weekIndex) in weekLayouts"
        :key="`week-${weekIndex}-${week.weekStart}`"
        class="week-row"
      >
        <div class="week-grid">
          <div
            v-for="(day, colIndex) in week.days"
            :key="day.dateKey"
            class="calendar-day"
            :class="{
              'today': day.isToday,
              'selected': day.dateKey === selectedDate,
              'other-month': day.isOtherMonth
            }"
            @click="selectDate(day.dateKey, day.isOtherMonth)"
            @mouseenter="handleMouseEnter(day.dateKey, $event)"
            @mousemove="handleMouseMove($event)"
            @mouseleave="hoveredDate = null"
          >
            <span class="day-number">{{ day.day }}</span>
            
            <!-- 单日任务角标 -->
            <div 
              v-if="day.pendingCount > 0" 
              class="badge"
              :class="{ 'large': day.pendingCount > 9 }"
            >
              {{ day.pendingCount > 9 ? '9+' : day.pendingCount }}
            </div>

            <!-- 跨天条溢出提示：右下角 +N -->
            <div v-if="week.overflowCounts[colIndex] > 0" class="more-count">
              +{{ week.overflowCounts[colIndex] }}
            </div>
          </div>
        </div>

        <!-- 跨天条层：按周跨列显示（CSS Grid 跨列自动覆盖 gap，不会断裂） -->
        <div class="week-bars" aria-hidden="true">
          <div
            v-for="bar in week.bars"
            :key="bar.key"
            class="week-bar"
            :class="[
              `priority-${bar.priority || 'medium'}`,
              { 'is-start': bar.isStart, 'is-end': bar.isEnd, 'is-done': bar.completed }
            ]"
            :style="{
              gridColumn: `${bar.startCol + 1} / ${bar.endCol + 2}`,
              gridRow: `${bar.row + 1}`
            }"
            :title="bar.text"
          >
            <span class="week-bar-text">{{ bar.text }}</span>
          </div>
        </div>
      </div>
    </div>
    
    <!-- 悬浮预览窗 - 使用 Transition 实现平滑动画 -->
    <Transition name="tooltip-fade">
      <div 
        v-if="hoveredDate && activeDayTasks.length > 0"
        class="calendar-tooltip"
        :style="{ left: mousePos.x + 'px', top: mousePos.y + 'px' }"
      >
        <div class="calendar-tooltip-header">{{ formatDate(new Date(hoveredDate)) }}</div>
        <div class="calendar-tooltip-sections">
          <div v-if="tooltipDailyTasks.length > 0" class="calendar-tooltip-section">
            <div class="calendar-tooltip-section-title">当日待办</div>
            <ul class="calendar-tooltip-tasks">
              <li 
                v-for="task in tooltipDailyTasks" 
                :key="task.id"
                class="calendar-tooltip-task"
                :class="{ 'is-done': task.completed }"
              >
                {{ task.text }}
              </li>
            </ul>
          </div>

          <div v-if="tooltipProjectTasks.length > 0" class="calendar-tooltip-section">
            <div class="calendar-tooltip-section-title">跨天项目</div>
            <ul class="calendar-tooltip-tasks">
              <li 
                v-for="task in tooltipProjectTasks" 
                :key="task.id"
                class="calendar-tooltip-task"
                :class="{ 'is-done': task.completed }"
              >
                <span class="task-title">{{ task.text }}</span>
                <span class="task-range">{{ formatShortDateKey(getTaskStartDate(task)) }} - {{ formatShortDateKey(getTaskEndDate(task)) }}</span>
              </li>
            </ul>
          </div>
        </div>
      </div>
      <div 
        v-else-if="hoveredDate && activeDayTasks.length === 0"
        class="calendar-tooltip"
        :style="{ left: mousePos.x + 'px', top: mousePos.y + 'px' }"
      >
        <div class="calendar-tooltip-header">{{ formatDate(new Date(hoveredDate)) }}</div>
        <div class="calendar-tooltip-empty">暂无待办</div>
      </div>
    </Transition>
  </div>
</template>

<script setup>
import { ref, computed, nextTick } from 'vue'

const props = defineProps({
  selectedDate: {
    type: String,
    required: true
  },
  tasks: {
    type: Array,
    default: () => []
  },
  hoveredTaskId: {
    type: String,
    default: null
  }
})

const emit = defineEmits(['update:selectedDate'])

const weekdays = ['日', '一', '二', '三', '四', '五', '六']
const currentDate = ref(new Date())

const MAX_WEEK_BAR_ROWS = 2

// 悬浮状态定义
const hoveredDate = ref(null)
const mousePos = ref({ x: 0, y: 0 })

// 计算当前月份显示
const currentMonth = computed(() => {
  const year = currentDate.value.getFullYear()
  const month = currentDate.value.getMonth() + 1
  return `${year}年${month}月`
})

// 格式化日期为 YYYY-MM-DD
function formatDateKey(date) {
  if (!date) return ''
  const d = new Date(date)
  const year = d.getFullYear()
  const month = String(d.getMonth() + 1).padStart(2, '0')
  const day = String(d.getDate()).padStart(2, '0')
  return `${year}-${month}-${day}`
}

// 格式化日期显示
function formatDate(date) {
  const weekdays = ['星期日', '星期一', '星期二', '星期三', '星期四', '星期五', '星期六']
  const year = date.getFullYear()
  const month = date.getMonth() + 1
  const day = date.getDate()
  const weekday = weekdays[date.getDay()]
  return `${year}年${month}月${day}日 ${weekday}`
}

function formatShortDateKey(dateKey) {
  if (!dateKey) return ''
  const d = new Date(`${dateKey}T00:00:00`)
  if (Number.isNaN(d.getTime())) return String(dateKey)
  return `${d.getMonth() + 1}.${String(d.getDate()).padStart(2, '0')}`
}

// 获取指定日期的未完成单日任务数量（用于角标显示）
function getPendingTaskCount(dateKey) {
  let count = 0
  props.tasks.forEach(task => {
    if (!task.completed) {
      const startDate = getTaskStartDate(task)
      const endDate = getTaskEndDate(task)
      // 只统计单日任务（startDate === endDate）
      if (startDate && endDate && startDate === endDate && dateKey === startDate) {
        count++
      }
    }
  })
  return count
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

// 获取任务的开始日期（统一格式为 YYYY-MM-DD）
function getTaskStartDate(task) {
  let startDate = task.startDate
  if (!startDate) {
    if (task.date) {
      startDate = typeof task.date === 'string' ? task.date : formatDateKey(new Date(task.date))
    } else if (task.dateKey) {
      startDate = task.dateKey
    }
  }
  if (startDate && typeof startDate !== 'string') {
    startDate = formatDateKey(new Date(startDate))
  }
  return startDate || ''
}

// 获取任务的结束日期（统一格式为 YYYY-MM-DD）
function getTaskEndDate(task) {
  let endDate = task.endDate
  if (!endDate) {
    endDate = getTaskStartDate(task) // 单日任务：结束日期等于开始日期
  }
  if (endDate && typeof endDate !== 'string') {
    endDate = formatDateKey(new Date(endDate))
  }
  return endDate || ''
}

// 注：跨天条已改为“按周跨列”渲染（weekLayouts），不再按单格取条

function dateKeyToLocalDate(dateKey) {
  return new Date(`${dateKey}T00:00:00`)
}

function diffDays(aKey, bKey) {
  const a = dateKeyToLocalDate(aKey)
  const b = dateKeyToLocalDate(bKey)
  return Math.round((a.getTime() - b.getTime()) / 86400000)
}

function getPriorityWeight(priority) {
  const weights = { high: 3, medium: 2, low: 1 }
  return weights[priority] || 1
}

const calendarWeeks = computed(() => {
  const days = calendarDays.value
  const weeks = []
  for (let i = 0; i < days.length; i += 7) {
    weeks.push(days.slice(i, i + 7))
  }
  return weeks
})

// 每周跨天条布局：最多 3 行，超出按天统计 +N（右下角）
const weekLayouts = computed(() => {
  const crossDayTasks = props.tasks
    .map(t => ({
      ...t,
      startKey: getTaskStartDate(t),
      endKey: getTaskEndDate(t)
    }))
    .filter(t => t.startKey && t.endKey && t.startKey !== t.endKey)
    .sort((a, b) => {
      const p = getPriorityWeight(b.priority) - getPriorityWeight(a.priority)
      if (p !== 0) return p
      return String(a.startKey).localeCompare(String(b.startKey))
    })

  return calendarWeeks.value.map((weekDays, weekIndex) => {
    const weekStart = weekDays[0]?.dateKey || ''
    const weekEnd = weekDays[6]?.dateKey || ''

    const rows = Array.from({ length: MAX_WEEK_BAR_ROWS }, () => Array(7).fill(false))
    const bars = []
    const overflowCounts = Array(7).fill(0)

    crossDayTasks.forEach(task => {
      const startKey = task.startKey
      const endKey = task.endKey
      if (!startKey || !endKey) return

      // 不在本周范围内
      if (endKey < weekStart || startKey > weekEnd) return

      const clippedStart = startKey < weekStart ? weekStart : startKey
      const clippedEnd = endKey > weekEnd ? weekEnd : endKey

      const startCol = Math.max(0, Math.min(6, diffDays(clippedStart, weekStart)))
      const endCol = Math.max(0, Math.min(6, diffDays(clippedEnd, weekStart)))
      if (endCol < startCol) return

      // 找可用行
      let placedRow = -1
      for (let r = 0; r < MAX_WEEK_BAR_ROWS; r++) {
        let ok = true
        for (let c = startCol; c <= endCol; c++) {
          if (rows[r][c]) {
            ok = false
            break
          }
        }
        if (ok) {
          placedRow = r
          for (let c = startCol; c <= endCol; c++) rows[r][c] = true
          break
        }
      }

      if (placedRow === -1) {
        // 溢出：按天计数，右下角显示 +N
        for (let c = startCol; c <= endCol; c++) overflowCounts[c] += 1
        return
      }

      bars.push({
        key: `${task.id}-${weekIndex}-${startCol}-${endCol}-${placedRow}`,
        id: task.id,
        text: task.text,
        priority: task.priority || 'medium',
        completed: !!task.completed,
        startCol,
        endCol,
        row: placedRow,
        // 只有真的开始/结束在本周内才做圆角（跨周连续时边缘直角）
        isStart: clippedStart === startKey,
        isEnd: clippedEnd === endKey
      })
    })

    return {
      weekStart,
      days: weekDays,
      bars,
      overflowCounts
    }
  })
})

// 计算日历天数
const calendarDays = computed(() => {
  const year = currentDate.value.getFullYear()
  const month = currentDate.value.getMonth()
  
  const firstDay = new Date(year, month, 1)
  const lastDay = new Date(year, month + 1, 0)
  const firstDayWeek = firstDay.getDay()
  const daysInMonth = lastDay.getDate()
  const prevMonthLastDay = new Date(year, month, 0).getDate()
  
  const today = formatDateKey(new Date())
  const days = []
  
  // 上个月的日期
  for (let i = firstDayWeek - 1; i >= 0; i--) {
    const day = prevMonthLastDay - i
    const date = new Date(year, month - 1, day)
    const dateKey = formatDateKey(date)
    
    days.push({
      day,
      dateKey,
      isToday: dateKey === today,
      isOtherMonth: true,
      pendingCount: getPendingTaskCount(dateKey)
    })
  }
  
  // 当前月的日期
  for (let day = 1; day <= daysInMonth; day++) {
    const date = new Date(year, month, day)
    const dateKey = formatDateKey(date)
    
    days.push({
      day,
      dateKey,
      isToday: dateKey === today,
      isOtherMonth: false,
      pendingCount: getPendingTaskCount(dateKey)
    })
  }
  
  // 下个月的日期（填满6行）
  const totalCells = days.length
  const remainingCells = 42 - totalCells
  for (let day = 1; day <= remainingCells; day++) {
    const date = new Date(year, month + 1, day)
    const dateKey = formatDateKey(date)
    
    days.push({
      day,
      dateKey,
      isToday: dateKey === today,
      isOtherMonth: true,
      pendingCount: getPendingTaskCount(dateKey)
    })
  }
  
  return days
})

// 选择日期
function selectDate(dateKey, isOtherMonth) {
  emit('update:selectedDate', dateKey)
  if (isOtherMonth) {
    const date = new Date(dateKey)
    currentDate.value = new Date(date.getFullYear(), date.getMonth(), 1)
  }
}

// 上一个月
function prevMonth() {
  currentDate.value = new Date(currentDate.value.getFullYear(), currentDate.value.getMonth() - 1, 1)
}

// 下一个月
function nextMonth() {
  currentDate.value = new Date(currentDate.value.getFullYear(), currentDate.value.getMonth() + 1, 1)
}

// 计算属性：根据 hoveredDate 自动筛选该日期的所有任务（支持跨天任务）
const activeDayTasks = computed(() => {
  if (!hoveredDate.value) return []
  
  const dateKey = hoveredDate.value
  const tasks = []
  
  // 使用统一的跨天判断逻辑收集任务
  props.tasks.forEach(task => {
    if (isTaskOnDate(task, dateKey)) {
      tasks.push(task)
    }
  })
  
  return tasks
})

const tooltipDailyTasks = computed(() => {
  return activeDayTasks.value.filter(task => {
    const s = getTaskStartDate(task)
    const e = getTaskEndDate(task)
    return !!s && !!e && s === e
  })
})

const tooltipProjectTasks = computed(() => {
  return activeDayTasks.value.filter(task => {
    const s = getTaskStartDate(task)
    const e = getTaskEndDate(task)
    return !!s && !!e && s !== e
  })
})

// 处理鼠标进入日期格子
function handleMouseEnter(dateKey, event) {
  hoveredDate.value = dateKey
  handleMouseMove(event)
}

// 处理鼠标移动，实时更新 tooltip 位置
function handleMouseMove(event) {
  if (!hoveredDate.value) return
  
  // 实时记录鼠标坐标
  mousePos.value = {
    x: event.clientX,
    y: event.clientY
  }
  
  // 使用 nextTick 确保 DOM 更新后再计算位置
  nextTick(() => {
    adjustTooltipPosition(event)
  })
}

// 调整 Tooltip 位置，防止溢出
function adjustTooltipPosition(event) {
  const tooltip = document.querySelector('.calendar-tooltip')
  if (!tooltip) return
  
  const tooltipRect = tooltip.getBoundingClientRect()
  const viewportWidth = window.innerWidth
  const viewportHeight = window.innerHeight
  const padding = 10
  
  let x = event.clientX + 15 // 鼠标右侧偏移
  let y = event.clientY + 15 // 鼠标下方偏移
  
  // 防止超出右边界
  if (x + tooltipRect.width > viewportWidth - padding) {
    x = event.clientX - tooltipRect.width - 15 // 显示在鼠标左侧
  }
  
  // 防止超出左边界
  if (x < padding) {
    x = padding
  }
  
  // 防止超出下边界
  if (y + tooltipRect.height > viewportHeight - padding) {
    y = event.clientY - tooltipRect.height - 15 // 显示在鼠标上方
  }
  
  // 防止超出上边界
  if (y < padding) {
    y = padding
  }
  
  mousePos.value = { x, y }
}
</script>

<style scoped>
.calendar-section {
  background: #2d2d2d;
  border-radius: 16px;
  padding: 24px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
  overflow-y: auto;
  position: relative;
}

.calendar-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.calendar-nav-btn {
  background: #3d3d3d;
  border: none;
  color: #e0e0e0;
  width: 36px;
  height: 36px;
  border-radius: 8px;
  cursor: pointer;
  font-size: 18px;
  transition: all 0.2s;
  display: flex;
  align-items: center;
  justify-content: center;
}

.calendar-nav-btn:hover {
  background: #4d4d4d;
  transform: scale(1.05);
}

.calendar-title {
  font-size: 18px;
  font-weight: 600;
  color: #ffffff;
}

.calendar-weekdays {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 8px;
  margin-bottom: 12px;
}

.weekday {
  text-align: center;
  font-size: 12px;
  color: #888;
  font-weight: 500;
  padding: 8px 0;
}

.calendar-weeks {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.week-row {
  position: relative;
}

.week-grid {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 8px;
  position: relative;
  z-index: 3;
}

.calendar-day {
  aspect-ratio: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: flex-start;
  border-radius: 10px;
  cursor: pointer;
  font-size: 14px;
  transition: all 0.2s;
  background: transparent;
  border: 2px solid transparent;
  color: #b0b0b0;
  position: relative;
  padding: 4px;
  overflow: visible;
}

.calendar-day:hover {
  background: #3d3d3d;
  transform: scale(1.1);
}

.calendar-day.other-month {
  color: #555;
}

.calendar-day.today {
  background: #4a9eff;
  color: #fff;
  font-weight: 600;
}

.calendar-day.selected {
  background: #6c5ce7;
  color: #fff;
  font-weight: 600;
  border-color: #8b7ff0;
  animation: breathing 2s ease-in-out infinite;
}

@keyframes breathing {
  0%, 100% {
    box-shadow: 0 0 0 0 rgba(108, 92, 231, 0.7);
  }
  50% {
    box-shadow: 0 0 0 8px rgba(108, 92, 231, 0);
  }
}

.day-number {
  position: relative;
  z-index: 6;
}

/* 右上角角标样式 */
.calendar-day .badge {
  position: absolute;
  top: -4px;
  right: -4px;
  min-width: 18px;
  height: 18px;
  background: #ff4d4f;
  border-radius: 9px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 10px;
  font-weight: 700;
  color: #fff;
  padding: 0 5px;
  box-shadow: 0 2px 6px rgba(255, 77, 79, 0.5);
  line-height: 1;
  z-index: 10;
  pointer-events: none;
  white-space: nowrap;
}

.calendar-day.selected .badge,
.calendar-day.today .badge {
  box-shadow: 0 2px 8px rgba(255, 77, 79, 0.7);
}

.calendar-day .badge.large {
  min-width: 22px;
  font-size: 9px;
  padding: 0 4px;
}

/* 右下角 +N 溢出提示 */
.more-count {
  position: absolute;
  right: 6px;
  bottom: 6px;
  font-size: 12px;
  font-weight: 600;
  color: rgba(224, 224, 224, 0.9);
  background: rgba(0, 0, 0, 0.35);
  border: 1px solid rgba(255, 255, 255, 0.08);
  padding: 1px 6px;
  border-radius: 999px;
  z-index: 7;
  pointer-events: none;
}

/* 每周跨天条层：Grid 跨列会自动覆盖 gap，实现无缝连续 */
.week-bars {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 4px;
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 8px; /* 必须与 week-grid 保持一致 */
  grid-auto-rows: 18px;
  row-gap: 4px;
  pointer-events: none;
  z-index: 4;
  padding: 0;
}

.week-bar {
  height: 18px;
  display: flex;
  align-items: center;
  padding: 0 8px;
  border-radius: 0;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.12);
  opacity: 0.88;
}

.week-bar.is-start {
  border-top-left-radius: 8px;
  border-bottom-left-radius: 8px;
}

.week-bar.is-end {
  border-top-right-radius: 8px;
  border-bottom-right-radius: 8px;
}

.week-bar.is-done {
  opacity: 0.45;
  filter: saturate(0.7);
}

.week-bar-text {
  font-size: 12px;
  font-weight: 600;
  color: rgba(255, 255, 255, 0.95);
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.25);
}

.week-bar.priority-high {
  background: rgba(255, 77, 79, 0.55);
}

.week-bar.priority-medium {
  background: rgba(255, 193, 7, 0.5);
}

.week-bar.priority-low {
  background: rgba(24, 144, 255, 0.5);
}

/* 悬浮预览窗样式 - Glassmorphism */
.calendar-tooltip {
  position: fixed;
  background: rgba(45, 45, 45, 0.85);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  border-radius: 12px;
  padding: 12px 16px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.4), 0 0 0 1px rgba(255, 255, 255, 0.1);
  z-index: 10000;
  pointer-events: none;
  max-width: 280px;
  min-width: 200px;
}

.calendar-tooltip-header {
  font-size: 13px;
  font-weight: 600;
  color: #fff;
  margin-bottom: 10px;
  padding-bottom: 8px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.calendar-tooltip-tasks {
  list-style: none;
  margin: 0;
  padding: 0;
}

.calendar-tooltip-sections {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.calendar-tooltip-section-title {
  font-size: 12px;
  font-weight: 700;
  color: rgba(224, 224, 224, 0.8);
  margin-bottom: 8px;
  letter-spacing: 0.2px;
}

.calendar-tooltip-task {
  font-size: 12px;
  color: #e0e0e0;
  margin-bottom: 6px;
  padding: 4px 0;
  line-height: 1.4;
  word-break: break-word;
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 10px;
}

.calendar-tooltip-task .task-title {
  flex: 1;
  min-width: 0;
}

.calendar-tooltip-task .task-range {
  flex: 0 0 auto;
  font-size: 11px;
  color: rgba(224, 224, 224, 0.55);
  white-space: nowrap;
}

.calendar-tooltip-task:last-child {
  margin-bottom: 0;
}

.calendar-tooltip-task.is-done {
  text-decoration: line-through;
  color: #888;
  opacity: 0.6;
}

/* Transition 动画 */
.tooltip-fade-enter-active,
.tooltip-fade-leave-active {
  transition: opacity 0.2s ease, transform 0.2s ease;
}

.tooltip-fade-enter-from {
  opacity: 0;
  transform: translateY(-5px);
}

.tooltip-fade-leave-to {
  opacity: 0;
  transform: translateY(-5px);
}

.calendar-tooltip-empty {
  font-size: 12px;
  color: #888;
  font-style: italic;
  text-align: center;
  padding: 8px 0;
}
</style>
