<template>
  <span
    ref="rootRef"
    class="inline-edit"
    :class="{ editing: isEditing, readonly, 'is-range': type === 'date-range' }"
    @dblclick="enterEdit"
  >
    <template v-if="!isEditing">
      <span class="inline-edit-display">{{ displayText }}</span>
    </template>

    <!-- text / date / number -->
    <template v-else-if="type !== 'date-range' && type !== 'select'">
      <input
        ref="inputRef"
        class="inline-edit-input"
        :type="inputType"
        :placeholder="placeholder"
        v-model="draft"
        @keydown.enter.prevent="tryCommit"
        @keydown.esc.prevent="cancel"
        @blur="tryCommit"
      >
    </template>

    <!-- select -->
    <template v-else-if="type === 'select'">
      <span class="inline-edit-display">{{ displayText }}</span>
      <div class="select-popover" @mousedown.stop>
        <button
          v-for="opt in options"
          :key="String(opt.value)"
          type="button"
          class="select-option"
          :class="{ active: String(opt.value) === String(value) }"
          @click="commitSelect(opt.value)"
        >
          <span v-if="opt.icon" class="select-icon">{{ opt.icon }}</span>
          <span class="select-label">{{ opt.label }}</span>
        </button>
      </div>
    </template>

    <!-- date-range -->
    <template v-else>
      <span class="inline-edit-display">{{ displayText }}</span>

      <div ref="rangePopoverRef" class="range-popover" :style="rangePopoverStyle" @mousedown.stop>
        <div class="range-row">
          <label class="range-label">开始</label>
          <input
            ref="startRef"
            class="range-input"
            type="date"
            v-model="draftStart"
            @keydown.enter.prevent="tryCommitRange"
            @keydown.esc.prevent="cancel"
          >
        </div>
        <div class="range-row">
          <label class="range-label">结束</label>
          <input
            ref="endRef"
            class="range-input"
            type="date"
            v-model="draftEnd"
            @keydown.enter.prevent="tryCommitRange"
            @keydown.esc.prevent="cancel"
          >
        </div>
        <div class="range-hint">Enter 提交，Esc 取消</div>
      </div>
    </template>
  </span>
</template>

<script setup>
import { computed, nextTick, ref, watch } from 'vue'

const props = defineProps({
  value: { type: [String, Number, Object], default: '' },
  type: { type: String, default: 'text' }, // 'text' | 'date' | 'number' | 'date-range' | 'select'
  placeholder: { type: String, default: '' },
  // date-range 专用（也支持用 value 传 { startDate, endDate }）
  startDate: { type: String, default: '' },
  endDate: { type: String, default: '' },
  // select 专用：[{ value, label, icon? }]
  options: { type: Array, default: () => [] },
  display: { type: Function, default: null }, // (value) => string
  validate: { type: Function, default: null }, // (value) => { ok: boolean, message?: string }
  readonly: { type: Boolean, default: false }
})

const emit = defineEmits(['commit', 'invalid', 'cancel'])

const isEditing = ref(false)
const draft = ref('')
const draftStart = ref('')
const draftEnd = ref('')
const rootRef = ref(null)
const inputRef = ref(null)
const startRef = ref(null)
const endRef = ref(null)
const rangePopoverRef = ref(null)
const rangePopoverStyle = ref({})

const inputType = computed(() => {
  if (props.type === 'date') return 'date'
  if (props.type === 'number') return 'number'
  return 'text'
})

const displayText = computed(() => {
  const v = props.value
  if (props.display) return props.display(v)

  if (props.type === 'date-range') {
    const s = props.startDate || (v && typeof v === 'object' ? v.startDate : '')
    const e = props.endDate || (v && typeof v === 'object' ? v.endDate : '')
    if (!s || !e) return ''
    return `${s} - ${e}`
  }

  if (props.type === 'select') {
    const hit = (props.options || []).find(o => String(o?.value) === String(v))
    return hit ? (hit.icon ? `${hit.icon} ${hit.label}` : String(hit.label)) : (v == null ? '' : String(v))
  }

  return v == null ? '' : String(v)
})

watch(
  () => props.value,
  (v) => {
    if (!isEditing.value && props.type !== 'date-range') {
      draft.value = v == null ? '' : String(v)
    }
  },
  { immediate: true }
)

watch(
  () => [props.startDate, props.endDate, props.type],
  () => {
    if (!isEditing.value) return
    if (props.type !== 'date-range') return
    initRangeDraft()
  }
)

function initRangeDraft() {
  const v = props.value
  const s = props.startDate || (v && typeof v === 'object' ? v.startDate : '')
  const e = props.endDate || (v && typeof v === 'object' ? v.endDate : '')
  draftStart.value = s || ''
  draftEnd.value = e || ''
}

function enterEdit() {
  if (props.readonly) return
  isEditing.value = true
  if (props.type === 'date-range') {
    initRangeDraft()
    attachOutside()
    nextTick(() => {
      adjustRangePopover()
      const el = startRef.value
      if (!el) return
      el.focus()
    })
    return
  }

  if (props.type === 'select') {
    attachOutside()
    return
  }

  draft.value = displayText.value
  nextTick(() => {
    const el = inputRef.value
    if (!el) return
    el.focus()
    try {
      el.select()
    } catch {
      // ignore
    }
  })
}

function cancel() {
  draft.value = displayText.value
  isEditing.value = false
  detachOutside()
  emit('cancel')
}

function tryCommit() {
  if (!isEditing.value) return
  const nextVal = String(draft.value ?? '')

  if (props.validate) {
    const res = props.validate(nextVal)
    if (!res || res.ok === false) {
      emit('invalid', res?.message || '内容不合法')
      cancel()
      return
    }
  }

  isEditing.value = false
  emit('commit', nextVal)
}

function commitSelect(v) {
  // 点击选项即提交
  const nextVal = v
  if (props.validate) {
    const res = props.validate(nextVal)
    if (!res || res.ok === false) {
      emit('invalid', res?.message || '内容不合法')
      return
    }
  }
  isEditing.value = false
  detachOutside()
  emit('commit', nextVal)
}

function tryCommitRange() {
  if (!isEditing.value) return
  const s = String(draftStart.value || '').trim()
  const e = String(draftEnd.value || '').trim()
  if (!s || !e) {
    emit('invalid', '日期不能为空')
    return
  }
  if (e < s) {
    // 指令要求：失败保持编辑态
    emit('invalid', '结束日期不能早于开始日期')
    return
  }
  isEditing.value = false
  detachOutside()
  emit('commit', { startDate: s, endDate: e })
}

let outsideHandler = null
let resizeHandler = null
function attachOutside() {
  if (outsideHandler) return
  outsideHandler = (e) => {
    const root = rootRef.value
    if (!root) return
    if (root.contains(e.target)) return
    // 点击外部：date-range 提交；select 取消；其他不处理
    if (props.type === 'date-range') {
      tryCommitRange()
      return
    }
    if (props.type === 'select') {
      cancel()
      return
    }
  }
  document.addEventListener('mousedown', outsideHandler, true)

  // date-range：监听 resize 重新计算防溢出
  if (!resizeHandler && props.type === 'date-range') {
    resizeHandler = () => {
      if (!isEditing.value) return
      if (props.type !== 'date-range') return
      adjustRangePopover()
    }
    window.addEventListener('resize', resizeHandler)
  }
}

function detachOutside() {
  if (!outsideHandler) return
  document.removeEventListener('mousedown', outsideHandler, true)
  outsideHandler = null

  if (resizeHandler) {
    window.removeEventListener('resize', resizeHandler)
    resizeHandler = null
  }
}

function adjustRangePopover() {
  // 仅用于 date-range：靠右自动向左挪，避免溢出屏幕
  const root = rootRef.value
  const pop = rangePopoverRef.value
  if (!root || !pop) return

  const padding = 12
  const rootRect = root.getBoundingClientRect()
  const popWidth = pop.offsetWidth || 0
  if (!popWidth) return

  let shiftX = 0
  const rightOverflow = rootRect.left + popWidth - (window.innerWidth - padding)
  if (rightOverflow > 0) shiftX -= rightOverflow

  const leftOverflow = rootRect.left + shiftX - padding
  if (leftOverflow < 0) shiftX -= leftOverflow

  rangePopoverStyle.value = { left: `${shiftX}px` }
}
</script>

<style scoped>
.inline-edit {
  display: inline-flex;
  align-items: center;
  min-width: 0;
}

.inline-edit.readonly {
  cursor: default;
}

.inline-edit-display {
  display: inline-block;
  min-width: 0;
}

/* 关键：编辑态 input 继承原文字样式，避免跳动 */
.inline-edit-input {
  font: inherit;
  color: inherit;
  font-weight: inherit;
  letter-spacing: inherit;
  line-height: inherit;

  background: rgba(0, 0, 0, 0.12);
  border: 1px solid rgba(255, 255, 255, 0.14);
  border-radius: 10px;
  padding: 6px 8px;

  outline: none;
  min-width: 0;
}

.inline-edit-input:focus {
  border-color: rgba(108, 92, 231, 0.75);
  box-shadow: 0 0 0 2px rgba(108, 92, 231, 0.22);
}

.inline-edit.is-range {
  position: relative;
}

.inline-edit.editing {
  position: relative;
}

.range-popover {
  position: absolute;
  top: calc(100% + 8px);
  left: 0;
  z-index: 20000;
  width: 260px;
  padding: 12px;
  border-radius: 14px;
  background: rgba(45, 45, 45, 0.92);
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.12);
  box-shadow: 0 12px 36px rgba(0, 0, 0, 0.45);
}

.range-row {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 10px;
}

.range-label {
  width: 34px;
  font-size: 12px;
  color: rgba(224, 224, 224, 0.75);
}

.range-input {
  flex: 1;
  font: inherit;
  color: inherit;
  background: rgba(0, 0, 0, 0.18);
  border: 1px solid rgba(255, 255, 255, 0.14);
  border-radius: 10px;
  padding: 8px 10px;
  outline: none;
}

.range-input:focus {
  border-color: rgba(108, 92, 231, 0.75);
  box-shadow: 0 0 0 2px rgba(108, 92, 231, 0.22);
}

.range-hint {
  font-size: 12px;
  color: rgba(224, 224, 224, 0.55);
  margin-top: 2px;
}

.select-popover {
  position: absolute;
  top: calc(100% + 8px);
  left: 0;
  z-index: 20000;
  min-width: 180px;
  padding: 10px;
  border-radius: 14px;
  background: rgba(45, 45, 45, 0.92);
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.12);
  box-shadow: 0 12px 36px rgba(0, 0, 0, 0.45);
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.select-option {
  display: flex;
  align-items: center;
  gap: 10px;
  width: 100%;
  border: 1px solid rgba(255, 255, 255, 0.12);
  background: rgba(0, 0, 0, 0.12);
  color: rgba(224, 224, 224, 0.9);
  border-radius: 12px;
  padding: 10px 12px;
  cursor: pointer;
  font: inherit;
  text-align: left;
  transition: all 0.2s ease;
}

.select-option:hover {
  background: rgba(255, 255, 255, 0.08);
}

.select-option.active {
  background: rgba(108, 92, 231, 0.85);
  border-color: rgba(108, 92, 231, 0.9);
  color: #fff;
}

.select-icon {
  width: 18px;
  display: inline-flex;
  justify-content: center;
}

.select-label {
  font-size: 13px;
  font-weight: 600;
}
</style>


