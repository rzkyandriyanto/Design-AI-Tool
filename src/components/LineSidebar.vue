<template>
  <div
    ref="containerRef"
    class="line-sidebar"
    :class="className"
    @mousemove="handleMouseMove"
    @mouseleave="handleMouseLeave"
  >
    <div
      v-for="(item, idx) in normalizedItems"
      :key="idx"
      class="line-sidebar__row-wrapper"
    >
      <!-- Item Row -->
      <div
        :ref="el => setItemRef(el, idx)"
        class="line-sidebar__item"
        :class="{
          'line-sidebar__item--active': activeIndex === idx,
          'line-sidebar__item--proximate': (itemStates[idx]?.intensity || 0) > 0.05
        }"
        :style="getItemStyle(idx)"
        @click="handleClick(idx, item)"
      >
        <!-- Marker Line & Tick -->
        <div v-if="showMarker" class="line-sidebar__marker-zone">
          <div
            class="line-sidebar__marker"
            :style="getMarkerStyle(idx)"
          >
            <!-- Glowing Indicator head -->
            <span
              v-if="activeIndex === idx || (itemStates[idx]?.intensity || 0) > 0.3"
              class="line-sidebar__marker-dot"
              :style="{ backgroundColor: accentColor }"
            ></span>
          </div>
        </div>

        <!-- Content Container (shifts on cursor proximity) -->
        <div
          class="line-sidebar__content"
          :style="getContentShiftStyle(idx)"
        >
          <!-- Index Tag (01, 02, etc.) -->
          <span
            v-if="showIndex"
            class="line-sidebar__index"
            :style="getIndexStyle(idx)"
          >
            {{ formatIndex(idx) }}
          </span>

          <!-- Label & Text -->
          <div class="line-sidebar__text-wrap">
            <span
              class="line-sidebar__label"
              :style="getLabelStyle(idx)"
            >
              {{ typeof item === 'string' ? item : item.label || item.title }}
            </span>

            <!-- Optional Subtitle/Description -->
            <p
              v-if="typeof item === 'object' && item.desc"
              class="line-sidebar__desc"
              :class="{ 'line-sidebar__desc--active': activeIndex === idx }"
            >
              {{ item.desc }}
            </p>
          </div>
        </div>
      </div>

      <!-- Intermediate Sub-Tick between items -->
      <div
        v-if="showMarker && idx < normalizedItems.length - 1"
        class="line-sidebar__tick-wrapper"
        :style="{ margin: `${Math.round(itemGap * 0.35)}px 0` }"
      >
        <div
          class="line-sidebar__tick"
          :style="getTickStyle(idx)"
        ></div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, watch } from 'vue'

const props = defineProps({
  items: {
    type: Array,
    default: () => ['Overview', 'Components', 'Animations', 'Backgrounds', 'Showcase']
  },
  accentColor: {
    type: String,
    default: '#FBBC05'
  },
  textColor: {
    type: String,
    default: 'rgba(255, 255, 255, 0.72)'
  },
  activeTextColor: {
    type: String,
    default: '#FFFFFF'
  },
  markerColor: {
    type: String,
    default: 'rgba(255, 255, 255, 0.25)'
  },
  showIndex: {
    type: Boolean,
    default: true
  },
  showMarker: {
    type: Boolean,
    default: true
  },
  proximityRadius: {
    type: Number,
    default: 110
  },
  maxShift: {
    type: Number,
    default: 26
  },
  falloff: {
    type: String,
    default: 'smooth',
    validator: v => ['linear', 'smooth', 'sharp'].includes(v)
  },
  markerLength: {
    type: Number,
    default: 50
  },
  markerGap: {
    type: Number,
    default: 14
  },
  tickScale: {
    type: Number,
    default: 0.45
  },
  scaleTick: {
    type: Boolean,
    default: true
  },
  itemGap: {
    type: Number,
    default: 18
  },
  fontSize: {
    type: [Number, String],
    default: '1.05rem'
  },
  smoothing: {
    type: Number,
    default: 140
  },
  defaultActive: {
    type: Number,
    default: null
  },
  modelValue: {
    type: Number,
    default: null
  },
  className: {
    type: String,
    default: ''
  }
})

const emit = defineEmits(['update:modelValue', 'item-click', 'item-hover'])

const containerRef = ref(null)
const itemElements = ref([])
const itemStates = ref([])
const tickStates = ref([])
const activeIndex = ref(props.modelValue !== null && props.modelValue !== undefined ? props.modelValue : props.defaultActive)

const normalizedItems = computed(() => {
  return props.items.map((it, i) => {
    if (typeof it === 'string') return { label: it, id: i }
    return it
  })
})

const setItemRef = (el, idx) => {
  if (el) itemElements.value[idx] = el
}

const formatIndex = (idx) => {
  return (idx + 1).toString().padStart(2, '0')
}

// Watch modelValue from parent
watch(() => props.modelValue, (newVal) => {
  if (newVal !== null && newVal !== undefined) {
    activeIndex.value = newVal
  }
})

// Initialize states
const initStates = () => {
  itemStates.value = normalizedItems.value.map(() => ({ shift: 0, intensity: 0 }))
  tickStates.value = normalizedItems.value.slice(0, -1).map(() => ({ intensity: 0 }))
}

initStates()
watch(normalizedItems, initStates)

// Falloff calculations
const calculateFalloff = (normalizedDist) => {
  const t = Math.max(0, Math.min(1, 1 - normalizedDist))
  if (props.falloff === 'linear') return t
  if (props.falloff === 'sharp') return Math.pow(t, 2.5)
  // Smooth sine / smoothstep curve
  return 0.5 - Math.cos(t * Math.PI) * 0.5
}

// Mouse movement handler
let rafId = null

const handleMouseMove = (e) => {
  if (!containerRef.value) return
  
  if (rafId) cancelAnimationFrame(rafId)
  rafId = requestAnimationFrame(() => {
    const mouseY = e.clientY

    // Update item states
    itemElements.value.forEach((el, i) => {
      if (!el) return
      const rect = el.getBoundingClientRect()
      const centerY = rect.top + rect.height / 2
      const dist = Math.abs(mouseY - centerY)

      if (dist < props.proximityRadius) {
        const norm = dist / props.proximityRadius
        const intensity = calculateFalloff(norm)
        itemStates.value[i] = {
          shift: intensity * props.maxShift,
          intensity: intensity
        }
      } else {
        itemStates.value[i] = { shift: 0, intensity: 0 }
      }
    })

    // Update tick states
    for (let i = 0; i < normalizedItems.value.length - 1; i++) {
      const elA = itemElements.value[i]
      const elB = itemElements.value[i + 1]
      if (elA && elB) {
        const rectA = elA.getBoundingClientRect()
        const rectB = elB.getBoundingClientRect()
        const tickY = (rectA.bottom + rectB.top) / 2
        const dist = Math.abs(mouseY - tickY)

        if (dist < props.proximityRadius) {
          const norm = dist / props.proximityRadius
          tickStates.value[i] = { intensity: calculateFalloff(norm) }
        } else {
          tickStates.value[i] = { intensity: 0 }
        }
      }
    }
  })
}

const handleMouseLeave = () => {
  if (rafId) cancelAnimationFrame(rafId)
  itemStates.value = itemStates.value.map(() => ({ shift: 0, intensity: 0 }))
  tickStates.value = tickStates.value.map(() => ({ intensity: 0 }))
}

const handleClick = (idx, item) => {
  const nextVal = activeIndex.value === idx ? null : idx
  activeIndex.value = nextVal
  emit('update:modelValue', nextVal)
  emit('item-click', nextVal, item)
}

// Styling getters
const getItemStyle = (idx) => {
  return {
    marginBottom: idx < normalizedItems.value.length - 1 ? '0px' : '0px',
    cursor: 'pointer'
  }
}

const getMarkerStyle = (idx) => {
  const isActive = activeIndex.value === idx
  const intensity = itemStates.value[idx]?.intensity || 0
  const baseLen = props.markerLength
  
  const width = isActive
    ? baseLen * 1.35
    : baseLen + intensity * (baseLen * 0.4)

  const bgColor = isActive
    ? props.accentColor
    : intensity > 0.1
      ? `color-mix(in srgb, ${props.accentColor} ${Math.round(intensity * 100)}%, ${props.markerColor})`
      : props.markerColor

  const shadow = isActive
    ? `0 0 12px ${props.accentColor}88, 0 0 24px ${props.accentColor}33`
    : intensity > 0.3
      ? `0 0 8px ${props.accentColor}44`
      : 'none'

  return {
    width: `${Math.round(width)}px`,
    backgroundColor: bgColor,
    boxShadow: shadow,
    transition: `width ${props.smoothing}ms cubic-bezier(0.2, 0.8, 0.2, 1), background-color ${props.smoothing}ms ease, box-shadow ${props.smoothing}ms ease`
  }
}

const getTickStyle = (idx) => {
  const intensity = tickStates.value[idx]?.intensity || 0
  const baseLen = props.markerLength * props.tickScale
  const width = props.scaleTick
    ? baseLen + intensity * (baseLen * 0.6)
    : baseLen

  const bgColor = intensity > 0.15
    ? `color-mix(in srgb, ${props.accentColor} ${Math.round(intensity * 75)}%, ${props.markerColor})`
    : props.markerColor

  return {
    width: `${Math.round(width)}px`,
    backgroundColor: bgColor,
    transition: `width ${props.smoothing}ms cubic-bezier(0.2, 0.8, 0.2, 1), background-color ${props.smoothing}ms ease`
  }
}

const getContentShiftStyle = (idx) => {
  const isActive = activeIndex.value === idx
  const shift = itemStates.value[idx]?.shift || 0
  const effectiveShift = isActive ? Math.max(shift, 8) : shift

  return {
    transform: `translate3d(${effectiveShift.toFixed(1)}px, 0, 0)`,
    marginLeft: `${props.markerGap}px`,
    transition: `transform ${props.smoothing}ms cubic-bezier(0.2, 0.8, 0.2, 1)`
  }
}

const getIndexStyle = (idx) => {
  const isActive = activeIndex.value === idx
  const intensity = itemStates.value[idx]?.intensity || 0

  const color = isActive
    ? props.accentColor
    : intensity > 0.2
      ? `color-mix(in srgb, ${props.accentColor} ${Math.round(intensity * 90)}%, ${props.textColor})`
      : props.textColor

  return {
    color,
    transition: `color ${props.smoothing}ms ease`
  }
}

const getLabelStyle = (idx) => {
  const isActive = activeIndex.value === idx
  const intensity = itemStates.value[idx]?.intensity || 0

  const color = isActive
    ? props.activeTextColor
    : intensity > 0.2
      ? `color-mix(in srgb, #FFFFFF ${Math.round(intensity * 90)}%, ${props.textColor})`
      : props.textColor

  return {
    color,
    fontSize: typeof props.fontSize === 'number' ? `${props.fontSize}rem` : props.fontSize,
    transition: `color ${props.smoothing}ms ease`
  }
}

onMounted(() => {
  initStates()
})

onUnmounted(() => {
  if (rafId) cancelAnimationFrame(rafId)
})
</script>

<style scoped>
.line-sidebar {
  display: flex;
  flex-direction: column;
  position: relative;
  user-select: none;
  width: 100%;
}

.line-sidebar__row-wrapper {
  display: flex;
  flex-direction: column;
}

.line-sidebar__item {
  display: flex;
  align-items: center;
  padding: 8px 0;
  border-radius: 8px;
  position: relative;
}

.line-sidebar__marker-zone {
  display: flex;
  align-items: center;
  height: 100%;
  flex-shrink: 0;
}

.line-sidebar__marker {
  height: 2px;
  border-radius: 2px;
  position: relative;
  display: flex;
  align-items: center;
  justify-content: flex-end;
}

.line-sidebar__marker-dot {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  position: absolute;
  right: -2px;
  box-shadow: 0 0 6px currentColor;
}

.line-sidebar__tick-wrapper {
  display: flex;
  align-items: center;
  height: 4px;
}

.line-sidebar__tick {
  height: 1.5px;
  border-radius: 1px;
  opacity: 0.6;
}

.line-sidebar__content {
  display: flex;
  align-items: flex-start;
  gap: 12px;
  will-change: transform;
}

.line-sidebar__index {
  font-family: var(--font-display, monospace);
  font-size: 0.95rem;
  font-weight: 700;
  letter-spacing: 0.05em;
  line-height: 1.4;
  flex-shrink: 0;
}

.line-sidebar__text-wrap {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.line-sidebar__label {
  font-family: var(--font-headline, sans-serif);
  font-weight: 600;
  line-height: 1.35;
  letter-spacing: -0.01em;
}

.line-sidebar__desc {
  font-family: var(--font-montserrat, sans-serif);
  font-size: 0.85rem;
  color: rgba(255, 255, 255, 0.55);
  line-height: 1.45;
  max-width: 420px;
  transition: color 0.2s ease;
}

.line-sidebar__desc--active {
  color: rgba(255, 255, 255, 0.85);
}
</style>
