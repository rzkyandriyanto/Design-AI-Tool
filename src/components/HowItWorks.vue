<template>
  <section class="hiw" id="how-it-works" ref="sectionRef">
    <!-- Horizontal Scroll-Linked Watermark Track -->
    <div class="hiw__watermark-track" :style="{ transform: `translate3d(${watermarkX}px, 0, 0)` }">
      <span class="hiw__watermark-text">
        HOW IT WORKS ✦ HOW IT WORKS ✦ HOW IT WORKS ✦ HOW IT WORKS
      </span>
    </div>

    <div class="hiw__container">
      <!-- Left: Headline and Explanation -->
      <div class="hiw__left">
        <h2 class="hiw__title">
          Design analysis<br/>
          that doesn't<br/>
          <span class="hiw__title-accent">overwhelm you.</span>
        </h2>

        <p class="hiw__sub">
          Real design breakdowns from interfaces you actually love. Study the creative intent, optical hierarchy, and reasoning without the fluff.
        </p>

        <div class="hiw__bullets">
          <div class="hiw__bullet">
            <span class="hiw__bullet-num">01</span>
            <span class="hiw__bullet-text">Drop in any screenshot, video, or link</span>
          </div>
          <div class="hiw__bullet">
            <span class="hiw__bullet-num">02</span>
            <span class="hiw__bullet-text">Instant palette, typography & spatial deconstruction</span>
          </div>
          <div class="hiw__bullet">
            <span class="hiw__bullet-num">03</span>
            <span class="hiw__bullet-text">Turn inspiration into actionable design mastery</span>
          </div>
        </div>

        <div class="hiw__cta-wrap">
          <InteractiveHoverButton
            href="#home"
            id="hiw-cta-btn"
            variant="yellow"
            size="lg"
            text="START FREE ANALYSIS"
          />
        </div>
      </div>

      <!-- Right: Real Photo Showcase Cards -->
      <div class="hiw__right">
        <div class="hiw__cards-grid">
          <div
            v-for="(card, i) in previewCards"
            :key="i"
            class="hiw-photo-card"
            :id="`hiw-card-${i + 1}`"
          >
            <!-- Card Image Preview -->
            <div class="hiw-photo-card__img-wrap">
              <img :src="card.image" :alt="card.title" class="hiw-photo-card__img" />
              <span class="hiw-photo-card__step-tag">{{ card.step }}</span>
            </div>

            <!-- Card Content Info -->
            <div class="hiw-photo-card__body">
              <div class="hiw-photo-card__header">
                <span class="hiw-photo-card__dot" :style="{ background: card.color }"></span>
                <span class="hiw-photo-card__category">{{ card.category }}</span>
              </div>
              <h3 class="hiw-photo-card__title">{{ card.title }}</h3>
              <p class="hiw-photo-card__desc">{{ card.desc }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import InteractiveHoverButton from './InteractiveHoverButton.vue'

const sectionRef = ref(null)
const watermarkX = ref(0)
let animationFrameId = null
let isVisible = false
let observer = null

const updateWatermark = () => {
  if (!sectionRef.value || !isVisible) return
  const rect = sectionRef.value.getBoundingClientRect()
  const windowHeight = window.innerHeight
  
  const total = windowHeight + rect.height
  const current = windowHeight - rect.top
  const p = Math.max(0, Math.min(1, current / total))
  
  const shiftDistance = 850
  watermarkX.value = Math.round(200 - p * shiftDistance)
}

const onScroll = () => {
  if (animationFrameId) return
  animationFrameId = window.requestAnimationFrame(() => {
    updateWatermark()
    animationFrameId = null
  })
}

onMounted(() => {
  if (sectionRef.value) {
    observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        isVisible = entry.isIntersecting
        if (isVisible) updateWatermark()
      })
    }, { rootMargin: '120px 0px 120px 0px' })

    observer.observe(sectionRef.value)
  }

  window.addEventListener('scroll', onScroll, { passive: true })
  window.addEventListener('resize', onScroll, { passive: true })
  updateWatermark()
})

onUnmounted(() => {
  if (observer) observer.disconnect()
  if (animationFrameId) window.cancelAnimationFrame(animationFrameId)
  window.removeEventListener('scroll', onScroll)
  window.removeEventListener('resize', onScroll)
})

const previewCards = [
  {
    step: '01',
    image: '/Photo/2aa48744-db2c-40fe-9d66-e5c25c23c621.webp',
    title: 'Drop & Upload Interface',
    desc: 'Drag & drop any design capture. PNG, JPG, WebP, or screen recording up to 20MB.',
    category: 'INPUT LAYER',
    color: '#FBBC05'
  },
  {
    step: '02',
    image: '/Photo/5e983f02-c83e-4cce-8dc5-75c7f442bb02.webp',
    title: 'AI Structural Scan',
    desc: 'Scans typography, color ratios, spacing rhythms, and UI layout hierarchy in seconds.',
    category: 'ANALYSIS ENGINE',
    color: '#38BDF8'
  },
  {
    step: '03',
    image: '/Photo/787df4eb-6806-4022-bdaa-d2f6354ca67e.webp',
    title: 'Learn & Apply Intent',
    desc: 'Inspect color moods, font pairings, and understand the design decisions behind the work.',
    category: 'BREAKDOWN REPORT',
    color: '#22C55E'
  }
]
</script>

<style scoped>
.hiw {
  background: var(--color-purple);
  padding: 130px 32px 150px;
  position: relative;
  overflow: hidden;
}

/* Horizontal Scroll-Linked Watermark Track */
.hiw__watermark-track {
  position: absolute;
  bottom: -30px;
  left: 0;
  white-space: nowrap;
  pointer-events: none;
  z-index: 1;
  will-change: transform;
  transition: transform 0.1s cubic-bezier(0.1, 0.9, 0.2, 1);
}

.hiw__watermark-text {
  font-family: var(--font-akira);
  font-size: clamp(160px, 28vw, 380px);
  font-weight: 900;
  color: rgba(255, 255, 255, 0.08);
  line-height: 0.75;
  letter-spacing: -0.02em;
  text-transform: uppercase;
  display: inline-block;
  user-select: none;
}

.hiw__container {
  max-width: 1280px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 0.95fr 1.25fr;
  gap: 64px;
  align-items: start;
  position: relative;
  z-index: 2;
}

/* Left Column */
.hiw__left {
  position: sticky;
  top: 100px;
  text-align: left;
}

.hiw__title {
  font-family: var(--font-cabinet);
  font-size: clamp(38px, 4.6vw, 56px);
  font-weight: 800;
  color: var(--color-white);
  line-height: 1.05;
  letter-spacing: -0.03em;
  margin-bottom: 20px;
}

.hiw__title-accent {
  color: var(--color-yellow);
}

.hiw__sub {
  font-family: var(--font-montserrat);
  font-size: 16px;
  line-height: 1.65;
  color: rgba(255, 255, 255, 0.7);
  margin-bottom: 30px;
}

.hiw__bullets {
  display: flex;
  flex-direction: column;
  gap: 14px;
  margin-bottom: 36px;
}

.hiw__bullet {
  display: flex;
  align-items: center;
  gap: 14px;
}

.hiw__bullet-num {
  font-family: var(--font-display);
  font-size: 13px;
  font-weight: 800;
  color: var(--color-yellow);
  background: rgba(251, 188, 5, 0.15);
  border: 1px solid rgba(251, 188, 5, 0.3);
  padding: 3px 8px;
  border-radius: 6px;
}

.hiw__bullet-text {
  font-size: 14.5px;
  font-weight: 600;
  color: rgba(255, 255, 255, 0.88);
}

.hiw__cta-wrap {
  display: flex;
  align-items: center;
}

/* Right Column: Photo Cards Grid */
.hiw__cards-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.hiw-photo-card {
  background: rgba(255, 255, 255, 0.08);
  border: 1.5px solid rgba(255, 255, 255, 0.12);
  border-radius: 20px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  backdrop-filter: blur(12px);
  box-shadow:
    0 20px 50px rgba(0, 0, 0, 0.35),
    0 4px 12px rgba(0, 0, 0, 0.2);
  transition: transform 0.35s ease, border-color 0.35s ease, box-shadow 0.35s ease;
}

.hiw-photo-card:hover {
  transform: translateY(-8px);
  border-color: rgba(251, 188, 5, 0.4);
  box-shadow:
    0 30px 70px rgba(0, 0, 0, 0.5),
    0 8px 24px rgba(251, 188, 5, 0.15);
}

/* Card Image Wrap */
.hiw-photo-card__img-wrap {
  width: 100%;
  height: 180px;
  position: relative;
  overflow: hidden;
  background: #111;
}

.hiw-photo-card__img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  transition: transform 0.45s ease;
}

.hiw-photo-card:hover .hiw-photo-card__img {
  transform: scale(1.08);
}

.hiw-photo-card__step-tag {
  position: absolute;
  top: 12px;
  right: 12px;
  background: rgba(10, 10, 10, 0.75);
  border: 1px solid rgba(255, 255, 255, 0.2);
  backdrop-filter: blur(8px);
  color: #fff;
  font-family: var(--font-display);
  font-size: 11px;
  font-weight: 800;
  padding: 3px 8px;
  border-radius: 6px;
  letter-spacing: 0.04em;
}

/* Card Body */
.hiw-photo-card__body {
  padding: 20px 18px;
  display: flex;
  flex-direction: column;
  flex: 1;
}

.hiw-photo-card__header {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 10px;
}

.hiw-photo-card__dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
}

.hiw-photo-card__category {
  font-size: 10.5px;
  font-weight: 700;
  letter-spacing: 0.08em;
  color: rgba(255, 255, 255, 0.6);
  text-transform: uppercase;
}

.hiw-photo-card__title {
  font-family: var(--font-display);
  font-size: 16.5px;
  font-weight: 700;
  color: #FFFFFF;
  line-height: 1.25;
  margin-bottom: 8px;
}

.hiw-photo-card__desc {
  font-family: var(--font-montserrat);
  font-size: 12.5px;
  line-height: 1.55;
  color: rgba(255, 255, 255, 0.6);
}

/* Responsive */
@media (max-width: 1024px) {
  .hiw__container {
    grid-template-columns: 1fr;
    gap: 48px;
  }
  .hiw__left {
    position: static;
    max-width: 100%;
  }
  .hiw__cards-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

@media (max-width: 768px) {
  .hiw__cards-grid {
    grid-template-columns: 1fr;
  }
  .hiw-photo-card__img-wrap {
    height: 200px;
  }
}
</style>
