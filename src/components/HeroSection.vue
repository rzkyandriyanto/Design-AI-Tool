<template>
  <section class="hero" id="home">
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
      <!-- 1. Top Left [LARGE HERO CARD] -->
      <div class="floating-card floating-card--1">
        <div class="fc-inner">
          <img src="/Photo/0095ecb2-9bb1-4dba-9cfb-80cd7993f008.webp" alt="Design Preview 1" class="fc-photo" />
        </div>
      </div>

      <!-- 2. Mid Left [MEDIUM SQUARE] -->
      <div class="floating-card floating-card--2">
        <div class="fc-inner">
          <img src="/Photo/19601350-7056-4928-ad74-72cff7d687bd.webp" alt="Design Preview 2" class="fc-photo" />
        </div>
      </div>

      <!-- 3. Inner Left [TINY ACCENT CARD] -->
      <div class="floating-card floating-card--3">
        <div class="fc-inner">
          <img src="/Photo/4c71abf0-c523-4f75-b15c-02e8ee230e70.webp" alt="Design Preview 3" class="fc-photo" />
        </div>
      </div>

      <!-- 4. Lower Left [SMALL PORTRAIT] -->
      <div class="floating-card floating-card--4">
        <div class="fc-inner">
          <img src="/Photo/af56ef73-d617-460b-8b28-5f75854a3969.webp" alt="Design Preview 4" class="fc-photo" />
        </div>
      </div>

      <!-- 5. Bottom Left [EXTRA LARGE BLEED CARD - Overlapping Marquee] -->
      <div class="floating-card floating-card--5">
        <div class="fc-inner">
          <img src="/Photo/93106965-22cd-4f5d-8fed-51575455df04.webp" alt="Design Preview 5" class="fc-photo" />
        </div>
      </div>

      <!-- 6. Mid-Bottom Left [SMALL ACCENT] -->
      <div class="floating-card floating-card--6">
        <div class="fc-inner">
          <img src="/Photo/8e51798c-c426-4f25-a746-5fbb9de3326e.webp" alt="Design Preview 6" class="fc-photo" />
        </div>
      </div>

      <!-- 7. Top Right [SMALL SQUARE] -->
      <div class="floating-card floating-card--7">
        <div class="fc-inner">
          <img src="/Photo/082ee026-351f-4189-a01d-1825d60e079e.webp" alt="Design Preview 7" class="fc-photo" />
        </div>
      </div>

      <!-- 8. Top Right Mid [MEDIUM PORTRAIT] -->
      <div class="floating-card floating-card--8">
        <div class="fc-inner">
          <img src="/Photo/5235aa4d-46de-457b-ae80-46cb705122d2.webp" alt="Design Preview 8" class="fc-photo" />
        </div>
      </div>

      <!-- 9. Top Right Outer [LARGE LANDSCAPE] -->
      <div class="floating-card floating-card--9">
        <div class="fc-inner">
          <img src="/Photo/14607995-b138-49f2-894c-41c3e37bcab6.webp" alt="Design Preview 9" class="fc-photo" />
        </div>
      </div>

      <!-- 10. Mid Right [LARGE POSTER GRID] -->
      <div class="floating-card floating-card--10">
        <div class="fc-inner">
          <img src="/Photo/65b6e3e8-225d-4a57-a775-923be9ab31a2.webp" alt="Design Preview 10" class="fc-photo" />
        </div>
      </div>

      <!-- 11. Lower Right [SMALL SQUARE] -->
      <div class="floating-card floating-card--11">
        <div class="fc-inner">
          <img src="/Photo/7686c5ba-e630-4e74-aeef-1fc0dab5a0d3.webp" alt="Design Preview 11" class="fc-photo" />
        </div>
      </div>

      <!-- 12. Bottom Right [EXTRA LARGE BLEED CARD - Overlapping Marquee] -->
      <div class="floating-card floating-card--12">
        <div class="fc-inner">
          <img src="/Photo/ccec3f2c-94d0-4852-b1cd-94ab1d0ad876.webp" alt="Design Preview 12" class="fc-photo" />
        </div>
      </div>
    </div>

    <!-- Content -->
    <div class="hero__content" ref="contentRef">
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
import { ref, onMounted } from 'vue'
import FlickeringGrid from './FlickeringGrid.vue'
import InteractiveHoverButton from './InteractiveHoverButton.vue'

const contentRef = ref(null)

onMounted(() => {
  if (contentRef.value) {
    contentRef.value.style.opacity = '0'
    contentRef.value.style.transform = 'translateY(20px)'
    requestAnimationFrame(() => {
      contentRef.value.style.transition = 'opacity 0.8s ease, transform 0.8s ease'
      contentRef.value.style.opacity = '1'
      contentRef.value.style.transform = 'translateY(0)'
    })
  }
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

/* Floating cards */
.hero__floating-cards {
  position: absolute;
  inset: 0;
  pointer-events: none;
  z-index: 1;
}

.floating-card {
  position: absolute;
  overflow: visible;
  pointer-events: auto;
  cursor: pointer;
  transition: transform 0.4s cubic-bezier(0.16, 1, 0.3, 1), z-index 0.2s ease;
}

.floating-card:hover {
  z-index: 50 !important;
}

/* Natural photo styling — completely borderless, fits actual photo shape */
.fc-inner {
  width: 100%;
  height: 100%;
  position: relative;
  transition: transform 0.35s cubic-bezier(0.16, 1, 0.3, 1), filter 0.35s ease;
  filter: drop-shadow(0 16px 28px rgba(0, 0, 0, 0.22));
}

.floating-card:hover .fc-inner {
  transform: scale(1.08) translateY(-4px);
  filter: drop-shadow(0 24px 40px rgba(0, 0, 0, 0.35));
}

.fc-photo {
  width: 100%;
  height: 100%;
  object-fit: contain;
  display: block;
}

/* ================= LARGE, MEDIUM & SMALL POSITIONS ================= */

/* 1. Large Top-Left Hero Card */
.floating-card--1 {
  width: 220px; height: 180px;
  top: 9%; left: 3%;
  transform: rotate(-6deg);
  animation: card-float-1 5.6s ease-in-out infinite;
}

/* 2. Medium Mid-Left */
.floating-card--2 {
  width: 140px; height: 140px;
  top: 38%; left: 6%;
  transform: rotate(5deg);
  animation: card-float-2 6.2s ease-in-out infinite 0.6s;
}

/* 3. Small Inner-Left */
.floating-card--3 {
  width: 68px; height: 72px;
  top: 49%; left: 18%;
  transform: rotate(-4deg);
  animation: card-float-1 4.8s ease-in-out infinite 1.2s;
}

/* 4. Small Lower-Left Portrait */
.floating-card--4 {
  width: 80px; height: 105px;
  bottom: 19%; left: 13%;
  transform: rotate(3deg);
  animation: card-float-2 5.8s ease-in-out infinite 0.4s;
}

/* 5. Extra Large Bottom-Left Bleed Card (Sits under marquee) */
.floating-card--5 {
  width: 215px; height: 140px;
  bottom: -28px; left: 3%;
  z-index: 1;
  transform: rotate(-4deg);
  animation: card-float-1 6.5s ease-in-out infinite 1.5s;
}

/* 6. Small Mid-Bottom Accent */
.floating-card--6 {
  width: 72px; height: 84px;
  bottom: 10%; left: 21%;
  transform: rotate(-2deg);
  animation: card-float-2 5.2s ease-in-out infinite 0.9s;
}

/* 7. Small Top-Right */
.floating-card--7 {
  width: 84px; height: 84px;
  top: 9%; right: 18%;
  transform: rotate(6deg);
  animation: card-float-2 5.6s ease-in-out infinite 0.7s;
}

/* 8. Medium Top-Right Portrait */
.floating-card--8 {
  width: 125px; height: 150px;
  top: 22%; right: 23%;
  transform: rotate(-5deg);
  animation: card-float-1 6s ease-in-out infinite 1.1s;
}

/* 9. Large Top-Right Landscape */
.floating-card--9 {
  width: 195px; height: 135px;
  top: 24%; right: 3%;
  transform: rotate(5deg);
  animation: card-float-2 5.4s ease-in-out infinite 0.3s;
}

/* 10. Large Mid-Right Poster */
.floating-card--10 {
  width: 155px; height: 175px;
  top: 46%; right: 11%;
  transform: rotate(-3deg);
  animation: card-float-1 6.8s ease-in-out infinite 1.4s;
}

/* 11. Small Lower-Right */
.floating-card--11 {
  width: 95px; height: 100px;
  bottom: 12%; right: 23%;
  transform: rotate(4deg);
  animation: card-float-2 5.1s ease-in-out infinite 0.5s;
}

/* 12. Extra Large Bottom-Right Bleed Card (Sits under marquee) */
.floating-card--12 {
  width: 230px; height: 150px;
  bottom: -30px; right: 3%;
  z-index: 1;
  transform: rotate(4deg);
  animation: card-float-1 6.2s ease-in-out infinite 1.8s;
}

@keyframes card-float-1 {
  0%, 100% { transform: translateY(0) rotate(var(--r, -4deg)); }
  50% { transform: translateY(-10px) rotate(var(--r, -4deg)); }
}

@keyframes card-float-2 {
  0%, 100% { transform: translateY(0) rotate(var(--r, 4deg)); }
  50% { transform: translateY(-12px) rotate(var(--r, 4deg)); }
}

/* Content */
.hero__content {
  text-align: center;
  position: relative;
  z-index: 10;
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
  z-index: 20;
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
    display: none;
  }
}

@media (max-width: 768px) {
  .hero {
    overflow: hidden;
  }

  .hero__floating-cards {
    display: block;
  }

  /* ================= AREA ATAS (DI BAWAH NAVBAR) ================= */
  
  /* 1. Kiri Atas - GEDE (Hero Card) */
  .floating-card--1 {
    display: block;
    width: 120px;
    height: 96px;
    top: 76px;
    left: -12px;
    z-index: 3;
    transform: rotate(-8deg);
    animation: card-float-1 5s ease-in-out infinite;
  }

  /* 2. Tengah-Kiri Atas - KECIL (Accent Stamp) */
  .floating-card--2 {
    display: block;
    width: 48px;
    height: 48px;
    top: 112px;
    left: 23%;
    z-index: 1;
    transform: rotate(6deg);
    animation: card-float-2 5.8s ease-in-out infinite 0.4s;
  }

  /* 7. Tengah-Kanan Atas - KECIL BANGET (Tiny Accent) */
  .floating-card--7 {
    display: block;
    width: 44px;
    height: 44px;
    top: 80px;
    right: 25%;
    z-index: 1;
    transform: rotate(-5deg);
    animation: card-float-1 5.2s ease-in-out infinite 0.7s;
  }

  /* 8. Kanan Atas - SEDANG-GEDE (Portrait Poster) */
  .floating-card--8 {
    display: block;
    width: 96px;
    height: 118px;
    top: 78px;
    right: -10px;
    z-index: 3;
    transform: rotate(8deg);
    animation: card-float-2 5.5s ease-in-out infinite 0.3s;
  }

  /* ================= AREA BAWAH (DI ATAS MARQUEE) ================= */

  /* 4. Kiri Bawah Atas - SEDANG (Portrait) */
  .floating-card--4 {
    display: block;
    width: 62px;
    height: 82px;
    bottom: 136px;
    left: 15%;
    z-index: 1;
    transform: rotate(5deg);
    animation: card-float-2 5.6s ease-in-out infinite 0.6s;
  }

  /* 5. Kiri Bawah Luar - GEDE BANGET (Statement Card) */
  .floating-card--5 {
    display: block;
    width: 130px;
    height: 94px;
    bottom: 68px;
    left: -14px;
    z-index: 4;
    transform: rotate(-7deg);
    animation: card-float-1 6s ease-in-out infinite 1s;
  }

  /* 6. Tengah Bawah - KECIL (Accent) */
  .floating-card--6 {
    display: block;
    width: 46px;
    height: 56px;
    bottom: 74px;
    left: 36%;
    z-index: 2;
    transform: rotate(-4deg);
    animation: card-float-2 5.2s ease-in-out infinite 0.5s;
  }

  /* 11. Tengah-Kanan Bawah - KECIL (Square Stamp) */
  .floating-card--11 {
    display: block;
    width: 50px;
    height: 50px;
    bottom: 138px;
    right: 18%;
    z-index: 1;
    transform: rotate(7deg);
    animation: card-float-1 5.4s ease-in-out infinite 0.7s;
  }

  /* 12. Kanan Bawah Luar - GEDE (Feature Card) */
  .floating-card--12 {
    display: block;
    width: 125px;
    height: 90px;
    bottom: 68px;
    right: -12px;
    z-index: 4;
    transform: rotate(7deg);
    animation: card-float-2 5.8s ease-in-out infinite 1.2s;
  }

  /* Sembunyikan kartu lainnya agar tidak crowded di mobile */
  .floating-card--3,
  .floating-card--9,
  .floating-card--10 {
    display: none;
  }
}
</style>
