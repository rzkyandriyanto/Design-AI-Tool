<template>
  <section class="cta-section">
    <!-- FaultyTerminal Background from Vue Bits -->
    <FaultyTerminal
      :scale="1.5"
      :grid-mul="[2, 1]"
      :digit-size="1.2"
      :time-scale="1"
      :pause="false"
      :scanline-intensity="1"
      :glitch-amount="1"
      :flicker-amount="1"
      :noise-amp="1"
      :chromatic-aberration="0"
      :dither="0"
      :curvature="0.1"
      tint="#FBBC05"
      :mouse-react="true"
      :mouse-strength="0.5"
      :page-load-animation="false"
      :brightness="0.85"
      class="cta-section__terminal-bg"
    />

    <!-- Subtle vignette overlay so text is crisp -->
    <div class="cta-section__vignette"></div>

    <div class="cta-section__container">
      <h2 class="cta-section__title">
        Don't just look at great design.<br/>
        <span class="cta-section__title-bold">Understand it.</span>
      </h2>

      <p class="cta-section__sub">
        Join thousands of designers, developers, and students who use<br class="hide-mobile"/>
        DesignLens to sharpen their design eye. Free to start.
      </p>

      <InteractiveHoverButton
        href="#"
        id="cta-start"
        variant="yellow"
        size="lg"
        text="START ANALYZING"
      />

      <div class="cta-section__stats">
        <div v-for="stat in stats" :key="stat.label" class="cta-stat">
          <span class="cta-stat__num">{{ stat.num }}</span>
          <span class="cta-stat__label">{{ stat.label }}</span>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import FaultyTerminal from './FaultyTerminal.vue'
import InteractiveHoverButton from './InteractiveHoverButton.vue'

const stats = [
  { num: '2,400+', label: 'Designers' },
  { num: '18K+', label: 'Analyzed' },
  { num: '20+', label: 'Styles' },
  { num: '< 5s', label: 'Speed' },
]
</script>

<style scoped>
.cta-section {
  background: #0A0A0A;
  padding: 130px 24px;
  position: relative;
  overflow: hidden;
  text-align: center;
}

/* Faulty Terminal background */
.cta-section__terminal-bg {
  position: absolute;
  inset: 0;
  z-index: 1;
  pointer-events: none;
  opacity: 0.85;
}

/* Vignette overlay */
.cta-section__vignette {
  position: absolute;
  inset: 0;
  z-index: 2;
  pointer-events: none;
  background: radial-gradient(ellipse 70% 60% at 50% 50%, rgba(10,10,10,0.4) 0%, rgba(10,10,10,0.85) 100%);
}

.cta-section__container {
  position: relative;
  z-index: 3;
  max-width: 720px;
  margin: 0 auto;
}

.cta-section__title {
  font-family: var(--font-display);
  font-size: clamp(36px, 6vw, 56px);
  font-weight: 800;
  color: var(--color-white);
  line-height: 1.05;
  letter-spacing: -0.03em;
  margin-bottom: 24px;
}

.cta-section__title-bold {
  color: var(--color-yellow);
}

.cta-section__sub {
  font-size: 18px;
  color: rgba(255, 255, 255, 0.7);
  line-height: 1.6;
  margin-bottom: 36px;
}

.hide-mobile { display: inline; }

/* Stats */
.cta-section__stats {
  display: flex;
  justify-content: center;
  gap: 48px;
  padding-top: 40px;
  border-top: 1px solid rgba(255, 255, 255, 0.12);
  margin-top: 40px;
}

.cta-stat {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
}

.cta-stat__num {
  font-family: var(--font-display);
  font-size: 28px;
  font-weight: 800;
  color: var(--color-yellow);
  letter-spacing: -0.02em;
}

.cta-stat__label {
  font-size: 13px;
  color: rgba(255, 255, 255, 0.5);
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.06em;
}

@media (max-width: 640px) {
  .cta-section__stats { gap: 28px; flex-wrap: wrap; }
  .hide-mobile { display: none; }
}
</style>
