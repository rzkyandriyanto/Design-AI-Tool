<template>
  <component
    :is="tag"
    ref="containerRef"
    class="scroll-reveal-container"
    :class="className"
  >
    <span
      v-for="(word, i) in words"
      :key="i"
      class="scroll-reveal-word"
      :style="getWordStyle(i)"
    >
      {{ word }}<span v-if="i < words.length - 1">&nbsp;</span>
    </span>
  </component>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

const props = defineProps({
  text: {
    type: String,
    required: true,
    default: ''
  },
  tag: {
    type: String,
    default: 'div'
  },
  className: {
    type: String,
    default: ''
  },
  baseOpacity: {
    type: Number,
    default: 0.18
  },
  enableBlur: {
    type: Boolean,
    default: true
  },
  baseBlur: {
    type: Number,
    default: 3
  },
  animationDuration: {
    type: Number,
    default: 0.35
  }
})

const containerRef = ref(null)
const progress = ref(0)
let ticking = false
let observer = null
let isVisible = false

const words = computed(() => {
  if (!props.text) return []
  return props.text.split(' ')
})

const updateProgress = () => {
  if (!containerRef.value || !isVisible) return
  const rect = containerRef.value.getBoundingClientRect()
  const windowHeight = window.innerHeight

  // Starts illuminating at 88% screen, reaches 100% full clarity at 36% screen
  const start = windowHeight * 0.88
  const end = windowHeight * 0.36
  const current = rect.top

  let raw = (start - current) / (start - end)
  raw = Math.max(0, Math.min(1, raw))
  progress.value = raw
  ticking = false
}

const onScroll = () => {
  if (!ticking) {
    window.requestAnimationFrame(updateProgress)
    ticking = true
  }
}

const getWordStyle = (i) => {
  const total = words.value.length
  if (total === 0) return {}

  const step = 1 / total
  const wordStart = i * (step * 0.85)
  const wordEnd = wordStart + step * 0.45

  let wordProgress = 0
  if (progress.value >= wordEnd) {
    wordProgress = 1
  } else if (progress.value > wordStart) {
    wordProgress = (progress.value - wordStart) / (wordEnd - wordStart)
  }

  const opacity = props.baseOpacity + wordProgress * (1 - props.baseOpacity)
  const blur = props.enableBlur ? (1 - wordProgress) * props.baseBlur : 0
  const translateY = (1 - wordProgress) * 6

  return {
    opacity: opacity.toFixed(3),
    filter: blur > 0.1 ? `blur(${blur.toFixed(1)}px)` : 'none',
    transform: `translate3d(0, ${translateY.toFixed(1)}px, 0)`,
    transition: `opacity ${props.animationDuration}s cubic-bezier(0.16, 1, 0.3, 1), filter ${props.animationDuration}s ease, transform ${props.animationDuration}s cubic-bezier(0.16, 1, 0.3, 1)`
  }
}

onMounted(() => {
  if (containerRef.value) {
    observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        isVisible = entry.isIntersecting
        if (isVisible) updateProgress()
      })
    }, { rootMargin: '100px 0px 100px 0px' })

    observer.observe(containerRef.value)
  }

  window.addEventListener('scroll', onScroll, { passive: true })
  window.addEventListener('resize', onScroll, { passive: true })
  updateProgress()
})

onUnmounted(() => {
  if (observer) observer.disconnect()
  window.removeEventListener('scroll', onScroll)
  window.removeEventListener('resize', onScroll)
})
</script>

<style scoped>
.scroll-reveal-container {
  display: block;
  will-change: opacity, transform;
}

.scroll-reveal-word {
  display: inline-block;
  white-space: pre;
  will-change: opacity, filter, transform;
}
</style>
