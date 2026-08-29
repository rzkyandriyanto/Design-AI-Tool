<template>
  <section class="features" id="features">
    <div class="features__container">
      <div class="features__header">
        <h2 class="features__title">
          Understand any design.<br/>
          <span class="features__title-accent">Instantly.</span>
        </h2>
        <p class="features__sub">
          Our AI breaks down every visual decision so you can learn, replicate, and level up.
        </p>
      </div>
    </div>

    <!-- 3D Perspective Tilted Scroll Grid Wrapper -->
    <div class="grid-3d-wrapper" ref="wrapperRef">
      <div class="grid-3d-stage" ref="stageRef">
        <div class="grid-3d-columns">
          <!-- Column 1 -->
          <div class="grid-col grid-col--1">
            <div
              v-for="card in col1Cards"
              :key="card.id"
              class="tilted-card"
              :class="[`tilted-card--${card.theme}`, `card-order-${card.order}`]"
            >
              <div class="tilted-card__glow" :style="{ background: card.glowColor }"></div>
              <div class="tilted-card__header">
                <div class="tilted-card__icon-box" :style="{ background: card.iconBg }">
                  <div v-if="card.type === 'palette'" class="swatch-mini-grid">
                    <span v-for="c in card.swatches" :key="c" :style="{ background: c }"></span>
                  </div>
                  <span v-else-if="card.type === 'typo'" class="typo-icon-text">Aa</span>
                  <div v-else-if="card.type === 'style'" class="style-mini-blocks">
                    <span></span><span></span><span></span><span></span>
                  </div>
                  <svg v-else-if="card.type === 'concept'" width="24" height="24" viewBox="0 0 24 24" fill="none">
                    <path d="M12 2L14.8 8.8H22L16.2 13.2L18.4 20.4L12 16.2L5.6 20.4L7.8 13.2L2 8.8H9.2L12 2Z" fill="#0A0A0A"/>
                  </svg>
                  <div v-else class="mesh-row-icon">
                    <span></span><span></span><span></span>
                  </div>
                </div>
                <span class="tilted-card__tag" :style="{ background: card.tagBg, color: card.tagColor }">
                  {{ card.tag }}
                </span>
              </div>
              <div class="tilted-card__body">
                <h3 class="tilted-card__title">{{ card.title }}</h3>
                <p class="tilted-card__desc">{{ card.desc }}</p>
              </div>
              <div class="tilted-card__footer">
                <span class="tilted-card__meta">{{ card.meta }}</span>
                <span class="tilted-card__arrow">→</span>
              </div>
            </div>
          </div>

          <!-- Column 2 -->
          <div class="grid-col grid-col--2">
            <div
              v-for="card in col2Cards"
              :key="card.id"
              class="tilted-card"
              :class="[`tilted-card--${card.theme}`, `card-order-${card.order}`]"
            >
              <div class="tilted-card__glow" :style="{ background: card.glowColor }"></div>
              <div class="tilted-card__header">
                <div class="tilted-card__icon-box" :style="{ background: card.iconBg }">
                  <div v-if="card.type === 'palette'" class="swatch-mini-grid">
                    <span v-for="c in card.swatches" :key="c" :style="{ background: c }"></span>
                  </div>
                  <span v-else-if="card.type === 'typo'" class="typo-icon-text">Aa</span>
                  <div v-else-if="card.type === 'style'" class="style-mini-blocks">
                    <span></span><span></span><span></span><span></span>
                  </div>
                  <svg v-else-if="card.type === 'concept'" width="24" height="24" viewBox="0 0 24 24" fill="none">
                    <path d="M12 2L14.8 8.8H22L16.2 13.2L18.4 20.4L12 16.2L5.6 20.4L7.8 13.2L2 8.8H9.2L12 2Z" fill="#0A0A0A"/>
                  </svg>
                  <div v-else class="mesh-row-icon">
                    <span></span><span></span><span></span>
                  </div>
                </div>
                <span class="tilted-card__tag" :style="{ background: card.tagBg, color: card.tagColor }">
                  {{ card.tag }}
                </span>
              </div>
              <div class="tilted-card__body">
                <h3 class="tilted-card__title">{{ card.title }}</h3>
                <p class="tilted-card__desc">{{ card.desc }}</p>
              </div>
              <div class="tilted-card__footer">
                <span class="tilted-card__meta">{{ card.meta }}</span>
                <span class="tilted-card__arrow">→</span>
              </div>
            </div>
          </div>

          <!-- Column 3 -->
          <div class="grid-col grid-col--3">
            <div
              v-for="card in col3Cards"
              :key="card.id"
              class="tilted-card"
              :class="[`tilted-card--${card.theme}`, `card-order-${card.order}`]"
            >
              <div class="tilted-card__glow" :style="{ background: card.glowColor }"></div>
              <div class="tilted-card__header">
                <div class="tilted-card__icon-box" :style="{ background: card.iconBg }">
                  <div v-if="card.type === 'palette'" class="swatch-mini-grid">
                    <span v-for="c in card.swatches" :key="c" :style="{ background: c }"></span>
                  </div>
                  <span v-else-if="card.type === 'typo'" class="typo-icon-text">Aa</span>
                  <div v-else-if="card.type === 'style'" class="style-mini-blocks">
                    <span></span><span></span><span></span><span></span>
                  </div>
                  <svg v-else-if="card.type === 'concept'" width="24" height="24" viewBox="0 0 24 24" fill="none">
                    <path d="M12 2L14.8 8.8H22L16.2 13.2L18.4 20.4L12 16.2L5.6 20.4L7.8 13.2L2 8.8H9.2L12 2Z" fill="#0A0A0A"/>
                  </svg>
                  <div v-else class="mesh-row-icon">
                    <span></span><span></span><span></span>
                  </div>
                </div>
                <span class="tilted-card__tag" :style="{ background: card.tagBg, color: card.tagColor }">
                  {{ card.tag }}
                </span>
              </div>
              <div class="tilted-card__body">
                <h3 class="tilted-card__title">{{ card.title }}</h3>
                <p class="tilted-card__desc">{{ card.desc }}</p>
              </div>
              <div class="tilted-card__footer">
                <span class="tilted-card__meta">{{ card.meta }}</span>
                <span class="tilted-card__arrow">→</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const wrapperRef = ref(null)
let isVisible = false
let observer = null
let animationFrameId = null

const updateParallax = () => {
  if (!wrapperRef.value || !isVisible) return

  const rect = wrapperRef.value.getBoundingClientRect()
  const windowHeight = window.innerHeight
  
  // Normalize progress between 0 and 1
  const total = windowHeight + rect.height
  const current = windowHeight - rect.top
  const p = Math.max(0, Math.min(1, current / total))

  // Direct CSS variable updates bypass Vue virtual DOM diffing for solid 60fps
  const el = wrapperRef.value
  el.style.setProperty('--scroll-p', p.toFixed(4))
  
  // Calculate per-card exit opacities
  for (let order = 0; order < 6; order++) {
    const startFade = 0.48 + order * 0.06
    const endFade = startFade + 0.16
    let op = 1
    let ty = 0
    let sc = 1

    if (p > startFade) {
      const exitProgress = Math.min(1, (p - startFade) / (endFade - startFade))
      op = Math.max(0.06, 1 - exitProgress)
      ty = -exitProgress * 28
      sc = 1 - exitProgress * 0.05
    }

    el.style.setProperty(`--card-op-${order}`, op.toFixed(3))
    el.style.setProperty(`--card-ty-${order}`, `${ty.toFixed(1)}px`)
    el.style.setProperty(`--card-sc-${order}`, sc.toFixed(3))
  }
}

const onScroll = () => {
  if (animationFrameId) return
  animationFrameId = window.requestAnimationFrame(() => {
    updateParallax()
    animationFrameId = null
  })
}

onMounted(() => {
  if (wrapperRef.value) {
    observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        isVisible = entry.isIntersecting
        if (isVisible) {
          updateParallax()
        }
      })
    }, { rootMargin: '100px 0px 100px 0px' })

    observer.observe(wrapperRef.value)
  }

  window.addEventListener('scroll', onScroll, { passive: true })
  window.addEventListener('resize', onScroll, { passive: true })
  updateParallax()
})

onUnmounted(() => {
  if (observer) observer.disconnect()
  if (animationFrameId) window.cancelAnimationFrame(animationFrameId)
  window.removeEventListener('scroll', onScroll)
  window.removeEventListener('resize', onScroll)
})

// Card Data Sets
const col1Cards = [
  {
    id: 'palette',
    order: 0,
    type: 'palette',
    theme: 'yellow',
    title: 'Color Palette Extraction',
    desc: 'Every hex, RGB, and HSL value detected — with visual hierarchy and mood analysis.',
    tag: 'Auto-detect',
    tagBg: 'rgba(251, 188, 5, 0.15)',
    tagColor: '#FBBC05',
    iconBg: 'rgba(251, 188, 5, 0.12)',
    glowColor: 'rgba(251, 188, 5, 0.18)',
    meta: '60-30-10 Ratio Engine',
    swatches: ['#FBBC05', '#0A0A0A', '#E84855', '#22C55E', '#8B5CF6', '#FFFFFF']
  },
  {
    id: 'grid',
    order: 3,
    type: 'grid',
    theme: 'blue',
    title: 'Spatial & Grid Architecture',
    desc: 'Reverse-engineer modular grids, baseline rhythm, margin offsets, and whitespace balance.',
    tag: '8pt System',
    tagBg: 'rgba(56, 189, 248, 0.15)',
    tagColor: '#38BDF8',
    iconBg: 'rgba(56, 189, 248, 0.15)',
    glowColor: 'rgba(56, 189, 248, 0.18)',
    meta: 'Column & Margin Rules'
  }
]

const col2Cards = [
  {
    id: 'typo',
    order: 1,
    type: 'typo',
    theme: 'purple',
    title: 'Typography Analysis',
    desc: 'Identify fonts, weights, sizes, and optical spacing ratios used in any design.',
    tag: 'AI-powered',
    tagBg: 'rgba(139, 92, 246, 0.15)',
    tagColor: '#A78BFA',
    iconBg: 'rgba(139, 92, 246, 0.15)',
    glowColor: 'rgba(139, 92, 246, 0.18)',
    meta: 'Font Pairing & Weight Sizing'
  },
  {
    id: 'hierarchy',
    order: 4,
    type: 'hierarchy',
    theme: 'orange',
    title: 'Visual Hierarchy Engine',
    desc: 'Scan focal points, contrast weighting, and eye-tracking flow across key layout zones.',
    tag: 'Focal Map',
    tagBg: 'rgba(249, 115, 22, 0.15)',
    tagColor: '#FB923C',
    iconBg: 'rgba(249, 115, 22, 0.15)',
    glowColor: 'rgba(249, 115, 22, 0.18)',
    meta: 'Optical Contrast Scoring'
  }
]

const col3Cards = [
  {
    id: 'style',
    order: 2,
    type: 'style',
    theme: 'red',
    title: 'Design Style Detection',
    desc: 'Brutalist, Minimal, Glassmorphism — know the exact visual language instantly.',
    tag: '20+ styles',
    tagBg: 'rgba(232, 72, 85, 0.15)',
    tagColor: '#F87171',
    iconBg: 'rgba(232, 72, 85, 0.15)',
    glowColor: 'rgba(232, 72, 85, 0.18)',
    meta: 'Movement & Aesthetic Tag'
  },
  {
    id: 'concept',
    order: 5,
    type: 'concept',
    theme: 'green',
    title: 'Concept & Purpose Breakdown',
    desc: 'Understand the design intent, target audience, and strategy behind every creative choice.',
    tag: 'Expert insight',
    tagBg: 'rgba(34, 197, 94, 0.15)',
    tagColor: '#4ADE80',
    iconBg: 'rgba(34, 197, 94, 0.15)',
    glowColor: 'rgba(34, 197, 94, 0.18)',
    meta: 'Strategic Design Intent'
  }
]
</script>

<style scoped>
.features {
  background: var(--color-black);
  padding: 120px 0 140px;
  position: relative;
  z-index: 20;
  overflow: hidden;
}

.features__container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 24px;
}

.features__header {
  text-align: center;
  margin-bottom: 70px;
}

.features__title {
  font-family: var(--font-body);
  font-size: clamp(48px, 7vw, 84px);
  font-weight: 800;
  color: var(--color-white);
  line-height: 1.02;
  letter-spacing: -0.04em;
  margin-bottom: 22px;
}

.features__title-accent {
  color: var(--color-yellow);
}

.features__sub {
  font-size: 19px;
  color: rgba(255, 255, 255, 0.5);
  line-height: 1.6;
  max-width: 620px;
  margin: 0 auto;
}

/* 3D Perspective Stage Container - Hardware Accelerated */
.grid-3d-wrapper {
  perspective: 1200px;
  width: 100%;
  max-width: 1280px;
  margin: 0 auto;
  padding: 20px 24px 60px;
  overflow: visible;
  box-sizing: border-box;
  transform: translateZ(0); /* force dedicated compositor layer */
}

.grid-3d-stage {
  transform-style: preserve-3d;
  transform-origin: center bottom;
  transform: rotateX(calc(18deg - var(--scroll-p, 0) * 15deg)) translate3d(0, calc((1 - var(--scroll-p, 0)) * 80px), 0) scale(calc(0.95 + var(--scroll-p, 0) * 0.05));
  will-change: transform;
}

.grid-3d-columns {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 28px;
  align-items: start;
}

.grid-col {
  display: flex;
  flex-direction: column;
  gap: 28px;
  will-change: transform;
}

.grid-col--1 {
  transform: translate3d(0, calc(var(--scroll-p, 0) * -40px), 0);
}

.grid-col--2 {
  transform: translate3d(0, calc(var(--scroll-p, 0) * 30px), 0);
}

.grid-col--3 {
  transform: translate3d(0, calc(var(--scroll-p, 0) * -45px), 0);
}

/* Card Individual Exit Fade-Out using GPU-accelerated CSS Variables */
.card-order-0 {
  opacity: var(--card-op-0, 1);
  transform: translate3d(0, var(--card-ty-0, 0px), 0) scale(var(--card-sc-0, 1));
}
.card-order-1 {
  opacity: var(--card-op-1, 1);
  transform: translate3d(0, var(--card-ty-1, 0px), 0) scale(var(--card-sc-1, 1));
}
.card-order-2 {
  opacity: var(--card-op-2, 1);
  transform: translate3d(0, var(--card-ty-2, 0px), 0) scale(var(--card-sc-2, 1));
}
.card-order-3 {
  opacity: var(--card-op-3, 1);
  transform: translate3d(0, var(--card-ty-3, 0px), 0) scale(var(--card-sc-3, 1));
}
.card-order-4 {
  opacity: var(--card-op-4, 1);
  transform: translate3d(0, var(--card-ty-4, 0px), 0) scale(var(--card-sc-4, 1));
}
.card-order-5 {
  opacity: var(--card-op-5, 1);
  transform: translate3d(0, var(--card-ty-5, 0px), 0) scale(var(--card-sc-5, 1));
}

/* Card Styling — Minimalist Clean White Background & Black Text */
.tilted-card {
  background: #FFFFFF;
  border: 1.5px solid rgba(0, 0, 0, 0.08);
  border-radius: 26px;
  padding: 32px 28px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  min-height: 290px;
  position: relative;
  overflow: hidden;
  box-sizing: border-box;
  box-shadow:
    0 20px 45px rgba(0, 0, 0, 0.18),
    0 4px 14px rgba(0, 0, 0, 0.08);
  transition: transform 0.3s cubic-bezier(0.16, 1, 0.3, 1), border-color 0.3s ease, box-shadow 0.3s ease;
  will-change: opacity, transform;
  user-select: none;
  cursor: pointer;
}

.tilted-card:hover {
  border-color: rgba(0, 0, 0, 0.2);
  box-shadow:
    0 32px 70px rgba(0, 0, 0, 0.25),
    0 8px 24px rgba(0, 0, 0, 0.12);
}

.tilted-card__glow {
  display: none; /* No multicolored glow */
}

/* Card Header */
.tilted-card__header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  position: relative;
  z-index: 2;
}

.tilted-card__icon-box {
  width: 52px;
  height: 52px;
  border-radius: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #F4F4F4 !important;
  border: 1px solid rgba(0, 0, 0, 0.08);
}

.swatch-mini-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 3px;
}

.swatch-mini-grid span {
  width: 10px;
  height: 10px;
  border-radius: 3px;
}

.typo-icon-text {
  font-family: var(--font-lato);
  font-size: 22px;
  font-weight: 900;
  color: #0A0A0A;
}

.style-mini-blocks {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4px;
}

.style-mini-blocks span {
  width: 11px;
  height: 11px;
  border-radius: 3px;
  background: rgba(0, 0, 0, 0.25);
}

.style-mini-blocks span:nth-child(1),
.style-mini-blocks span:nth-child(4) {
  background: #0A0A0A;
}

.mesh-row-icon {
  display: flex;
  gap: 4px;
}

.mesh-row-icon span {
  width: 10px;
  height: 10px;
  border: 1.5px dashed #0A0A0A;
  border-radius: 3px;
}

.tilted-card__tag {
  font-size: 11.5px;
  font-weight: 700;
  padding: 6px 14px;
  border-radius: 100px;
  letter-spacing: 0.04em;
  background: #F0F0F0 !important;
  color: #0A0A0A !important;
  border: 1px solid rgba(0, 0, 0, 0.06);
}

/* Card Body */
.tilted-card__body {
  position: relative;
  z-index: 2;
  margin: 18px 0 12px;
}

.tilted-card__title {
  font-family: var(--font-lato);
  font-size: 23px;
  font-weight: 900;
  color: #0A0A0A;
  line-height: 1.2;
  margin-bottom: 10px;
  letter-spacing: -0.02em;
}

.tilted-card__desc {
  font-family: var(--font-montserrat);
  font-size: 14.5px;
  line-height: 1.6;
  color: rgba(10, 10, 10, 0.65);
  font-weight: 400;
}

/* Card Footer */
.tilted-card__footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-top: 1px solid rgba(0, 0, 0, 0.08);
  padding-top: 16px;
  position: relative;
  z-index: 2;
}

.tilted-card__meta {
  font-size: 12.5px;
  font-weight: 600;
  color: rgba(10, 10, 10, 0.45);
  font-family: var(--font-body);
}

.tilted-card__arrow {
  color: #0A0A0A;
  font-size: 16px;
  font-weight: 800;
  transition: transform 0.25s ease;
}

.tilted-card:hover .tilted-card__arrow {
  transform: translateX(5px);
}

/* Responsive */
@media (max-width: 1024px) {
  .grid-3d-columns {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 640px) {
  .features {
    padding: 80px 0 100px;
  }
  .grid-3d-columns {
    grid-template-columns: 1fr;
  }
  .grid-3d-wrapper {
    perspective: 800px;
  }
}
</style>
