<template>
  <section class="hero" id="home" ref="heroRef">
    <!-- Flickering Grid Background Animation -->
    <FlickeringGrid
      :square-size="4"
      :grid-gap="6"
      color="#000000"
      :max-opacity="0.18"
      :flicker-chance="0.12"
    />

    <!-- Floating design cards scattered with varied large & small rectangular sizes -->
    <div class="hero__floating-cards">
      <div
        v-for="(card, idx) in cards"
        :key="idx"
        :ref="el => { if (el) cardEls[idx] = el }"
        :class="[
          'floating-card',
          `floating-card--${idx + 1}`,
          introState === 'clustered' ? 'is-clustered' : '',
          introState === 'scattering' ? 'is-scattering' : '',
          introState === 'settled' ? 'is-settled' : ''
        ]"
      >
        <div class="fc-inner">
          <img :src="card.src" :alt="card.alt" class="fc-photo" loading="eager" />
        </div>
      </div>
    </div>

    <!-- Content -->
    <div
      class="hero__content"
      ref="contentRef"
    >
      <p class="hero__label">AI-POWERED DESIGN ANALYSIS TOOL FOR</p>
      
      <h1 class="hero__headline">
        <span class="hero__line">Study Any</span>
        <span class="hero__line">Design Like a</span>
        <span class="hero__line">
          <span class="hero__highlight">Pro Designer</span>
        </span>
      </h1>

      <p class="hero__sub">
        For Aspiring Designers & Creators
      </p>

      <InteractiveHoverButton
        href="#"
        id="hero-cta"
        size="lg"
        text="START ANALYZING"
      />
    </div>

    <!-- Marquee band -->
    <div class="hero__marquee">
      <div class="marquee-track">
        <span v-for="n in 3" :key="n" class="marquee-content">
          <span class="marquee-item">COLOR PALETTE</span>
          <span class="marquee-dot">✦</span>
          <span class="marquee-item">TYPOGRAPHY</span>
          <span class="marquee-dot">✦</span>
          <span class="marquee-item">DESIGN STYLE</span>
          <span class="marquee-dot">✦</span>
          <span class="marquee-item">CONCEPT</span>
          <span class="marquee-dot">✦</span>
          <span class="marquee-item">LAYOUT</span>
          <span class="marquee-dot">✦</span>
          <span class="marquee-item">FONT DETECTION</span>
          <span class="marquee-dot">✦</span>
        </span>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted, nextTick } from 'vue'
import gsap from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'
import FlickeringGrid from './FlickeringGrid.vue'
import InteractiveHoverButton from './InteractiveHoverButton.vue'

gsap.registerPlugin(ScrollTrigger)

const heroRef = ref(null)
const contentRef = ref(null)
const cardEls = ref([])
const introState = ref('clustered') // 'clustered' | 'scattering' | 'settled'

const cards = [
  { src: '/Photo/0095ecb2-9bb1-4dba-9cfb-80cd7993f008.webp', alt: 'Design Preview 1' },
  { src: '/Photo/19601350-7056-4928-ad74-72cff7d687bd.webp', alt: 'Design Preview 2' },
  { src: '/Photo/4c71abf0-c523-4f75-b15c-02e8ee230e70.webp', alt: 'Design Preview 3' },
  { src: '/Photo/af56ef73-d617-460b-8b28-5f75854a3969.webp', alt: 'Design Preview 4' },
  { src: '/Photo/93106965-22cd-4f5d-8fed-51575455df04.webp', alt: 'Design Preview 5' },
  { src: '/Photo/8e51798c-c426-4f25-a746-5fbb9de3326e.webp', alt: 'Design Preview 6' },
  { src: '/Photo/082ee026-351f-4189-a01d-1825d60e079e.webp', alt: 'Design Preview 7' },
  { src: '/Photo/5235aa4d-46de-457b-ae80-46cb705122d2.webp', alt: 'Design Preview 8' },
  { src: '/Photo/14607995-b138-49f2-894c-41c3e37bcab6.webp', alt: 'Design Preview 9' },
  { src: '/Photo/65b6e3e8-225d-4a57-a775-923be9ab31a2.webp', alt: 'Design Preview 10' },
  { src: '/Photo/7686c5ba-e630-4e74-aeef-1fc0dab5a0d3.webp', alt: 'Design Preview 11' },
  { src: '/Photo/ccec3f2c-94d0-4852-b1cd-94ab1d0ad876.webp', alt: 'Design Preview 12' }
]

// Hand-curated cluster distribution: covers the full rectangular envelope of the headline
// Cards scale up (1.30x - 1.55x) so they solidly blanket the text with overlapping poster layers
const clusterData = [
  // Top row: covers "Study Any" & upper headline area
  { offsetX: -165, offsetY: -120, rotate: -12, scale: 1.35, delay: 0 },
  { offsetX: -10, offsetY: -130, rotate: 8, scale: 1.45, delay: 35 },
  { offsetX: 155, offsetY: -115, rotate: -10, scale: 1.40, delay: 65 },

  // Mid-upper row: covers "Design Like a"
  { offsetX: -190, offsetY: -30, rotate: 14, scale: 1.40, delay: 90 },
  { offsetX: -65, offsetY: -25, rotate: -7, scale: 1.50, delay: 115 },
  { offsetX: 65, offsetY: -20, rotate: 9, scale: 1.45, delay: 140 },
  { offsetX: 185, offsetY: -15, rotate: -13, scale: 1.40, delay: 75 },

  // Lower-mid row: covers "Pro Designer" badge
  { offsetX: -140, offsetY: 65, rotate: 11, scale: 1.45, delay: 125 },
  { offsetX: 0, offsetY: 60, rotate: -8, scale: 1.55, delay: 55 },
  { offsetX: 145, offsetY: 75, rotate: 12, scale: 1.45, delay: 105 },

  // Bottom row: covers "For Aspiring Designers & Creators" & CTA button
  { offsetX: -85, offsetY: 140, rotate: -14, scale: 1.40, delay: 155 },
  { offsetX: 90, offsetY: 135, rotate: 10, scale: 1.40, delay: 175 }
]

let cardClusterData = []
let introTl = null
let scrollTl = null

const calculateCluster = () => {
  if (!heroRef.value) return
  const hero = heroRef.value
  const heroRect = hero.getBoundingClientRect()
  
  // Center precisely on the headline text container
  let targetCenterX = heroRect.width / 2
  let targetCenterY = heroRect.height * 0.44
  if (contentRef.value) {
    const contentRect = contentRef.value.getBoundingClientRect()
    targetCenterX = (contentRect.left - heroRect.left) + contentRect.width / 2
    targetCenterY = (contentRect.top - heroRect.top) + contentRect.height / 2
  }

  // Responsive scale factor for cluster distribution so it fits all screen sizes
  const isMobile = heroRect.width <= 768
  const scaleFactor = isMobile 
    ? Math.max(0.48, Math.min(0.74, heroRect.width / 600))
    : Math.max(0.76, Math.min(1.0, heroRect.width / 1150))

  cardClusterData = []

  cardEls.value.forEach((cardEl, idx) => {
    if (!cardEl) return
    const cfg = clusterData[idx] || { offsetX: 0, offsetY: 0, rotate: 0, scale: 1.35, delay: 0 }

    // Skip if hidden on this device
    if (cardEl.offsetParent === null) {
      cardClusterData[idx] = null
      return
    }

    // Calculate layout center relative to heroRef
    let naturalLeft = cardEl.offsetLeft
    let naturalTop = cardEl.offsetTop
    let parent = cardEl.offsetParent
    while (parent && parent !== hero && hero.contains(parent)) {
      naturalLeft += parent.offsetLeft
      naturalTop += parent.offsetTop
      parent = parent.offsetParent
    }
    const naturalCenterX = naturalLeft + cardEl.offsetWidth / 2
    const naturalCenterY = naturalTop + cardEl.offsetHeight / 2

    const toCenterX = targetCenterX - naturalCenterX
    const toCenterY = targetCenterY - naturalCenterY

    const cx = Math.round(toCenterX + cfg.offsetX * scaleFactor)
    const cy = Math.round(toCenterY + cfg.offsetY * scaleFactor)
    const cr = cfg.rotate
    const cs = isMobile ? parseFloat((cfg.scale * 0.90).toFixed(2)) : cfg.scale
    const restingR = parseFloat(getComputedStyle(cardEl).getPropertyValue('--r')) || 0

    cardClusterData[idx] = {
      cardEl,
      cx,
      cy,
      cr,
      cs,
      restingR,
      delay: cfg.delay
    }
  })
}

// ================= GSAP SCROLLTRIGGER SYSTEM =================
const createScrollAnimation = () => {
  if (scrollTl) {
    if (scrollTl.scrollTrigger) scrollTl.scrollTrigger.kill()
    scrollTl.kill()
    scrollTl = null
  }

  // ScrollTrigger timeline with smooth 1.2s scrub
  scrollTl = gsap.timeline({
    scrollTrigger: {
      trigger: heroRef.value,
      start: 'top top',
      end: '+=460',
      scrub: 1.2, // Silky smooth GSAP scrub catching up without any jitter
      invalidateOnRefresh: true,
      onUpdate: (self) => {
        const p = self.progress
        if (heroRef.value) {
          heroRef.value.classList.toggle('is-scrolled', p > 0.02)
        }
        const z = Math.round(5 + p * 25)
        cardEls.value.forEach((cardEl) => {
          if (cardEl) cardEl.style.zIndex = z
        })
      }
    }
  })

  // Animate cards from perimeter (0, 0, restingR, 1) back to cluster (cx, cy, cr, cs)
  cardEls.value.forEach((cardEl, idx) => {
    const item = cardClusterData[idx]
    if (!item || !cardEl) return

    scrollTl.fromTo(
      cardEl,
      {
        x: 0,
        y: 0,
        rotation: item.restingR,
        scale: 1
      },
      {
        x: item.cx,
        y: item.cy,
        rotation: item.cr,
        scale: item.cs,
        ease: 'power1.inOut'
      },
      0
    )
  })
}

const runIntroAndScroll = () => {
  calculateCluster()

  // If page is already scrolled down, immediately activate ScrollTrigger
  if (window.scrollY > 20) {
    introState.value = 'settled'
    createScrollAnimation()
    return
  }

  introState.value = 'clustered'

  // Position cards in initial cluster pile
  cardEls.value.forEach((cardEl, idx) => {
    const item = cardClusterData[idx]
    if (!item || !cardEl) return
    gsap.set(cardEl, {
      x: item.cx,
      y: item.cy,
      rotation: item.cr,
      scale: item.cs,
      zIndex: 25
    })
  })

  // Staggered scatter burst outwards using GSAP
  introTl = gsap.timeline({
    delay: 0.35,
    onComplete: () => {
      introState.value = 'settled'
      createScrollAnimation()
    }
  })

  cardEls.value.forEach((cardEl, idx) => {
    const item = cardClusterData[idx]
    if (!item || !cardEl) return
    introTl.to(
      cardEl,
      {
        x: 0,
        y: 0,
        rotation: item.restingR,
        scale: 1,
        duration: 1.3,
        ease: 'power3.out'
      },
      (item.delay || 0) / 1000
    )
  })
}

const onResize = () => {
  calculateCluster()
  ScrollTrigger.refresh()
}

onMounted(() => {
  nextTick(() => {
    runIntroAndScroll()
    window.addEventListener('resize', onResize, { passive: true })
  })
})

onUnmounted(() => {
  if (introTl) introTl.kill()
  if (scrollTl) {
    if (scrollTl.scrollTrigger) scrollTl.scrollTrigger.kill()
    scrollTl.kill()
  }
  ScrollTrigger.getAll().forEach(t => t.kill())
  window.removeEventListener('resize', onResize)
})
</script>

<style scoped>
.hero {
  min-height: 100vh;
  background: var(--color-yellow);
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: space-between;
  padding: calc(var(--nav-height) + 12px) 24px 0;
  overflow: visible;
}

/* Floating cards — Layered ABOVE text content so cards physically cover the headline */
.hero__floating-cards {
  position: absolute;
  inset: 0;
  pointer-events: none;
  z-index: 20;
}

.floating-card {
  position: absolute;
  overflow: visible;
  pointer-events: auto;
  cursor: pointer;
  z-index: 2;
  will-change: transform;
  transform: translateZ(0);
  -webkit-backface-visibility: hidden;
  backface-visibility: hidden;
  contain: layout style;
}

.floating-card:hover {
  z-index: 50 !important;
}

/* Natural photo styling — completely borderless, hardware-composited */
.fc-inner {
  width: 100%;
  height: 100%;
  position: relative;
  transition: transform 0.35s cubic-bezier(0.16, 1, 0.3, 1);
  filter: drop-shadow(0 16px 28px rgba(0, 0, 0, 0.28));
  transform: translateZ(0);
  -webkit-backface-visibility: hidden;
  backface-visibility: hidden;
}

.floating-card:hover .fc-inner {
  transform: scale(1.08) translateY(-4px);
}

.fc-photo {
  width: 100%;
  height: 100%;
  object-fit: contain;
  display: block;
  pointer-events: none;
  user-select: none;
  -webkit-user-drag: none;
}

/* Pause idle bobbing during active scroll so cards cluster solidly */
.hero.is-scrolled .fc-inner {
  animation: none !important;
}

/* Floating Idle animations on .fc-inner (runs only when resting at top) */
.hero:not(.is-scrolled) .floating-card.is-settled.floating-card--1 .fc-inner { animation: card-float-1 5.6s ease-in-out infinite; }
.hero:not(.is-scrolled) .floating-card.is-settled.floating-card--2 .fc-inner { animation: card-float-2 6.2s ease-in-out infinite 0.6s; }
.hero:not(.is-scrolled) .floating-card.is-settled.floating-card--3 .fc-inner { animation: card-float-1 4.8s ease-in-out infinite 1.2s; }
.hero:not(.is-scrolled) .floating-card.is-settled.floating-card--4 .fc-inner { animation: card-float-2 5.8s ease-in-out infinite 0.4s; }
.hero:not(.is-scrolled) .floating-card.is-settled.floating-card--5 .fc-inner { animation: card-float-1 6.5s ease-in-out infinite 1.5s; }
.hero:not(.is-scrolled) .floating-card.is-settled.floating-card--6 .fc-inner { animation: card-float-2 5.2s ease-in-out infinite 0.9s; }
.hero:not(.is-scrolled) .floating-card.is-settled.floating-card--7 .fc-inner { animation: card-float-2 5.6s ease-in-out infinite 0.7s; }
.hero:not(.is-scrolled) .floating-card.is-settled.floating-card--8 .fc-inner { animation: card-float-1 6s ease-in-out infinite 1.1s; }
.hero:not(.is-scrolled) .floating-card.is-settled.floating-card--9 .fc-inner { animation: card-float-2 5.4s ease-in-out infinite 0.3s; }
.hero:not(.is-scrolled) .floating-card.is-settled.floating-card--10 .fc-inner { animation: card-float-1 6.8s ease-in-out infinite 1.4s; }
.hero:not(.is-scrolled) .floating-card.is-settled.floating-card--11 .fc-inner { animation: card-float-2 5.1s ease-in-out infinite 0.5s; }
.hero:not(.is-scrolled) .floating-card.is-settled.floating-card--12 .fc-inner { animation: card-float-1 6.2s ease-in-out infinite 1.8s; }

/* ================= SUBSTANTIAL CARD POSITIONS (DESKTOP) ================= */

/* 1. Large Top-Left Hero Card */
.floating-card--1 {
  width: 250px; height: 205px;
  top: 8%; left: 2%;
  --r: -6deg;
}

/* 2. Medium Mid-Left */
.floating-card--2 {
  width: 185px; height: 185px;
  top: 36%; left: 4%;
  --r: 5deg;
}

/* 3. Inner-Left */
.floating-card--3 {
  width: 155px; height: 165px;
  top: 48%; left: 16%;
  --r: -4deg;
}

/* 4. Lower-Left Portrait */
.floating-card--4 {
  width: 160px; height: 200px;
  bottom: 18%; left: 11%;
  --r: 3deg;
}

/* 5. Extra Large Bottom-Left Bleed Card */
.floating-card--5 {
  width: 260px; height: 175px;
  bottom: -28px; left: 2%;
  z-index: 1;
  --r: -4deg;
}

/* 6. Mid-Bottom Accent */
.floating-card--6 {
  width: 155px; height: 175px;
  bottom: 8%; left: 21%;
  --r: -2deg;
}

/* 7. Top-Right */
.floating-card--7 {
  width: 170px; height: 170px;
  top: 8%; right: 16%;
  --r: 6deg;
}

/* 8. Medium Top-Right Portrait */
.floating-card--8 {
  width: 180px; height: 220px;
  top: 20%; right: 21%;
  --r: -5deg;
}

/* 9. Large Top-Right Landscape */
.floating-card--9 {
  width: 250px; height: 175px;
  top: 22%; right: 2%;
  --r: 5deg;
}

/* 10. Large Mid-Right Poster */
.floating-card--10 {
  width: 210px; height: 240px;
  top: 45%; right: 9%;
  --r: -3deg;
}

/* 11. Lower-Right */
.floating-card--11 {
  width: 160px; height: 170px;
  bottom: 10%; right: 21%;
  --r: 4deg;
}

/* 12. Extra Large Bottom-Right Bleed Card */
.floating-card--12 {
  width: 270px; height: 185px;
  bottom: -30px; right: 2%;
  z-index: 1;
  --r: 4deg;
}

@keyframes card-float-1 {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}

@keyframes card-float-2 {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-12px); }
}

/* Content — Stays 100% sharp and crisp (NO artificial blur), sits below floating cards layer */
.hero__content {
  text-align: center;
  position: relative;
  z-index: 2;
  max-width: 840px;
  margin: auto 0;
  padding: 10px 0;
}

.hero__label {
  font-size: 13px;
  font-weight: 700;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: rgba(10,10,10,0.55);
  margin-bottom: 18px;
  font-family: var(--font-body);
}

.hero__headline {
  font-family: var(--font-headline);
  font-size: clamp(46px, 7vw, 92px);
  font-weight: 800;
  line-height: 0.96;
  letter-spacing: -0.04em;
  color: var(--color-black);
  margin-bottom: 20px;
}

.hero__line {
  display: block;
}

.hero__highlight {
  display: inline-block;
  background: var(--color-black);
  color: var(--color-cream);
  padding: 4px 26px 8px;
  border-radius: 14px;
  margin-top: 4px;
}

.hero__sub {
  font-size: 17px;
  line-height: 1.5;
  color: rgba(10,10,10,0.6);
  margin-bottom: 26px;
  font-weight: 400;
}

/* Marquee - Sits ON TOP of bleeding photo cards */
.hero__marquee {
  width: calc(100% + 48px);
  margin-left: -24px;
  margin-right: -24px;
  overflow: hidden;
  background: var(--color-white);
  border-top: 1.5px solid rgba(0,0,0,0.06);
  border-bottom: 1.5px solid rgba(0,0,0,0.06);
  padding: 16px 0;
  position: relative;
  z-index: 30;
  margin-top: auto;
  box-shadow: 0 4px 24px rgba(0,0,0,0.06);
}

.marquee-track {
  display: flex;
  flex-direction: row;
  flex-wrap: nowrap;
  width: max-content;
  will-change: transform;
  animation: marquee 25s linear infinite;
}

.marquee-content {
  display: inline-flex;
  flex-direction: row;
  flex-wrap: nowrap;
  align-items: center;
  gap: 0;
  flex-shrink: 0;
  white-space: nowrap;
}

.marquee-item {
  font-family: var(--font-terminal);
  font-size: clamp(22px, 3.2vw, 36px);
  font-weight: 700;
  color: var(--color-black);
  letter-spacing: 0.06em;
  padding: 0 22px;
  white-space: nowrap;
  flex-shrink: 0;
}

.marquee-dot {
  color: var(--color-yellow-dark);
  font-size: clamp(22px, 3vw, 32px);
  padding: 0 8px;
  line-height: 1;
  display: inline-flex;
  align-items: center;
  flex-shrink: 0;
}

@keyframes marquee {
  from { transform: translateX(0); }
  to { transform: translateX(-33.333%); }
}

@media (max-width: 1024px) {
  .floating-card--3,
  .floating-card--6,
  .floating-card--7,
  .floating-card--11 {
    display: none !important;
  }
}

@media (max-width: 768px) {
  .hero {
    overflow: hidden;
  }

  .hero__floating-cards {
    display: block;
  }

  /* ================= RESPONSIVE CARD SIZES (MOBILE) ================= */
  
  /* 1. Kiri Atas */
  .floating-card--1 {
    display: block;
    width: 150px;
    height: 120px;
    top: 72px;
    left: -10px;
    z-index: 3;
    --r: -8deg;
  }

  /* 2. Tengah-Kiri Atas */
  .floating-card--2 {
    display: block;
    width: 115px;
    height: 115px;
    top: 96px;
    left: 20%;
    z-index: 1;
    --r: 6deg;
  }

  /* 7. Tengah-Kanan Atas */
  .floating-card--7 {
    display: block;
    width: 110px;
    height: 110px;
    top: 76px;
    right: 22%;
    z-index: 1;
    --r: -5deg;
  }

  /* 8. Kanan Atas */
  .floating-card--8 {
    display: block;
    width: 140px;
    height: 170px;
    top: 74px;
    right: -8px;
    z-index: 3;
    --r: 8deg;
  }

  /* 4. Kiri Bawah */
  .floating-card--4 {
    display: block;
    width: 120px;
    height: 155px;
    bottom: 130px;
    left: 10%;
    z-index: 1;
    --r: 5deg;
  }

  /* 5. Kiri Bawah Luar */
  .floating-card--5 {
    display: block;
    width: 170px;
    height: 125px;
    bottom: 60px;
    left: -12px;
    z-index: 4;
    --r: -7deg;
  }

  /* 6. Tengah Bawah */
  .floating-card--6 {
    display: block;
    width: 115px;
    height: 135px;
    bottom: 68px;
    left: 34%;
    z-index: 2;
    --r: -4deg;
  }

  /* 11. Tengah-Kanan Bawah */
  .floating-card--11 {
    display: block;
    width: 120px;
    height: 120px;
    bottom: 132px;
    right: 14%;
    z-index: 1;
    --r: 7deg;
  }

  /* 12. Kanan Bawah Luar */
  .floating-card--12 {
    display: block;
    width: 170px;
    height: 125px;
    bottom: 60px;
    right: -10px;
    z-index: 4;
    --r: 7deg;
  }

  /* Sembunyikan kartu lainnya agar tidak crowded di mobile */
  .floating-card--3,
  .floating-card--9,
  .floating-card--10 {
    display: none !important;
  }

  .hero:not(.is-scrolled) .floating-card.is-settled.floating-card--1 .fc-inner { animation: card-float-1 5s ease-in-out infinite; }
  .hero:not(.is-scrolled) .floating-card.is-settled.floating-card--2 .fc-inner { animation: card-float-2 5.8s ease-in-out infinite 0.4s; }
  .hero:not(.is-scrolled) .floating-card.is-settled.floating-card--7 .fc-inner { animation: card-float-1 5.2s ease-in-out infinite 0.7s; }
  .hero:not(.is-scrolled) .floating-card.is-settled.floating-card--8 .fc-inner { animation: card-float-2 5.5s ease-in-out infinite 0.3s; }
  .hero:not(.is-scrolled) .floating-card.is-settled.floating-card--4 .fc-inner { animation: card-float-2 5.6s ease-in-out infinite 0.6s; }
  .hero:not(.is-scrolled) .floating-card.is-settled.floating-card--5 .fc-inner { animation: card-float-1 6s ease-in-out infinite 1s; }
  .hero:not(.is-scrolled) .floating-card.is-settled.floating-card--6 .fc-inner { animation: card-float-2 5.2s ease-in-out infinite 0.5s; }
  .hero:not(.is-scrolled) .floating-card.is-settled.floating-card--11 .fc-inner { animation: card-float-1 5.4s ease-in-out infinite 0.7s; }
  .hero:not(.is-scrolled) .floating-card.is-settled.floating-card--12 .fc-inner { animation: card-float-2 5.8s ease-in-out infinite 1.2s; }
}
</style>
