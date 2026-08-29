<template>
  <div
    ref="galleryRef"
    class="circular-gallery-wrapper"
    @mousedown="onPointerDown"
    @touchstart.passive="onTouchStart"
    @mouseenter="isHovered = true"
    @mouseleave="isHovered = false"
  >
    <div class="circular-gallery-scene">
      <div
        class="circular-gallery-cylinder"
        :style="{
          transform: `translateZ(-${radius}px) rotateY(${rotation}deg) rotateX(${bendAngle}deg)`
        }"
      >
        <div
          v-for="(item, i) in items"
          :key="i"
          class="circular-gallery-item"
          :style="getItemStyle(i)"
          @click="onItemClick(i)"
        >
          <div class="circular-card-inner">
            <img :src="item.image || item" :alt="item.title || `Design ${i + 1}`" class="circular-card-photo" loading="lazy" />
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

const props = defineProps({
  items: {
    type: Array,
    required: true,
    default: () => []
  },
  bend: {
    type: Number,
    default: 1.2
  },
  cardWidth: {
    type: Number,
    default: 420
  },
  cardHeight: {
    type: Number,
    default: 560
  },
  autoSpin: {
    type: Boolean,
    default: true
  },
  spinSpeed: {
    type: Number,
    default: 0.16
  }
})

const galleryRef = ref(null)
const rotation = ref(0)
const isHovered = ref(false)
const isDragging = ref(false)
let startX = 0
let lastX = 0
let velocity = 0
let rafId = null

const count = computed(() => props.items.length || 1)
const angleStep = computed(() => 360 / count.value)

// Compute cylinder radius based on card width and number of cards
const radius = computed(() => {
  const w = props.cardWidth
  const n = count.value
  return Math.max(880, Math.round((w + 36) / (2 * Math.tan(Math.PI / n))))
})

const bendAngle = computed(() => props.bend || 0)

const getItemStyle = (i) => {
  const angle = i * angleStep.value
  return {
    width: `${props.cardWidth}px`,
    height: `${props.cardHeight}px`,
    marginTop: `-${props.cardHeight / 2}px`,
    marginLeft: `-${props.cardWidth / 2}px`,
    transform: `rotateY(${angle}deg) translateZ(${radius.value}px)`
  }
}

const updateLoop = () => {
  if (!isDragging.value) {
    if (Math.abs(velocity) > 0.005) {
      rotation.value += velocity
      velocity *= 0.94 // smooth inertia damping
    } else if (props.autoSpin && !isHovered.value) {
      rotation.value += props.spinSpeed
    }
  }

  rafId = requestAnimationFrame(updateLoop)
}

// Pointer / Mouse events
const onPointerDown = (e) => {
  isDragging.value = true
  startX = e.clientX
  lastX = e.clientX
  velocity = 0

  window.addEventListener('mousemove', onPointerMove)
  window.addEventListener('mouseup', onPointerUp)
}

const onPointerMove = (e) => {
  if (!isDragging.value) return
  const deltaX = e.clientX - lastX
  rotation.value += deltaX * 0.28
  velocity = deltaX * 0.28
  lastX = e.clientX
}

const onPointerUp = () => {
  isDragging.value = false
  window.removeEventListener('mousemove', onPointerMove)
  window.removeEventListener('mouseup', onPointerUp)
}

// Touch events for mobile
const onTouchStart = (e) => {
  if (!e.touches[0]) return
  isDragging.value = true
  startX = e.touches[0].clientX
  lastX = e.touches[0].clientX
  velocity = 0

  window.addEventListener('touchmove', onTouchMove, { passive: true })
  window.addEventListener('touchend', onTouchEnd)
}

const onTouchMove = (e) => {
  if (!isDragging.value || !e.touches[0]) return
  const currentX = e.touches[0].clientX
  const deltaX = currentX - lastX
  rotation.value += deltaX * 0.32
  velocity = deltaX * 0.32
  lastX = currentX
}

const onTouchEnd = () => {
  isDragging.value = false
  window.removeEventListener('touchmove', onTouchMove)
  window.removeEventListener('touchend', onTouchEnd)
}

const onItemClick = (i) => {
  // Smoothly rotate clicked card towards front
  const targetAngle = -i * angleStep.value
  const diff = (targetAngle - (rotation.value % 360)) % 360
  velocity = (diff > 180 ? diff - 360 : diff < -180 ? diff + 360 : diff) * 0.08
}

onMounted(() => {
  rafId = requestAnimationFrame(updateLoop)
})

onUnmounted(() => {
  if (rafId) cancelAnimationFrame(rafId)
  window.removeEventListener('mousemove', onPointerMove)
  window.removeEventListener('mouseup', onPointerUp)
  window.removeEventListener('touchmove', onTouchMove)
  window.removeEventListener('touchend', onTouchEnd)
})
</script>

<style scoped>
.circular-gallery-wrapper {
  width: 100%;
  height: 750px;
  position: relative;
  overflow: hidden;
  user-select: none;
  cursor: grab;
  touch-action: pan-y;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.circular-gallery-wrapper:active {
  cursor: grabbing;
}

.circular-gallery-scene {
  width: 100%;
  height: 100%;
  perspective: 1800px;
  perspective-origin: 50% 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
}

.circular-gallery-cylinder {
  width: 0;
  height: 0;
  position: absolute;
  transform-style: preserve-3d;
  will-change: transform;
}

.circular-gallery-item {
  position: absolute;
  top: 50%;
  left: 50%;
  transform-style: preserve-3d;
  backface-visibility: hidden;
  transition: filter 0.3s ease;
}

.circular-card-inner {
  width: 100%;
  height: 100%;
  border-radius: 22px;
  overflow: hidden;
  position: relative;
  box-shadow:
    0 24px 60px rgba(0, 0, 0, 0.7),
    0 6px 18px rgba(0, 0, 0, 0.4);
  transition: transform 0.35s cubic-bezier(0.16, 1, 0.3, 1), box-shadow 0.35s ease;
}

.circular-gallery-item:hover .circular-card-inner {
  transform: translateY(-8px) scale(1.04);
  box-shadow:
    0 35px 85px rgba(0, 0, 0, 0.85),
    0 12px 28px rgba(0, 0, 0, 0.5);
}

.circular-card-photo {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  pointer-events: none;
}

@media (max-width: 1024px) {
  .circular-gallery-wrapper {
    height: 540px;
  }
}

@media (max-width: 640px) {
  .circular-gallery-wrapper {
    height: 440px;
  }
}
</style>
