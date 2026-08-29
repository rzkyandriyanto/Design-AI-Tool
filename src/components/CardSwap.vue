<template>
  <div
    ref="containerRef"
    class="card-swap-container"
    :style="{ width: `${width}px`, height: `${height}px` }"
    @mouseenter="onMouseEnter"
    @mouseleave="onMouseLeave"
    @click="handleClick"
  >
    <div
      v-for="(card, i) in activeCards"
      :key="card.id || card.name || i"
      class="card-swap-item"
      :class="{
        'card-swap-item--swapping': isSwapping && i === 0,
        'card-swap-item--front': i === 0
      }"
      :style="getCardStyle(i)"
    >
      <slot :card="card" :index="i" :is-front="i === 0">
        <!-- Default card rendering -->
        <div class="card-swap-default">
          <div class="card-swap-header">
            <span class="card-swap-tag">
              <span class="dot">●</span> {{ card.header || card.style || 'Design' }}
            </span>
          </div>
          <div class="card-swap-body">
            <div class="card-swap-graphic" :style="{ background: card.bg }"></div>
          </div>
          <div class="card-swap-footer">
            <div class="card-swap-title">{{ card.name }}</div>
          </div>
        </div>
      </slot>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, watch } from 'vue'

const props = defineProps({
  cards: {
    type: Array,
    required: true,
    default: () => []
  },
  width: {
    type: Number,
    default: 520
  },
  height: {
    type: Number,
    default: 380
  },
  cardDistance: {
    type: Number,
    default: 46
  },
  verticalDistance: {
    type: Number,
    default: 48
  },
  rotationAngle: {
    type: Number,
    default: -3
  },
  delay: {
    type: Number,
    default: 4000
  },
  pauseOnHover: {
    type: Boolean,
    default: true
  },
  clickToSwap: {
    type: Boolean,
    default: true
  }
})

const emit = defineEmits(['swap'])

const order = ref([])
const isSwapping = ref(false)
const isPaused = ref(false)
let timer = null

const initOrder = () => {
  order.value = props.cards.map((_, i) => i)
}

watch(() => props.cards, initOrder, { immediate: true })

const activeCards = computed(() => {
  return order.value.map(idx => props.cards[idx]).filter(Boolean)
})

const currentActiveIndex = computed(() => {
  return order.value.length > 0 ? order.value[0] : 0
})

const getCardStyle = (i) => {
  const count = activeCards.value.length
  const zIndex = count - i

  if (isSwapping.value && i === 0) {
    return {
      width: `${props.width}px`,
      height: `${props.height}px`,
      transform: `translate3d(-140px, 120px, 120px) rotate(-18deg) scale(1.06)`,
      opacity: 0,
      zIndex: count + 10,
      transition: 'transform 0.5s cubic-bezier(0.34, 1.56, 0.64, 1), opacity 0.35s ease'
    }
  }

  // 3D Cascade layout (anchored at right-bottom, stacking upwards & right)
  const xOffset = i * props.cardDistance
  const yOffset = -i * props.verticalDistance
  const zOffset = -i * 45
  const rotZ = i * props.rotationAngle
  const scale = Math.max(0.76, 1 - i * 0.038)
  const opacity = i > 4 ? 0 : Math.max(0.4, 1 - i * 0.12)

  return {
    width: `${props.width}px`,
    height: `${props.height}px`,
    transform: `translate3d(${xOffset}px, ${yOffset}px, ${zOffset}px) rotateZ(${rotZ}deg) scale(${scale})`,
    zIndex,
    opacity,
    transition: 'transform 0.55s cubic-bezier(0.25, 1, 0.5, 1), opacity 0.55s ease'
  }
}

const swapNext = () => {
  if (isSwapping.value || order.value.length < 2) return
  isSwapping.value = true

  setTimeout(() => {
    const nextOrder = [...order.value]
    const first = nextOrder.shift()
    nextOrder.push(first)
    order.value = nextOrder
    isSwapping.value = false
    emit('swap', currentActiveIndex.value)
  }, 380)
}

const handleClick = () => {
  if (props.clickToSwap) {
    swapNext()
  }
}

const startAutoplay = () => {
  stopAutoplay()
  if (props.delay > 0) {
    timer = setInterval(() => {
      if (!isPaused.value) {
        swapNext()
      }
    }, props.delay)
  }
}

const stopAutoplay = () => {
  if (timer) {
    clearInterval(timer)
    timer = null
  }
}

const onMouseEnter = () => {
  if (props.pauseOnHover) {
    isPaused.value = true
  }
}

const onMouseLeave = () => {
  if (props.pauseOnHover) {
    isPaused.value = false
  }
}

onMounted(() => {
  startAutoplay()
})

onUnmounted(() => {
  stopAutoplay()
})
</script>

<style scoped>
.card-swap-container {
  position: relative;
  perspective: 1000px;
  transform-origin: bottom right;
  user-select: none;
  cursor: pointer;
  z-index: 10;
}

.card-swap-item {
  position: absolute;
  right: 0;
  bottom: 0;
  border-radius: 24px;
  transform-origin: bottom right;
  will-change: transform, opacity;
  overflow: hidden;
  box-shadow:
    0 30px 70px rgba(0, 0, 0, 0.75),
    0 8px 24px rgba(0, 0, 0, 0.5),
    inset 0 1px 1px rgba(255, 255, 255, 0.2);
}

@media (max-width: 1024px) {
  .card-swap-container {
    margin: 30px auto 0;
  }
}
</style>
