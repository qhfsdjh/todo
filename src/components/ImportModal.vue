<template>
  <div v-if="show" class="modal-overlay" @click.self="close">
    <div class="modal">
      <div class="modal-header">批量导入待办</div>
      <div class="modal-body">
        <div v-if="!showPreview" id="bulkImportInputSection">
          <textarea 
            class="modal-textarea" 
            v-model="importText"
            placeholder="请输入待办任务，每行一个任务&#10;例如：&#10;12.26&#10;完成项目报告 /工作 /高&#10;准备会议材料 /工作 /中&#10;12.27&#10;买菜 /生活 /低"
          ></textarea>
        </div>
        <div v-else id="bulkImportPreviewSection">
          <div class="preview-header">预览解析结果</div>
          <div class="preview-content" id="bulkImportPreview">
            <div v-for="(group, dateKey) in previewGroups" :key="dateKey" class="preview-date-group">
              <div class="preview-date-title">{{ formatPreviewDate(group[0]) }}</div>
              <div 
                v-for="task in group" 
                :key="task.id"
                class="preview-task-item"
                :class="{ 'preview-project': task.startDate && task.endDate && task.startDate !== task.endDate }"
              >
                <div class="preview-task-text">
                  {{ task.text }}
                  <span v-if="task.startDate && task.endDate && task.startDate !== task.endDate" style="color: #888; font-size: 11px; margin-left: 8px;">
                    (跨天项目)
                  </span>
                </div>
                <div class="preview-task-category">{{ getCategoryName(task.category) }}</div>
                <div class="preview-task-priority" :class="task.priority || 'medium'">
                  {{ getPriorityName(task.priority) }}
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
      <div class="modal-footer">
        <button v-if="!showPreview" class="modal-btn modal-btn-cancel" @click="close">取消</button>
        <button v-if="!showPreview" class="modal-btn modal-btn-parse" @click="handleParse">确认解析</button>
        <button v-if="showPreview" class="modal-btn modal-btn-confirm" @click="handleConfirm">采用</button>
        <button v-if="showPreview" class="modal-btn modal-btn-cancel" @click="cancelPreview">取消</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  show: {
    type: Boolean,
    default: false
  },
  selectedDate: {
    type: String,
    required: true
  }
})

const emit = defineEmits(['close', 'import'])

const importText = ref('')
const showPreview = ref(false)
const parsedTasks = ref([])
const previewGroups = ref({})

// 格式化日期为 YYYY-MM-DD
function formatDateKey(date) {
  if (!date) return ''
  const d = new Date(date)
  const year = d.getFullYear()
  const month = String(d.getMonth() + 1).padStart(2, '0')
  const day = String(d.getDate()).padStart(2, '0')
  return `${year}-${month}-${day}`
}

// 解析日期区间（返回对象 {startDate, endDate} 或 null）
// 支持格式：1.1-1.5, 12.30-1.05, 12.30至1.05
function parseDateRange(line) {
  const trimmed = line.trim()
  
  // 匹配日期区间格式：1.1-1.5, 12.30-1.05, 12.30至1.05, 12-30至1-05
  // 支持多种分隔符：-、至、到
  const rangePattern = /^(\d{1,2})[.\-\/](\d{1,2})[\s]*[至到\-]+[\s]*(\d{1,2})[.\-\/](\d{1,2})$/
  const rangeMatch = trimmed.match(rangePattern)
  
  if (rangeMatch) {
    const month1 = parseInt(rangeMatch[1])
    const day1 = parseInt(rangeMatch[2])
    const month2 = parseInt(rangeMatch[3])
    const day2 = parseInt(rangeMatch[4])
    
    // 验证月份和日期有效性
    if (month1 < 1 || month1 > 12 || day1 < 1 || day1 > 31 ||
        month2 < 1 || month2 > 12 || day2 < 1 || day2 > 31) {
      return null
    }
    
    // 强制年份对齐：使用 props.selectedDate 的年份或当前系统年份
    // 移除所有自动设为"明年"的逻辑
    let year
    if (props.selectedDate) {
      const selectedDateObj = new Date(props.selectedDate)
      year = selectedDateObj.getFullYear()
    } else {
      const today = new Date()
      year = today.getFullYear()
    }
    
    // 解析开始日期
    let startDate = new Date(year, month1 - 1, day1)
    if (startDate.getMonth() !== month1 - 1 || startDate.getDate() !== day1) {
      return null
    }
    
    // 解析结束日期
    let endDate = new Date(year, month2 - 1, day2)
    if (endDate.getMonth() !== month2 - 1 || endDate.getDate() !== day2) {
      return null
    }
    
    // 如果结束日期在开始日期之前，可能是跨年（如 12.30-1.5）
    if (endDate < startDate) {
      endDate = new Date(year + 1, month2 - 1, day2)
    }
    
    startDate.setHours(0, 0, 0, 0)
    endDate.setHours(0, 0, 0, 0)
    
    return { startDate, endDate }
  }
  
  return null
}

// 解析带日期的任务行（支持 1.1 任务内容 和 1.1-1.5 项目内容 格式）
function parseTaskWithDate(line) {
  const trimmed = line.trim()
  
  // 核心正则：匹配日期范围 + 任务内容
  // 格式1: 1.1-1.5 项目内容 /工作 /高
  // 格式2: 1.1 任务内容 /工作 /高
  // 格式3: 1.1-1.5 项目内容（无标签）
  // 支持分隔符：-、至、到
  const taskWithDatePattern = /^(\d{1,2})[.\-\/](\d{1,2})(?:[\s]*[至到\-]+[\s]*(\d{1,2})[.\-\/](\d{1,2}))?\s+(.+)$/
  const match = trimmed.match(taskWithDatePattern)
  
  if (!match) return null
  
  const month1 = parseInt(match[1])
  const day1 = parseInt(match[2])
  const month2 = match[3] ? parseInt(match[3]) : null
  const day2 = match[4] ? parseInt(match[4]) : null
  let taskContent = match[5] || ''
  
  // 验证月份和日期有效性
  if (month1 < 1 || month1 > 12 || day1 < 1 || day1 > 31) {
    return null
  }
  
  if (month2 !== null && (month2 < 1 || month2 > 12 || day2 < 1 || day2 > 31)) {
    return null
  }
  
  // 强制年份对齐：使用 props.selectedDate 的年份或当前系统年份
  // 移除所有自动设为"明年"的逻辑
  let year
  if (props.selectedDate) {
    const selectedDateObj = new Date(props.selectedDate)
    year = selectedDateObj.getFullYear()
  } else {
    const today = new Date()
    year = today.getFullYear()
  }
  
  // 解析开始日期：直接提取月/日并构造 Date 对象
  let startDate = new Date(year, month1 - 1, day1)
  if (startDate.getMonth() !== month1 - 1 || startDate.getDate() !== day1) {
    return null // 日期无效
  }
  
  // 解析结束日期（如果有）
  let endDate = null
  if (month2 !== null && day2 !== null) {
    // 跨天项目：解析结束日期
    // 简化逻辑：直接使用相同年份，如果结束日期在开始日期之前，则加一年（跨年情况）
    let endYear = year
    endDate = new Date(endYear, month2 - 1, day2)
    
    // 验证日期有效性
    if (endDate.getMonth() !== month2 - 1 || endDate.getDate() !== day2) {
      return null
    }
    
    // 如果结束日期在开始日期之前，可能是跨年（如 12.30-1.5）
    if (endDate < startDate) {
      endYear = year + 1
      endDate = new Date(endYear, month2 - 1, day2)
    }
  } else {
    // 单日任务：endDate 必须等于 startDate
    endDate = new Date(startDate)
  }
  
  // 确保时间部分为 00:00:00
  startDate.setHours(0, 0, 0, 0)
  endDate.setHours(0, 0, 0, 0)
  
  // 从任务内容中提取标签（/工作 /高 等）
  // 移除末尾的 / 开头的标签
  const labelPattern = /\s*\/\s*([^\/]+)(?:\s*\/\s*([^\/]+))?$/
  const labelMatch = taskContent.match(labelPattern)
  
  let category = 'other'
  let priority = 'medium'
  
  if (labelMatch) {
    // 移除标签部分
    taskContent = taskContent.replace(labelPattern, '').trim()
    
    // 解析分类（第一个标签）
    if (labelMatch[1]) {
      const categoryText = labelMatch[1].trim()
      if (categoryText === '工作' || categoryText === 'work') {
        category = 'work'
      } else if (categoryText === '学习' || categoryText === 'study') {
        category = 'study'
      } else if (categoryText === '生活' || categoryText === 'life') {
        category = 'life'
      } else if (categoryText === '其他' || categoryText === 'other') {
        category = 'other'
      }
    }
    
    // 解析优先级（第二个标签）
    if (labelMatch[2]) {
      const priorityText = labelMatch[2].trim()
      if (priorityText === '高' || priorityText === 'high') {
        priority = 'high'
      } else if (priorityText === '中' || priorityText === 'medium') {
        priority = 'medium'
      } else if (priorityText === '低' || priorityText === 'low') {
        priority = 'low'
      }
    }
  }
  
  return {
    startDate,
    endDate,
    text: taskContent,
    category,
    priority
  }
}

// 解析日期行
function parseDateLine(line) {
  const trimmed = line.trim()
  
  // 匹配日期格式：12.26, 12-26, 12/26 (MM.DD, MM-DD, MM/DD)
  const datePattern = /^(\d{1,2})[.\-\/](\d{1,2})$/
  const dateMatch = trimmed.match(datePattern)
  if (dateMatch) {
    const month = parseInt(dateMatch[1])
    const day = parseInt(dateMatch[2])
    
    // 验证月份和日期有效性
    if (month < 1 || month > 12 || day < 1 || day > 31) {
      return null
    }
    
    // 强制年份对齐：使用 props.selectedDate 的年份或当前系统年份
    // 移除所有自动设为"明年"的逻辑
    let year
    if (props.selectedDate) {
      const selectedDateObj = new Date(props.selectedDate)
      year = selectedDateObj.getFullYear()
    } else {
      const today = new Date()
      year = today.getFullYear()
    }
    
    // JS Date 的月份从 0 开始，所以需要减 1
    const date = new Date(year, month - 1, day)
    
    // 验证日期是否有效（处理2月30日等情况）
    if (date.getMonth() !== month - 1 || date.getDate() !== day) {
      return null
    }
    
    return date
  }
  
  // 匹配相对日期
  const today = new Date()
  today.setHours(0, 0, 0, 0)
  
  if (trimmed === '今天' || trimmed === '今日') {
    return new Date(today)
  }
  
  if (trimmed === '明天' || trimmed === '明日') {
    const tomorrow = new Date(today)
    tomorrow.setDate(tomorrow.getDate() + 1)
    return tomorrow
  }
  
  if (trimmed === '后天') {
    const dayAfter = new Date(today)
    dayAfter.setDate(dayAfter.getDate() + 2)
    return dayAfter
  }
  
  // 匹配周几
  // JavaScript getDay(): 0=周日, 1=周一, 2=周二, ..., 6=周六
  const weekdayMap = {
    '周一': 1, '星期二': 1, '星期一': 1,
    '周二': 2, '星期三': 2, '星期二': 2,
    '周三': 3, '星期四': 3, '星期三': 3,
    '周四': 4, '星期五': 4, '星期四': 4,
    '周五': 5, '星期六': 5, '星期五': 5,
    '周六': 6, '星期日': 6, '星期六': 6,
    '周日': 0, '星期日': 0
  }
  
  for (const [key, targetDay] of Object.entries(weekdayMap)) {
    if (trimmed.includes(key)) {
      const currentDay = today.getDay()
      let daysToAdd
      
      if (trimmed.includes('下')) {
        // "下周一" = 下个目标日期（对齐原版逻辑）
        // 算法：计算距离下个目标日期还差几天
        // 如果今天是周五(5)，下周一(1) = (1 - 5 + 7) % 7 = 3天后
        // 如果正好是今天，就是7天后（下周的今天）
        daysToAdd = (targetDay - currentDay + 7) % 7
        if (daysToAdd === 0) {
          daysToAdd = 7 // 如果正好是今天，就是下周的今天
        }
      } else {
        // "周一" = 这周的目标日期（如果还没过）或下周（如果已过）（对齐原版逻辑）
        daysToAdd = (targetDay - currentDay + 7) % 7
        if (daysToAdd === 0) {
          daysToAdd = 7 // 如果正好是今天，就是下周
        }
      }
      
      const targetDate = new Date(today)
      targetDate.setDate(targetDate.getDate() + daysToAdd)
      return targetDate
    }
  }
  
  return null
}

// 解析任务行
function parseTaskLine(line, defaultCategory, defaultPriority) {
  const parts = line.split('/').map(p => p.trim())
  
  let taskText = parts[0] || ''
  let category = defaultCategory
  let priority = defaultPriority
  
  // 解析分类
  if (parts.length >= 2 && parts[1]) {
    const categoryText = parts[1]
    // 匹配分类：工作、学习、生活、其他
    if (categoryText === '工作' || categoryText === 'work') {
      category = 'work'
    } else if (categoryText === '学习' || categoryText === 'study') {
      category = 'study'
    } else if (categoryText === '生活' || categoryText === 'life') {
      category = 'life'
    } else if (categoryText === '其他' || categoryText === 'other') {
      category = 'other'
    }
  }
  
  // 解析优先级
  if (parts.length >= 3 && parts[2]) {
    const priorityText = parts[2]
    // 匹配优先级：高、中、低
    if (priorityText === '高' || priorityText === 'high') {
      priority = 'high'
    } else if (priorityText === '中' || priorityText === 'medium') {
      priority = 'medium'
    } else if (priorityText === '低' || priorityText === 'low') {
      priority = 'low'
    }
  }
  
  return {
    text: taskText,
    category: category,
    priority: priority
  }
}

// 生成唯一任务ID（优化：使用 crypto.randomUUID 或 performance.now）
function generateTaskId() {
  // 优先使用 crypto.randomUUID（如果环境支持）
  if (typeof crypto !== 'undefined' && crypto.randomUUID) {
    return crypto.randomUUID()
  }
  
  // 降级方案：使用 performance.now() 配合随机数
  const timestamp = typeof performance !== 'undefined' && performance.now 
    ? performance.now() 
    : Date.now()
  const random = Math.random().toString(36).substr(2, 9)
  return `task_${timestamp}_${random}_${Math.random().toString(36).substr(2, 5)}`
}

// 解析批量导入文本
function parseBulkImport() {
  const text = importText.value.trim()
  
  if (!text) {
    alert('请输入待办任务')
    return null
  }
  
  // 按行分割，忽略空行
  const lines = text.split('\n')
    .map(line => line.trim())
    .filter(line => line.length > 0)
  
  if (lines.length === 0) {
    alert('请输入有效的待办任务')
    return null
  }
  
  // 当前默认日期（初始为选中日期）
  let currentDate = new Date(props.selectedDate)
  currentDate.setHours(0, 0, 0, 0)
  
  // 当前日期区间（用于跨天项目）
  let currentDateRange = null
  
  // 默认分类和优先级
  let defaultCategory = 'other'
  let defaultPriority = 'medium'
  
  // 解析结果：按日期分组的任务列表
  const parsedTasks = []
  
  // 遍历每一行
  lines.forEach(line => {
    // 优先尝试解析为带日期的任务行（如 1.1-1.5 项目内容 /工作 /高）
    const taskWithDate = parseTaskWithDate(line)
    if (taskWithDate) {
      const dateKey = formatDateKey(taskWithDate.startDate)
      const startDateStr = formatDateKey(taskWithDate.startDate)
      const endDateStr = formatDateKey(taskWithDate.endDate)
      
      parsedTasks.push({
        id: generateTaskId(),
        dateKey: dateKey,
        date: new Date(taskWithDate.startDate), // 向后兼容
        startDate: startDateStr,
        endDate: endDateStr,
        text: taskWithDate.text,
        category: taskWithDate.category,
        priority: taskWithDate.priority
      })
      
      // 更新当前日期区间（如果是跨天项目）
      if (startDateStr !== endDateStr) {
        currentDateRange = {
          startDate: taskWithDate.startDate,
          endDate: taskWithDate.endDate
        }
        currentDate = taskWithDate.startDate
      } else {
        currentDateRange = null
        currentDate = taskWithDate.startDate
      }
      currentDate.setHours(0, 0, 0, 0)
      return
    }
    
    // 尝试解析为日期区间行（如 1.1-1.5，不带任务内容）
    const dateRange = parseDateRange(line)
    if (dateRange) {
      // 这是日期区间行，设置当前日期区间
      currentDateRange = dateRange
      // 同时更新当前默认日期为开始日期
      currentDate = dateRange.startDate
      currentDate.setHours(0, 0, 0, 0)
      return
    }
    
    // 尝试解析为单个日期行（如 1.1）
    const parsedDate = parseDateLine(line)
    if (parsedDate) {
      // 这是日期行，更新当前默认日期
      currentDate = parsedDate
      currentDate.setHours(0, 0, 0, 0)
      // 清除日期区间
      currentDateRange = null
      return
    }
    
    // 不是日期行，解析为普通任务（使用当前默认日期）
    const task = parseTaskLine(line, defaultCategory, defaultPriority)
    
    if (!task.text) {
      // 空任务，跳过
      return
    }
    
    // 获取日期键（使用开始日期或当前日期）
    let startDate = currentDateRange ? currentDateRange.startDate : currentDate
    let endDate = currentDateRange ? currentDateRange.endDate : currentDate
    const dateKey = formatDateKey(startDate)
    
    // 确保格式统一为 YYYY-MM-DD
    const startDateStr = formatDateKey(startDate)
    const endDateStr = formatDateKey(endDate)
    
    // 添加到解析结果
    parsedTasks.push({
      id: generateTaskId(),
      dateKey: dateKey,
      date: new Date(startDate), // 向后兼容
      startDate: startDateStr,
      endDate: endDateStr,
      text: task.text,
      category: task.category,
      priority: task.priority
    })
  })
  
  if (parsedTasks.length === 0) {
    alert('没有找到有效的待办任务')
    return null
  }
  
  return parsedTasks
}

// 格式化预览日期
function formatPreviewDate(task) {
  // 如果是跨天任务，显示日期范围
  if (task.startDate && task.endDate && task.startDate !== task.endDate) {
    const start = new Date(task.startDate)
    const end = new Date(task.endDate)
    const startStr = `${start.getMonth() + 1}.${String(start.getDate()).padStart(2, '0')}`
    const endStr = `${end.getMonth() + 1}.${String(end.getDate()).padStart(2, '0')}`
    return `${startStr} - ${endStr}`
  }
  
  // 单日任务，显示完整日期
  const date = new Date(task.date || task.startDate)
  const weekdays = ['星期日', '星期一', '星期二', '星期三', '星期四', '星期五', '星期六']
  const year = date.getFullYear()
  const month = date.getMonth() + 1
  const day = date.getDate()
  const weekday = weekdays[date.getDay()]
  return `${year}年${month}月${day}日 ${weekday}`
}

// 获取分类名称
function getCategoryName(category) {
  const names = {
    work: '工作',
    study: '学习',
    life: '生活',
    other: '其他'
  }
  return names[category] || '其他'
}

// 获取优先级名称
function getPriorityName(priority) {
  const names = {
    high: '高',
    medium: '中',
    low: '低'
  }
  return names[priority] || '中'
}

// 处理解析
function handleParse() {
  const tasks = parseBulkImport()
  if (tasks) {
    parsedTasks.value = tasks
    
    // 按日期分组
    const grouped = {}
    tasks.forEach(task => {
      const key = task.dateKey
      if (!grouped[key]) {
        grouped[key] = []
      }
      grouped[key].push(task)
    })
    previewGroups.value = grouped
    showPreview.value = true
  }
}

// 处理确认导入
function handleConfirm() {
  if (parsedTasks.value && parsedTasks.value.length > 0) {
    // 添加导入成功反馈：打印即将发送给父组件的任务列表
    console.log('即将发送给父组件的任务列表：', parsedTasks.value)
    console.log('任务数量：', parsedTasks.value.length)
    
    emit('import', parsedTasks.value)
    close()
  }
}

// 取消预览
function cancelPreview() {
  showPreview.value = false
  parsedTasks.value = []
  previewGroups.value = {}
}

// 关闭模态框
function close() {
  showPreview.value = false
  importText.value = ''
  parsedTasks.value = []
  previewGroups.value = {}
  emit('close')
}
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.6);
  backdrop-filter: blur(4px);
  -webkit-backdrop-filter: blur(4px);
  z-index: 10001;
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 1;
  transition: opacity 0.3s ease;
}

.modal {
  background: rgba(45, 45, 45, 0.95);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border-radius: 16px;
  padding: 24px;
  max-width: 600px;
  width: 90%;
  max-height: 80vh;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.4), 0 0 0 1px rgba(255, 255, 255, 0.1);
  transform: scale(0.9);
  transition: transform 0.3s ease;
  display: flex;
  flex-direction: column;
}

.modal-overlay.show .modal {
  transform: scale(1);
}

.modal-header {
  font-size: 20px;
  font-weight: 700;
  color: #fff;
  margin-bottom: 20px;
}

.modal-body {
  flex: 1;
  margin-bottom: 20px;
}

.modal-textarea {
  width: 100%;
  min-height: 300px;
  background: rgba(30, 30, 30, 0.8);
  border: 2px solid #4d4d4d;
  border-radius: 10px;
  padding: 16px;
  color: #e0e0e0;
  font-size: 14px;
  font-family: inherit;
  resize: vertical;
  transition: all 0.2s;
  box-sizing: border-box;
}

.modal-textarea:focus {
  outline: none;
  border-color: #6c5ce7;
  background: rgba(30, 30, 30, 0.9);
}

.modal-textarea::placeholder {
  color: #666;
}

.modal-footer {
  display: flex;
  gap: 12px;
  justify-content: flex-end;
}

.modal-btn {
  padding: 10px 24px;
  border: none;
  border-radius: 8px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s;
}

.modal-btn-cancel {
  background: #3d3d3d;
  color: #e0e0e0;
}

.modal-btn-cancel:hover {
  background: #4d4d4d;
}

.modal-btn-confirm {
  background: #6c5ce7;
  color: #fff;
}

.modal-btn-confirm:hover {
  background: #5a4dd6;
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(108, 92, 231, 0.4);
}

.modal-btn-parse {
  background: #6c5ce7;
  color: #fff;
}

.modal-btn-parse:hover {
  background: #5a4dd6;
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(108, 92, 231, 0.4);
}

/* 预览区域样式 */
.preview-header {
  font-size: 16px;
  font-weight: 600;
  color: #fff;
  margin-bottom: 16px;
  padding-bottom: 12px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.preview-content {
  max-height: 400px;
  overflow-y: auto;
  padding-right: 8px;
}

.preview-content::-webkit-scrollbar {
  width: 8px;
}

.preview-content::-webkit-scrollbar-track {
  background: #2d2d2d;
  border-radius: 4px;
}

.preview-content::-webkit-scrollbar-thumb {
  background: #4d4d4d;
  border-radius: 4px;
}

.preview-content::-webkit-scrollbar-thumb:hover {
  background: #5d5d5d;
}

.preview-date-group {
  margin-bottom: 20px;
}

.preview-date-title {
  font-size: 14px;
  font-weight: 600;
  color: #6c5ce7;
  margin-bottom: 8px;
  padding: 6px 12px;
  background: rgba(108, 92, 231, 0.1);
  border-radius: 6px;
}

.preview-task-item {
  background: rgba(61, 61, 61, 0.5);
  border-radius: 8px;
  padding: 10px 12px;
  margin-bottom: 8px;
  display: flex;
  align-items: center;
  gap: 12px;
  font-size: 13px;
}

.preview-task-item:last-child {
  margin-bottom: 0;
}

.preview-task-text {
  flex: 1;
  color: #e0e0e0;
}

.preview-task-category {
  font-size: 12px;
  color: #888;
}

.preview-task-priority {
  padding: 2px 8px;
  border-radius: 4px;
  font-size: 11px;
  font-weight: 600;
}

.preview-task-priority.high {
  background: rgba(255, 71, 87, 0.2);
  color: #ff4757;
}

.preview-task-priority.medium {
  background: rgba(255, 193, 7, 0.2);
  color: #ffc107;
}

.preview-task-priority.low {
  background: rgba(33, 150, 243, 0.2);
  color: #2196f3;
}
</style>
