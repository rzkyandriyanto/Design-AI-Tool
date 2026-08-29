<template>
  <div
    ref="containerRef"
    class="flickering-grid-container"
    :class="{ 'flickering-grid-container--masked': radialMask }"
  >
    <canvas ref="canvasRef" class="flickering-grid-canvas"></canvas>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const props = defineProps({
  squareSize: {
    type: Number,
    default: 4
  },
  gridGap: {
    type: Number,
    default: 6
  },
  flickerChance: {
    type: Number,
    default: 0.15
  },
  color: {
    type: String,
    default: '#000000'
  },
  maxOpacity: {
    type: Number,
    default: 0.25
  },
  radialMask: {
    type: Boolean,
    default: true
  }
})

const containerRef = ref(null)
const canvasRef = ref(null)

let animationFrameId = null
let resizeObserver = null
let gridSquares = []
let cols = 0
let rows = 0
let rgbColor = { r: 0, g: 0, b: 0 }

const parseColor = (colorStr) => {
  if (colorStr.startsWith('#')) {
    let hex = colorStr.slice(1)
    if (hex.length === 3) {
      hex = hex.split('').map(c => c + c).join('')
    }
    const num = parseInt(hex, 16)
    return {
      r: (num >> 16) & 255,
      g: (num >> 8) & 255,
      b: num & 255
    }
  }
  const match = colorStr.match(/rgba?\((\d+),\s*(\d+),\s*(\d+)/)
  if (match) {
    return {
      r: parseInt(match[1], 10),
      g: parseInt(match[2], 10),
      b: parseInt(match[3], 10)
    }
  }
  return { r: 0, g: 0, b: 0 }
}

const setupGrid = (width, height) => {
  const cellSize = props.squareSize + props.gridGap
  cols = Math.ceil(width / cellSize)
  rows = Math.ceil(height / cellSize)
  const total = cols * rows
  gridSquares = new Float32Array(total)
  for (let i = 0; i < total; i++) {
    gridSquares[i] = Math.random() * props.maxOpacity
  }
}

const render = () => {
  const canvas = canvasRef.value
  if (!canvas) return
  const ctx = canvas.getContext('2d')
  if (!ctx) return

  const width = canvas.width
  const height = canvas.height
  ctx.clearRect(0, 0, width, height)

  const cellSize = props.squareSize + props.gridGap
  const { r, g, b } = rgbColor

  for (let row = 0; row < rows; row++) {
    for (let col = 0; col < cols; col++) {
      const index = row * cols + col
      if (Math.random() < props.flickerChance) {
        gridSquares[index] = Math.random() * props.maxOpacity
      }

      const opacity = gridSquares[index]
      if (opacity > 0.01) {
        ctx.fillStyle = `rgba(${r}, ${g}, ${b}, ${opacity})`
        ctx.fillRect(
          col * cellSize,
          row * cellSize,
          props.squareSize,
          props.squareSize
        )
      }
    }
  }

  animationFrameId = requestAnimationFrame(render)
}

const handleResize = () => {
  if (!containerRef.value || !canvasRef.value) return
  const rect = containerRef.value.getBoundingClientRect()
  const width = Math.ceil(rect.width)
  const height = Math.ceil(rect.height)

  if (width === 0 || height === 0) return

  const canvas = canvasRef.value
  canvas.width = width
  canvas.height = height

  setupGrid(width, height)
}

onMounted(() => {
  rgbColor = parseColor(props.color)

  if (containerRef.value) {
    resizeObserver = new ResizeObserver(() => {
      handleResize()
    })
    resizeObserver.observe(containerRef.value)
  }

  handleResize()
  render()
})

onUnmounted(() => {
  if (animationFrameId) {
    cancelAnimationFrame(animationFrameId)
  }
  if (resizeObserver) {
    resizeObserver.disconnect()
  }
})
</script>

<style scoped>
.flickering-grid-container {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  overflow: hidden;
  pointer-events: none;
}

.flickering-grid-container--masked {
  mask-image: radial-gradient(ellipse 65% 55% at 50% 48%, transparent 15%, rgba(0, 0, 0, 0.35) 60%, black 100%);
  -webkit-mask-image: radial-gradient(ellipse 65% 55% at 50% 48%, transparent 15%, rgba(0, 0, 0, 0.35) 60%, black 100%);
}

.flickering-grid-canvas {
  width: 100%;
  height: 100%;
  display: block;
}
</style>
