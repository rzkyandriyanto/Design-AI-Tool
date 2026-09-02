<template>
  <section class="hiw" id="how-it-works" ref="sectionRef">
    <!-- Horizontal Scroll-Linked Watermark Track -->
    <div class="hiw__watermark-track" :style="{ transform: `translate3d(${watermarkX}px, 0, 0)` }">
      <span class="hiw__watermark-text">
        HOW IT WORKS ✦ HOW IT WORKS ✦ HOW IT WORKS ✦ HOW IT WORKS
      </span>
    </div>

    <div class="hiw__container">
      <!-- Left Column: Title, Subtitle, and Clean Stepper List -->
      <div class="hiw__left">
        <h2 class="hiw__title">
          Design analysis<br/>
          that doesn't<br/>
          <span class="hiw__title-accent">overwhelm you.</span>
        </h2>

        <p class="hiw__sub">
          Real design breakdowns from interfaces you actually love. Study the creative intent, optical hierarchy, and typography without the fluff.
        </p>

        <div class="hiw__punchline">
          No guesswork. No bloated fluff. Just pure design DNA.
        </div>

        <!-- Minimalist Stepper Pills (01, 02, 03) -->
        <div class="hiw__stepper-list">
          <div
            v-for="(st, idx) in steps"
            :key="idx"
            class="hiw-step-item"
            :class="{ 'hiw-step-item--active': currentStepIndex === idx }"
            @click="userSelectStep(idx)"
          >
            <span class="hiw-step-item__num">0{{ idx + 1 }}</span>
            <span class="hiw-step-item__text">{{ st.title }}</span>
            <button
              v-if="currentStepIndex === idx"
              class="hiw-step-item__pause-btn"
              @click.stop="togglePlay"
              :title="isPlaying ? 'Pause Auto-loop' : 'Resume Auto-loop'"
              aria-label="Toggle loop"
            >
              <span v-if="isPlaying">❚❚</span>
              <span v-else>▶</span>
            </button>
          </div>
        </div>

        <!-- CTA Button -->
        <div class="hiw__cta-wrap">
          <a href="#home" class="hiw-pill-btn">
            <span>START FREE ANALYSIS</span>
            <span class="hiw-pill-btn__arrow">→</span>
          </a>
        </div>
      </div>

      <!-- Right Column: Minimalist White Card (Matching Reference Style) -->
      <div
        class="hiw__right"
        @mouseenter="isHovered = true"
        @mouseleave="isHovered = false"
      >
        <!-- Top Status Bar Above White Card -->
        <div class="hiw__top-tag">
          <span class="hiw__top-tag-num">0{{ currentStepIndex + 1 }}</span>
          <span class="hiw__top-tag-dot">·</span>
          <span class="hiw__top-tag-label">{{ steps[currentStepIndex].tagline }}</span>
          <span class="hiw__top-tag-cursor"></span>
        </div>

        <!-- Crisp White Minimalist Card Container with Accurate Dynamic Pointer Target -->
        <div class="minimal-card" ref="cardRef">
          <!-- Dynamically Positioned Pointer / Cursor Guide -->
          <div
            v-show="currentStepIndex !== 0 || isAnalyzePhase"
            class="card-pointer"
            :style="{
              transform: `translate3d(${pointerPos.x}px, ${pointerPos.y}px, 0)`,
              opacity: pointerPos.opacity
            }"
            :class="{ 'is-target-clicking': isPointerClicking }"
          >
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" class="pointer-svg">
              <path d="M4 3L11 20L13.5 13.5L20 11L4 3Z" fill="#FBBC05" stroke="#0A0A0A" stroke-width="1.8" stroke-linejoin="round"/>
            </svg>
            <div class="pointer-ripple" :class="{ 'is-active': isPointerClicking }"></div>
          </div>

          <!-- ================= STEP 1: DRAG & DROP PHOTO SIMULATION ================= -->
          <div v-show="currentStepIndex === 0" class="step-pane step-pane--1">
            <p class="minimal-card__intro">
              My new portfolio breakdown is ready. Drop any web UI, dashboard screenshot, or mobile capture. Our AI engine parses the optical hierarchy, spacing system, and design intent in seconds.
            </p>

            <!-- Dropzone Container -->
            <div class="minimal-input-group">
              <label class="minimal-input-label">DESIGN SOURCE</label>
              
              <div
                class="minimal-dropzone"
                :class="{
                  'minimal-dropzone--highlight': uploadPhase === 'dragging',
                  'minimal-dropzone--uploaded': uploadPhase === 'uploaded'
                }"
                ref="dropzoneRef"
              >
                <!-- Initial Empty Dropzone State -->
                <div v-if="uploadPhase !== 'uploaded'" class="dropzone-empty-view">
                  <span class="dropzone-icon">📥</span>
                  <div class="dropzone-text-wrap">
                    <span class="dropzone-title">Drag & drop UI capture or screenshot here</span>
                    <span class="dropzone-meta">Supports PNG, JPG, WebP up to 20MB</span>
                  </div>
                </div>

                <!-- Uploaded Success File State -->
                <div v-else class="dropzone-filled-view">
                  <div class="minimal-input-content">
                    <span class="minimal-file-icon">🖼️</span>
                    <span class="minimal-input-text">design-capture-01.png</span>
                    <span class="minimal-input-meta">1920 × 1080 • 2.4 MB</span>
                  </div>
                  <div class="minimal-text-cursor"></div>
                </div>
              </div>
            </div>

            <!-- Preview Card Area: ONLY APPEARS ONCE PHOTO IS DROPPED -->
            <transition name="preview-slide">
              <div v-if="uploadPhase === 'uploaded'" class="minimal-preview-row preview-row--ready">
                <img :src="samplePhoto" alt="Design UI Preview" class="minimal-thumb" />
                <div class="minimal-preview-info">
                  <span class="preview-tag">✓ FILE UPLOADED & READY</span>
                  <span class="preview-name">Raw Design Screenshot (1920 × 1080)</span>
                  <span class="preview-sub">Click "Analyze" to begin AI structural extraction</span>
                </div>
              </div>
            </transition>

            <!-- Placeholder Spacer when not uploaded yet to maintain balanced layout -->
            <div v-if="uploadPhase !== 'uploaded'" class="upload-placeholder-zone">
              <div class="placeholder-dots-grid">
                <span></span><span></span><span></span><span></span>
              </div>
              <span class="placeholder-hint">Ready to scan visual structure once image is dropped</span>
            </div>

            <!-- Floating Dragged Photo Chip with Hand Icon -->
            <div
              v-if="uploadPhase !== 'uploaded'"
              class="drag-item-hand"
              :class="`drag-item-hand--stage-${dragStage}`"
            >
              <!-- The Floating Image Chip being dragged -->
              <div class="drag-photo-chip">
                <img :src="samplePhoto" alt="Dragged Thumbnail" class="drag-thumb-img" />
                <div class="drag-chip-info">
                  <span class="drag-chip-name">design-capture-01.png</span>
                  <span class="drag-chip-size">2.4 MB</span>
                </div>
              </div>

              <!-- Animated Hand Pointer Icon -->
              <div class="hand-icon-wrapper" :class="{ 'is-grabbing': dragStage >= 1 }">
                <!-- SVG Hand Icon (Open Hand -> Grabbing Hand) -->
                <svg v-if="dragStage === 0" width="28" height="28" viewBox="0 0 24 24" fill="#FBBC05" stroke="#0A0A0A" stroke-width="1.6" class="hand-svg">
                  <!-- Open Palm Hand -->
                  <path d="M18 11V6a2 2 0 0 0-4 0v4M14 6a2 2 0 0 0-4 0v4M10 7a2 2 0 0 0-4 0v7a6 6 0 0 0 12 0v-4a2 2 0 0 0-4 0"/>
                </svg>
                <svg v-else width="28" height="28" viewBox="0 0 24 24" fill="#FBBC05" stroke="#0A0A0A" stroke-width="1.8" class="hand-svg hand-svg--grab">
                  <!-- Grabbing Fist Hand -->
                  <path d="M18 11V8a2 2 0 0 0-4 0M14 8a2 2 0 0 0-4 0M10 9a2 2 0 0 0-4 0v5a5 5 0 0 0 10 0v-3a2 2 0 0 0-4 0"/>
                </svg>
                <div v-if="dragStage === 2" class="drop-ripple-fx"></div>
              </div>
            </div>

            <!-- Minimalist Bottom Toolbar -->
            <div class="minimal-toolbar">
              <div class="minimal-toolbar__icons">
                <button class="tool-btn" title="Add Image">
                  <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <rect x="3" y="3" width="18" height="18" rx="3" ry="3"/>
                    <circle cx="8.5" cy="8.5" r="1.5"/>
                    <polyline points="21 15 16 10 5 21"/>
                  </svg>
                </button>
                <button class="tool-btn" title="Link URL">
                  <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71"/>
                    <path d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71"/>
                  </svg>
                </button>
                <button class="tool-btn" title="Figma Import">
                  <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M5 5.5A3.5 3.5 0 0 1 8.5 2H12v7H8.5A3.5 3.5 0 0 1 5 5.5z"/>
                    <path d="M12 2h3.5a3.5 3.5 0 1 1 0 7H12V2z"/>
                    <path d="M12 12.5a3.5 3.5 0 1 1 7 0 3.5 3.5 0 1 1-7 0z"/>
                    <path d="M5 19.5A3.5 3.5 0 0 1 8.5 16H12v3.5a3.5 3.5 0 1 1-7 0z"/>
                    <path d="M5 12.5A3.5 3.5 0 0 1 8.5 9H12v7H8.5A3.5 3.5 0 0 1 5 12.5z"/>
                  </svg>
                </button>
                <span class="tool-divider"></span>
                <button class="tool-btn" title="Inspect Layout">
                  <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"/>
                  </svg>
                </button>
              </div>

              <div class="minimal-toolbar__right">
                <button
                  ref="analyzeBtnRef"
                  class="minimal-post-btn"
                  :class="{
                    'minimal-post-btn--pressed': isAnalyzePressed,
                    'minimal-post-btn--glow': uploadPhase === 'uploaded'
                  }"
                  @click="goToStep(1)"
                >
                  ANALYZE
                </button>
              </div>
            </div>
          </div>

          <!-- ================= STEP 2: AI STRUCTURAL SCANNING ================= -->
          <div v-show="currentStepIndex === 1" class="step-pane step-pane--2">
            <p class="minimal-card__intro">
              AI Structural Scan in Progress. Mapping color contrast, typographic weights, and extracting conceptual aesthetics from the uploaded design.
            </p>

            <!-- Scanning Display Canvas with Consistent Image -->
            <div class="ai-scan-stage" ref="scanStageRef">
              <img :src="samplePhoto" alt="AI Scan Target" class="ai-scan-image" />
              
              <!-- Scanning Laser Beam Sweep -->
              <div class="ai-scan-laser">
                <div class="laser-line"></div>
                <div class="laser-gradient"></div>
              </div>

              <!-- AI Processing Pills -->
              <div class="ai-status-overlay">
                <div class="ai-live-badge">
                  <span class="pulse-dot"></span>
                  <span>AI EXTRACTION ENGINE</span>
                </div>
                <span class="ai-progress-text">{{ scanProgressText }}</span>
              </div>
            </div>

            <!-- Sequential AI Checklist with Real-Time Loading & Result Reveal -->
            <div class="scan-pill-grid">
              <!-- Pill 1: Typography -->
              <div
                class="scan-pill"
                :class="{
                  'scan-pill--done': scanStage >= 1,
                  'scan-pill--loading': scanStage === 0
                }"
              >
                <span v-if="scanStage >= 1" class="scan-pill__check">✓</span>
                <span v-else class="scan-pill__spinner"></span>
                <span class="scan-pill__label">Typography:</span>
                <strong v-if="scanStage >= 1" class="scan-pill__value">Universal Grotesk & Sans</strong>
                <span v-else class="scan-pill__pending">Scanning typeface...</span>
              </div>

              <!-- Pill 2: Concept -->
              <div
                class="scan-pill"
                :class="{
                  'scan-pill--done': scanStage >= 2,
                  'scan-pill--loading': scanStage === 1
                }"
              >
                <span v-if="scanStage >= 2" class="scan-pill__check">✓</span>
                <span v-else-if="scanStage === 1" class="scan-pill__spinner"></span>
                <span v-else class="scan-pill__dot"></span>
                <span class="scan-pill__label">Concept:</span>
                <strong v-if="scanStage >= 2" class="scan-pill__value">Bauhaus Modernism</strong>
                <span v-else-if="scanStage === 1" class="scan-pill__pending">Detecting style...</span>
                <span v-else class="scan-pill__waiting">Waiting...</span>
              </div>

              <!-- Pill 3: Palette -->
              <div
                class="scan-pill"
                :class="{
                  'scan-pill--done': scanStage >= 3,
                  'scan-pill--loading': scanStage === 2
                }"
              >
                <span v-if="scanStage >= 3" class="scan-pill__check">✓</span>
                <span v-else-if="scanStage === 2" class="scan-pill__spinner"></span>
                <span v-else class="scan-pill__dot"></span>
                <span class="scan-pill__label">Palette:</span>
                <strong v-if="scanStage >= 3" class="scan-pill__value">5 Primary Tones Ready</strong>
                <span v-else-if="scanStage === 2" class="scan-pill__pending">Sampling colors...</span>
                <span v-else class="scan-pill__waiting">Waiting...</span>
              </div>
            </div>

            <!-- Minimalist Bottom Toolbar -->
            <div class="minimal-toolbar">
              <div class="minimal-toolbar__icons">
                <button class="tool-btn" title="AI Scanning">
                  <span style="font-weight: 700; font-size: 11px;">AI</span>
                </button>
                <span class="ai-running-hint">Processing Bauhaus visual deconstruction...</span>
              </div>

              <div class="minimal-toolbar__right">
                <div class="minimal-extracting-btn">
                  <span class="extract-spinner"></span>
                  <span class="extract-text">EXTRACTING...</span>
                </div>
              </div>
            </div>
          </div>

          <!-- ================= STEP 3: VISUAL DNA EXTRACTION REPORT ================= -->
          <div v-show="currentStepIndex === 2" class="step-pane step-pane--3">
            <p class="minimal-card__intro">
              Extracted Visual DNA. Complete deconstruction covering Bauhaus aesthetics, typography pairing, and copyable color tokens.
            </p>

            <!-- 1. Color Palette with Interactive Green Checklist Feedback -->
            <div class="minimal-input-group">
              <div class="group-header-row">
                <label class="minimal-input-label">EXTRACTED BAUHAUS PALETTE</label>
                <!-- Copied Toast Banner -->
                <transition name="toast-fade">
                  <div v-if="copiedColor" class="copied-pill-toast">
                    <span class="toast-check-icon">✓</span>
                    <span>COPIED {{ copiedColor }}</span>
                  </div>
                </transition>
              </div>

              <div class="minimal-swatches">
                <div
                  v-for="(c, cIdx) in extractedColors"
                  :key="c.hex"
                  :ref="el => { if (cIdx === 0) swatch0Ref = el }"
                  class="minimal-swatch"
                  :class="{
                    'minimal-swatch--copied': copiedColor === c.hex
                  }"
                  @click="copyColor(c.hex)"
                >
                  <span
                    v-if="copiedColor === c.hex"
                    class="swatch-check-badge"
                  >
                    ✓
                  </span>
                  <span
                    v-else
                    class="swatch-bubble"
                    :style="{ background: c.hex }"
                  ></span>
                  
                  <span class="swatch-code">{{ c.hex }}</span>
                </div>
              </div>
            </div>

            <!-- 2. Typography & Conceptual Aesthetic Info Row -->
            <div class="minimal-preview-row">
              <img :src="samplePhoto" alt="Extracted Design Preview" class="minimal-thumb" />
              <div class="minimal-preview-info">
                <div class="concept-badge-row">
                  <span class="preview-tag preview-tag--green">CONCEPT: BAUHAUS MODERNISM</span>
                  <span class="preview-tag preview-tag--blue">CONTRAST 16.4:1 (AAA)</span>
                </div>
                <span class="preview-name">Bauhaus Universal Grotesk (52px) + Space Grotesk (14px)</span>
                <span class="preview-sub">Geometric Anatomy: Semicircle Archs • Asymmetric Grid • Clean Form</span>
              </div>
            </div>

            <!-- 3. Penjelasan Desain Konseptual Bauhaus -->
            <div class="concept-explanation-box">
              <div class="concept-explanation-header">
                <span class="concept-sparkle">✦</span>
                <span class="concept-header-title">CONCEPTUAL DESIGN INTENT</span>
              </div>
              <p class="concept-explanation-text">
                Adopting the <strong>Staatliches Bauhaus</strong> philosophy where <em>form follows function</em>. Seamlessly blending pure geometric shapes (terracotta semicircles, yellow circles, prussian blue arches) with dynamic asymmetric grid rhythm and bold sans-serif typography without superfluous decoration.
              </p>
            </div>

            <!-- Minimalist Bottom Toolbar -->
            <div class="minimal-toolbar">
              <div class="minimal-toolbar__icons">
                <span class="ai-running-hint">Design extraction complete</span>
              </div>

              <div class="minimal-toolbar__right">
                <button class="minimal-post-btn" @click="goToStep(0)">
                  SCAN AGAIN ⟳
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, nextTick } from 'vue'

const sectionRef = ref(null)
const watermarkX = ref(0)
const activeStep = ref(0)
const isPlaying = ref(true)
const isHovered = ref(false)

// DOM Refs for exact coordinate calculation
const cardRef = ref(null)
const dropzoneRef = ref(null)
const analyzeBtnRef = ref(null)
const scanStageRef = ref(null)
const swatch0Ref = ref(null)

// Pointer reactive coordinates
const pointerPos = ref({ x: 200, y: 120, opacity: 1 })

// Micro-interaction states
const uploadPhase = ref('idle') // 'idle', 'dragging', 'uploaded'
const dragStage = ref(0) // 0: approach hand, 1: grabbed & moving, 2: dropped
const isAnalyzePhase = ref(false)
const isPointerClicking = ref(false)
const isAnalyzePressed = ref(false)
const scanStage = ref(0)
const scanProgressPercent = ref(25)
const scanProgressText = ref('Analyzing Typography & Optical Weights...')
const copiedColor = ref(null)

// Single consistent design screenshot used across all 3 steps
const samplePhoto = '/Photo/2aa48744-db2c-40fe-9d66-e5c25c23c621.webp'

let animationFrameId = null
let isVisible = true
let observer = null
let stepTimer = null
let t1 = null
let t2 = null
let t3 = null
let t4 = null

const steps = [
  {
    title: 'Drop any UI capture or design screenshot',
    tagline: 'Upload & scan your design capture.'
  },
  {
    title: 'Instant AI structural & font hierarchy scan',
    tagline: 'AI maps typography, layout & contrast.'
  },
  {
    title: 'Inspect extracted color tokens & creative intent',
    tagline: 'Extract design tokens & inspect decisions.'
  }
]

const extractedColors = [
  { name: 'Terracotta Red-Orange', hex: '#E05A2B' },
  { name: 'Bauhaus Mustard', hex: '#E8A838' },
  { name: 'Prussian Navy', hex: '#1D3557' },
  { name: 'Vintage Linen Cream', hex: '#F4EDE2' },
  { name: 'Bauhaus Black', hex: '#121212' }
]

const currentStepIndex = computed(() => {
  if (activeStep.value === null || activeStep.value === undefined) return 0
  return Math.min(Math.max(activeStep.value, 0), steps.length - 1)
})

const clearAllTimers = () => {
  if (stepTimer) clearTimeout(stepTimer)
  if (t1) clearTimeout(t1)
  if (t2) clearTimeout(t2)
  if (t3) clearTimeout(t3)
  if (t4) clearTimeout(t4)
}

const movePointerTo = (targetEl, offsetX = 0, offsetY = 0) => {
  if (!targetEl || !cardRef.value) return
  const cardRect = cardRef.value.getBoundingClientRect()
  const elRect = targetEl.getBoundingClientRect()
  // Calculate exact center position of element relative to card top-left
  const x = Math.round(elRect.left - cardRect.left + elRect.width / 2 + offsetX)
  const y = Math.round(elRect.top - cardRect.top + elRect.height / 2 + offsetY)
  pointerPos.value = { x, y, opacity: 1 }
}

const userSelectStep = (idx) => {
  goToStep(idx)
}

const goToStep = (idx) => {
  clearAllTimers()
  activeStep.value = idx
  nextTick(() => {
    startStepChoreography(idx)
  })
}

const togglePlay = () => {
  isPlaying.value = !isPlaying.value
  if (isPlaying.value) {
    startStepChoreography(currentStepIndex.value)
  } else {
    clearAllTimers()
  }
}

const copyColor = (hex) => {
  copiedColor.value = hex
  isPointerClicking.value = true
  setTimeout(() => { isPointerClicking.value = false }, 350)
  setTimeout(() => {
    if (copiedColor.value === hex) copiedColor.value = null
  }, 2200)
}

// Choreographed Timeline per Step
const startStepChoreography = (idx) => {
  clearAllTimers()
  if (!isPlaying.value) return

  if (idx === 0) {
    // ================= STEP 1: HAND DRAG & DROP TO UPLOAD =================
    uploadPhase.value = 'idle'
    dragStage.value = 0
    isAnalyzePhase.value = false
    isAnalyzePressed.value = false
    isPointerClicking.value = false
    copiedColor.value = null

    // 1. At 0.5s: Hand grabs the photo chip and starts dragging towards dropzone
    t1 = setTimeout(() => {
      uploadPhase.value = 'dragging'
      dragStage.value = 1
    }, 500)

    // 2. At 1.8s: Hand drops the photo chip directly inside the dropzone
    t2 = setTimeout(() => {
      dragStage.value = 2
      uploadPhase.value = 'uploaded'
    }, 1800)

    // 3. At 2.4s: Arrow cursor appears and moves smoothly to the ANALYZE button
    t3 = setTimeout(() => {
      isAnalyzePhase.value = true
      nextTick(() => {
        if (analyzeBtnRef.value) {
          movePointerTo(analyzeBtnRef.value, 0, 0)
        }
      })
    }, 2400)

    // 4. At 3.5s: Pointer clicks the ANALYZE button (button press + ripple effect)
    t4 = setTimeout(() => {
      isPointerClicking.value = true
      isAnalyzePressed.value = true
      setTimeout(() => {
        isPointerClicking.value = false
        isAnalyzePressed.value = false
      }, 350)
    }, 3500)

    // 5. At 4.2s: Automatically advance to Step 2
    stepTimer = setTimeout(() => {
      if (!isHovered.value && isVisible) {
        goToStep(1)
      }
    }, 4200)

  } else if (idx === 1) {
    // ================= STEP 2: AI SCANNING =================
    scanStage.value = 0
    scanProgressPercent.value = 20
    scanProgressText.value = 'Analyzing Typography & Optical Weights...'

    if (scanStageRef.value) {
      movePointerTo(scanStageRef.value, -60, -10)
    }

    // 1. At 1.1s: Typography extracted! Pill 1 turns green ✓
    t1 = setTimeout(() => {
      scanStage.value = 1
      scanProgressPercent.value = 55
      scanProgressText.value = 'Detecting Aesthetic Concept: Bauhaus Modernism...'
      if (scanStageRef.value) {
        movePointerTo(scanStageRef.value, 40, 10)
      }
    }, 1100)

    // 2. At 2.2s: Concept extracted! Pill 2 turns green ✓
    t2 = setTimeout(() => {
      scanStage.value = 2
      scanProgressPercent.value = 85
      scanProgressText.value = 'Extracting 5 Primary Color Swatches...'
      if (scanStageRef.value) {
        movePointerTo(scanStageRef.value, 80, -5)
      }
    }, 2200)

    // 3. At 3.2s: Palette extracted! Pill 3 turns green ✓
    t3 = setTimeout(() => {
      scanStage.value = 3
      scanProgressPercent.value = 100
      scanProgressText.value = 'Extraction Complete! Opening Breakdown Report...'
    }, 3200)

    // 4. At 4.2s: Automatically advance to Step 3
    stepTimer = setTimeout(() => {
      if (!isHovered.value && isVisible) {
        goToStep(2)
      }
    }, 4200)

  } else if (idx === 2) {
    // ================= STEP 3: PALETTE CLICK & COPIED =================
    copiedColor.value = null

    nextTick(() => {
      if (swatch0Ref.value) {
        movePointerTo(swatch0Ref.value, 0, 0)
      }
    })

    t1 = setTimeout(() => {
      copyColor(extractedColors[0].hex)
    }, 1300)

    stepTimer = setTimeout(() => {
      if (!isHovered.value && isVisible) {
        goToStep(0)
      }
    }, 4200)
  }
}

// Scroll parallax watermark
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
        if (isVisible) {
          updateWatermark()
          nextTick(() => {
            startStepChoreography(currentStepIndex.value)
          })
        } else {
          clearAllTimers()
        }
      })
    }, { rootMargin: '120px 0px 120px 0px' })

    observer.observe(sectionRef.value)
  }

  window.addEventListener('scroll', onScroll, { passive: true })
  window.addEventListener('resize', onScroll, { passive: true })
  updateWatermark()
  nextTick(() => {
    startStepChoreography(0)
  })
})

onUnmounted(() => {
  if (observer) observer.disconnect()
  if (animationFrameId) window.cancelAnimationFrame(animationFrameId)
  clearAllTimers()
  window.removeEventListener('scroll', onScroll)
  window.removeEventListener('resize', onScroll)
})
</script>

<style scoped>
.hiw {
  background: var(--color-purple);
  padding: 120px 32px 140px;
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
  gap: 60px;
  align-items: center;
  position: relative;
  z-index: 2;
}

/* Left Column */
.hiw__left {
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
  font-size: 15.5px;
  line-height: 1.65;
  color: rgba(255, 255, 255, 0.8);
  margin-bottom: 20px;
  max-width: 480px;
}

.hiw__punchline {
  font-family: var(--font-headline);
  font-size: 14.5px;
  font-weight: 700;
  color: #FFFFFF;
  margin-bottom: 28px;
  letter-spacing: -0.01em;
}

/* Stepper List */
.hiw__stepper-list {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-bottom: 34px;
  max-width: 490px;
}

.hiw-step-item {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 12px 18px;
  border-radius: 14px;
  cursor: pointer;
  background: transparent;
  border: 1px solid transparent;
  color: rgba(255, 255, 255, 0.65);
  transition: all 0.25s ease;
  user-select: none;
}

.hiw-step-item:hover {
  background: rgba(0, 0, 0, 0.15);
  color: #FFFFFF;
}

.hiw-step-item--active {
  background: rgba(0, 0, 0, 0.32);
  border-color: rgba(255, 255, 255, 0.15);
  color: #FFFFFF;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.2);
}

.hiw-step-item__num {
  font-family: var(--font-display);
  font-size: 13px;
  font-weight: 800;
  letter-spacing: 0.05em;
  color: var(--color-yellow);
}

.hiw-step-item__text {
  font-family: var(--font-headline);
  font-size: 14px;
  font-weight: 600;
  flex: 1;
  line-height: 1.35;
}

.hiw-step-item__pause-btn {
  background: rgba(255, 255, 255, 0.12);
  border: none;
  color: #FFFFFF;
  width: 26px;
  height: 26px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 10px;
  cursor: pointer;
  transition: background 0.2s ease;
}

.hiw-step-item__pause-btn:hover {
  background: rgba(255, 255, 255, 0.25);
}

/* CTA Button */
.hiw__cta-wrap {
  display: flex;
}

.hiw-pill-btn {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  background: var(--color-yellow);
  color: #0A0A0A;
  font-family: var(--font-display);
  font-size: 13px;
  font-weight: 800;
  letter-spacing: 0.04em;
  padding: 16px 28px;
  border-radius: 100px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.25);
  transition: transform 0.25s ease, box-shadow 0.25s ease, background-color 0.25s ease;
}

.hiw-pill-btn:hover {
  transform: translateY(-3px);
  box-shadow: 0 14px 32px rgba(0, 0, 0, 0.35);
  background: #FFFFFF;
}

.hiw-pill-btn__arrow {
  font-size: 16px;
  transition: transform 0.2s ease;
}

.hiw-pill-btn:hover .hiw-pill-btn__arrow {
  transform: translateX(4px);
}

/* =========================================================================
   RIGHT COLUMN: MINIMALIST WHITE CARD
   ========================================================================= */
.hiw__right {
  display: flex;
  flex-direction: column;
  position: relative;
  width: 100%;
}

/* Top Tag line above card */
.hiw__top-tag {
  display: flex;
  align-items: center;
  gap: 8px;
  align-self: flex-start;
  margin-bottom: 12px;
  font-family: var(--font-display);
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 0.04em;
  color: rgba(255, 255, 255, 0.85);
}

.hiw__top-tag-num {
  color: #FFFFFF;
  font-weight: 800;
}

.hiw__top-tag-dot {
  opacity: 0.5;
}

.hiw__top-tag-label {
  color: rgba(255, 255, 255, 0.95);
}

.hiw__top-tag-cursor {
  display: inline-block;
  width: 8px;
  height: 14px;
  background: var(--color-yellow);
  animation: cursorBlink 1s infinite step-start;
}

@keyframes cursorBlink {
  50% { opacity: 0; }
}

/* Pure White Card */
.minimal-card {
  background: #FFFFFF;
  border-radius: 28px;
  padding: 32px 32px 28px;
  color: #0A0A0A;
  box-shadow:
    0 30px 70px rgba(0, 0, 0, 0.35),
    0 10px 20px rgba(0, 0, 0, 0.18);
  position: relative;
  text-align: left;
  min-height: 410px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  overflow: hidden;
}

/* =========================================================================
   DYNAMIC ACCURATE POINTER CURSOR GUIDANCE
   ========================================================================= */
.card-pointer {
  position: absolute;
  top: 0;
  left: 0;
  z-index: 40;
  pointer-events: none;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-top: -3px;
  margin-left: -3px;
  transition: transform 0.85s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.3s ease;
  will-change: transform;
}

.pointer-svg {
  filter: drop-shadow(0 3px 6px rgba(0, 0, 0, 0.35));
  transition: transform 0.15s ease;
}

.card-pointer.is-target-clicking .pointer-svg {
  transform: scale(0.8);
}

.pointer-ripple {
  position: absolute;
  top: 0;
  left: 0;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  border: 2.5px solid var(--color-yellow);
  opacity: 0;
  transform: scale(0.5);
  pointer-events: none;
}

.pointer-ripple.is-active {
  animation: pointerRippleAnim 0.45s ease-out;
}

@keyframes pointerRippleAnim {
  0% { opacity: 1; transform: scale(0.5); }
  100% { opacity: 0; transform: scale(2.6); }
}

.step-pane {
  display: flex;
  flex-direction: column;
  height: 100%;
  animation: fadeSlide 0.35s ease-out;
}

@keyframes fadeSlide {
  from { opacity: 0; transform: translateY(6px); }
  to { opacity: 1; transform: translateY(0); }
}

.minimal-card__intro {
  font-family: var(--font-headline);
  font-size: 14px;
  line-height: 1.55;
  color: #262626;
  margin-bottom: 16px;
  font-weight: 450;
}

/* =========================================================================
   STEP 1: DRAG & DROP PHOTO ANIMATION WITH HAND ICON
   ========================================================================= */
.minimal-dropzone {
  width: 100%;
  min-height: 54px;
  border: 1.5px dashed #D4D4D8;
  border-radius: 14px;
  background: #FAFAFA;
  display: flex;
  align-items: center;
  padding: 8px 16px;
  transition: all 0.35s ease;
  position: relative;
}

.minimal-dropzone--highlight {
  border-color: var(--color-yellow);
  background: #FFFBEB;
  box-shadow: 0 0 20px rgba(251, 188, 5, 0.25);
  transform: scale(1.01);
}

.minimal-dropzone--uploaded {
  border-style: solid;
  border-color: #E5E5E5;
  background: #FAFAFA;
}

.dropzone-empty-view {
  display: flex;
  align-items: center;
  gap: 10px;
}

.dropzone-icon {
  font-size: 16px;
}

.dropzone-text-wrap {
  display: flex;
  flex-direction: column;
  text-align: left;
}

.dropzone-title {
  font-family: var(--font-headline);
  font-size: 12.5px;
  font-weight: 600;
  color: #525252;
}

.dropzone-meta {
  font-size: 10.5px;
  color: #A3A3A3;
}

.dropzone-filled-view {
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 100%;
}

/* Placeholder Zone before file is uploaded */
.upload-placeholder-zone {
  display: flex;
  align-items: center;
  gap: 12px;
  background: #FAFAFA;
  border: 1px dashed #E5E5E5;
  border-radius: 14px;
  padding: 14px 18px;
  margin-bottom: 18px;
}

.placeholder-dots-grid {
  display: grid;
  grid-template-columns: repeat(2, 6px);
  gap: 4px;
}

.placeholder-dots-grid span {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #D4D4D8;
}

.placeholder-hint {
  font-family: var(--font-headline);
  font-size: 12px;
  color: #8C8C8C;
}

/* Floating Drag Item with Hand Cursor */
.drag-item-hand {
  position: absolute;
  z-index: 35;
  pointer-events: none;
  display: flex;
  align-items: center;
  gap: 6px;
  transition: all 1.2s cubic-bezier(0.25, 1, 0.35, 1);
}

/* Stage 0: Initial position below */
.drag-item-hand--stage-0 {
  top: 240px;
  left: 30px;
  transform: scale(0.95);
}

/* Stage 1: Dragging smoothly directly to the dropzone */
.drag-item-hand--stage-1 {
  top: 112px;
  left: 120px;
  transform: scale(1.04) rotate(-2deg);
}

/* Stage 2: Dropped inside dropzone */
.drag-item-hand--stage-2 {
  top: 112px;
  left: 120px;
  opacity: 0;
  transform: scale(0.9);
}

.drag-photo-chip {
  display: flex;
  align-items: center;
  gap: 8px;
  background: #0A0A0A;
  color: #FFFFFF;
  padding: 6px 12px;
  border-radius: 12px;
  border: 1.5px solid var(--color-yellow);
  box-shadow: 0 12px 28px rgba(0, 0, 0, 0.35);
}

.drag-thumb-img {
  width: 28px;
  height: 28px;
  border-radius: 6px;
  object-fit: cover;
}

.drag-chip-info {
  display: flex;
  flex-direction: column;
  text-align: left;
}

.drag-chip-name {
  font-family: var(--font-display);
  font-size: 11px;
  font-weight: 700;
  color: #FFFFFF;
}

.drag-chip-size {
  font-size: 9.5px;
  color: #A3A3A3;
}

.hand-icon-wrapper {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  filter: drop-shadow(0 4px 8px rgba(0, 0, 0, 0.4));
  transition: transform 0.2s ease;
}

.hand-svg--grab {
  transform: scale(0.92) rotate(-5deg);
}

.drop-ripple-fx {
  position: absolute;
  width: 32px;
  height: 32px;
  border-radius: 50%;
  border: 2px solid #22C55E;
  animation: dropRipple 0.5s ease-out;
}

@keyframes dropRipple {
  0% { opacity: 1; transform: scale(0.5); }
  100% { opacity: 0; transform: scale(2.2); }
}

.minimal-input-group {
  margin-bottom: 16px;
}

.group-header-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 8px;
}

.minimal-input-label {
  display: block;
  font-family: var(--font-display);
  font-size: 10.5px;
  font-weight: 800;
  letter-spacing: 0.08em;
  color: #8C8C8C;
  text-transform: uppercase;
  margin-bottom: 6px;
}

.minimal-input-content {
  display: flex;
  align-items: center;
  gap: 10px;
  flex: 1;
}

.minimal-file-icon {
  font-size: 14px;
}

.minimal-input-text {
  font-family: var(--font-headline);
  font-size: 13.5px;
  font-weight: 600;
  color: #0A0A0A;
}

.minimal-input-meta {
  font-size: 11px;
  color: #8C8C8C;
  margin-left: 6px;
}

.minimal-text-cursor {
  width: 2px;
  height: 16px;
  background: #0A0A0A;
  animation: cursorBlink 1s infinite step-start;
}

/* Preview Row (Slides in only after drop) */
.minimal-preview-row {
  display: flex;
  align-items: center;
  gap: 14px;
  background: #F5F5F7;
  border-radius: 14px;
  padding: 10px 14px;
  margin-bottom: 18px;
}

.preview-slide-enter-active {
  transition: all 0.4s cubic-bezier(0.2, 0.8, 0.2, 1);
}
.preview-slide-enter-from {
  opacity: 0;
  transform: translateY(-8px) scale(0.96);
}

.minimal-thumb {
  width: 48px;
  height: 48px;
  border-radius: 10px;
  object-fit: cover;
  border: 1px solid rgba(0, 0, 0, 0.08);
}

.minimal-preview-info {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.concept-badge-row {
  display: flex;
  align-items: center;
  gap: 6px;
}

.preview-tag {
  font-family: var(--font-display);
  font-size: 9.5px;
  font-weight: 800;
  letter-spacing: 0.06em;
  color: #22C55E;
}

.preview-tag--blue {
  color: #0284C7;
}

.preview-tag--green {
  color: #16A34A;
}

.preview-name {
  font-family: var(--font-headline);
  font-size: 13.5px;
  font-weight: 700;
  color: #0A0A0A;
}

.preview-sub {
  font-size: 11px;
  color: #737373;
}

/* =========================================================================
   CONCEPTUAL DESIGN INTENT EXPLANATION BOX
   ========================================================================= */
.concept-explanation-box {
  background: #F8F9FA;
  border-left: 3px solid var(--color-yellow);
  border-radius: 0 12px 12px 0;
  padding: 10px 14px;
  margin-bottom: 16px;
  text-align: left;
  border-top: 1px solid #F0F0F0;
  border-right: 1px solid #F0F0F0;
  border-bottom: 1px solid #F0F0F0;
}

.concept-explanation-header {
  display: flex;
  align-items: center;
  gap: 6px;
  margin-bottom: 4px;
}

.concept-sparkle {
  color: #D97706;
  font-size: 11px;
}

.concept-header-title {
  font-family: var(--font-display);
  font-size: 10px;
  font-weight: 800;
  letter-spacing: 0.06em;
  color: #525252;
  text-transform: uppercase;
}

.concept-explanation-text {
  font-family: var(--font-montserrat);
  font-size: 12px;
  line-height: 1.55;
  color: #383838;
  margin: 0;
}

.concept-explanation-text strong {
  color: #0A0A0A;
  font-weight: 700;
}

/* =========================================================================
   STEP 2: SCANNING STAGE STYLES
   ========================================================================= */
.ai-scan-stage {
  position: relative;
  width: 100%;
  height: 130px;
  border-radius: 14px;
  overflow: hidden;
  margin-bottom: 12px;
  border: 1.5px solid #E5E5E5;
  background: #0A0A0A;
}

.ai-scan-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  opacity: 0.75;
}

.ai-scan-laser {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  animation: laserScanDown 2.2s infinite ease-in-out;
}

.laser-line {
  width: 100%;
  height: 2px;
  background: #38BDF8;
  box-shadow: 0 0 12px #38BDF8;
}

.laser-gradient {
  width: 100%;
  height: 40px;
  background: linear-gradient(180deg, rgba(56, 189, 248, 0.25) 0%, transparent 100%);
}

@keyframes laserScanDown {
  0% { transform: translateY(0); }
  100% { transform: translateY(110px); }
}

.ai-status-overlay {
  position: absolute;
  bottom: 10px;
  left: 12px;
  display: flex;
  align-items: center;
  gap: 10px;
}

.ai-live-badge {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  background: rgba(0, 0, 0, 0.85);
  border: 1px solid rgba(56, 189, 248, 0.5);
  color: #38BDF8;
  font-family: var(--font-display);
  font-size: 9.5px;
  font-weight: 800;
  padding: 3px 8px;
  border-radius: 6px;
}

.ai-progress-text {
  font-family: var(--font-montserrat);
  font-size: 11px;
  font-weight: 600;
  color: #FFFFFF;
  text-shadow: 0 2px 6px rgba(0, 0, 0, 0.8);
}

.pulse-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #38BDF8;
  box-shadow: 0 0 8px #38BDF8;
  animation: pulse 1.4s infinite;
}

.ai-running-hint {
  font-size: 11px;
  color: #737373;
}

/* Scan Pill Grid */
.scan-pill-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 8px;
  margin-bottom: 16px;
}

.scan-pill {
  display: flex;
  align-items: center;
  gap: 6px;
  background: #F5F5F7;
  padding: 8px 10px;
  border-radius: 10px;
  font-size: 11px;
  color: #525252;
  border: 1px solid transparent;
  transition: all 0.3s ease;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.scan-pill strong {
  font-weight: 700;
  color: #0A0A0A;
}

/* Loading state for active scan pill */
.scan-pill--loading {
  background: #FEF3C7;
  border-color: #FDE68A;
  color: #92400E;
}

.scan-pill--loading .scan-pill__label {
  color: #78350F;
  font-weight: 700;
}

.scan-pill__spinner {
  width: 9px;
  height: 9px;
  border: 1.5px solid rgba(146, 64, 14, 0.25);
  border-top-color: #B45309;
  border-radius: 50%;
  animation: spin 0.65s linear infinite;
  flex-shrink: 0;
}

.scan-pill__pending {
  font-size: 10.5px;
  color: #B45309;
  font-style: italic;
}

.scan-pill__waiting {
  font-size: 10.5px;
  color: #A3A3A3;
}

/* Completed Done State: Green with checkmark */
.scan-pill--done {
  background: #DCFCE7;
  border-color: #86EFAC;
  color: #15803D;
  box-shadow: 0 2px 8px rgba(34, 197, 94, 0.15);
}

.scan-pill--done strong {
  color: #166534;
}

.scan-pill__check {
  font-size: 11px;
  font-weight: 900;
  color: #16A34A;
  flex-shrink: 0;
}

.scan-pill__dot {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: #D4D4D8;
  flex-shrink: 0;
}

/* =========================================================================
   STEP 3: SWATCHES & GREEN CHECKMARK FEEDBACK
   ========================================================================= */
.minimal-swatches {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}

.minimal-swatch {
  display: flex;
  align-items: center;
  gap: 8px;
  background: #F5F5F7;
  border: 1.5px solid #E5E5E5;
  padding: 6px 12px;
  border-radius: 20px;
  cursor: pointer;
  transition: all 0.25s cubic-bezier(0.2, 0.8, 0.2, 1);
}

.minimal-swatch:hover {
  transform: translateY(-2px);
  border-color: #0A0A0A;
}

/* Green Checklist State when copied */
.minimal-swatch--copied {
  background: #DCFCE7 !important;
  border-color: #22C55E !important;
  box-shadow: 0 4px 14px rgba(34, 197, 94, 0.25);
  transform: scale(1.05);
}

.minimal-swatch--copied .swatch-code {
  color: #15803D !important;
  font-weight: 800;
}

.swatch-bubble {
  width: 14px;
  height: 14px;
  border-radius: 50%;
  border: 1px solid rgba(0, 0, 0, 0.15);
}

.swatch-check-badge {
  width: 15px;
  height: 15px;
  border-radius: 50%;
  background: #22C55E;
  color: #FFFFFF;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 10px;
  font-weight: 900;
}

.swatch-code {
  font-family: var(--font-display);
  font-size: 11.5px;
  font-weight: 700;
  color: #0A0A0A;
}

/* Copied Toast Banner */
.copied-pill-toast {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  background: #15803D;
  color: #FFFFFF;
  font-family: var(--font-display);
  font-size: 10.5px;
  font-weight: 800;
  letter-spacing: 0.04em;
  padding: 3px 9px;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(21, 128, 61, 0.3);
}

.toast-check-icon {
  font-size: 11px;
  font-weight: 900;
}

.toast-fade-enter-active,
.toast-fade-leave-active {
  transition: all 0.25s ease;
}

.toast-fade-enter-from,
.toast-fade-leave-to {
  opacity: 0;
  transform: translateY(-4px);
}

/* Minimalist Bottom Toolbar */
.minimal-toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-top: 14px;
  border-top: 1px solid #EEEEEE;
  margin-top: auto;
}

.minimal-toolbar__icons {
  display: flex;
  align-items: center;
  gap: 12px;
}

.tool-btn {
  background: transparent;
  border: none;
  color: #737373;
  cursor: pointer;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  position: relative;
  padding: 4px;
  transition: color 0.2s ease;
}

.tool-btn:hover {
  color: #0A0A0A;
}

.tool-divider {
  width: 1px;
  height: 18px;
  background: #E5E5E5;
  margin: 0 4px;
}

.minimal-toolbar__right {
  display: flex;
  align-items: center;
  gap: 12px;
}

.minimal-char-count {
  font-family: var(--font-display);
  font-size: 11px;
  font-weight: 700;
  color: #A3A3A3;
}

.minimal-post-btn {
  background: #0A0A0A;
  color: #FFFFFF;
  font-family: var(--font-display);
  font-size: 11.5px;
  font-weight: 800;
  letter-spacing: 0.05em;
  padding: 9px 20px;
  border-radius: 100px;
  cursor: pointer;
  transition: all 0.2s ease;
}

.minimal-post-btn:hover {
  background: #262626;
  transform: scale(1.03);
}

.minimal-post-btn--pressed {
  transform: scale(0.92) !important;
  background: #333333 !important;
}

.minimal-post-btn--glow {
  box-shadow: 0 0 14px rgba(251, 188, 5, 0.35);
}

.minimal-extracting-btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  background: #0A0A0A;
  color: #FFFFFF;
  font-family: var(--font-display);
  font-size: 11px;
  font-weight: 800;
  letter-spacing: 0.05em;
  padding: 8px 16px;
  border-radius: 100px;
  box-shadow: 0 0 16px rgba(56, 189, 248, 0.25);
  border: 1px solid rgba(56, 189, 248, 0.4);
  user-select: none;
}

.extract-spinner {
  width: 12px;
  height: 12px;
  border: 2px solid rgba(255, 255, 255, 0.25);
  border-top-color: var(--color-yellow);
  border-radius: 50%;
  animation: spin 0.75s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

.extract-text {
  color: #FFFFFF;
  font-size: 10.5px;
}

/* =========================================================================
   RESPONSIVE STYLING
   ========================================================================= */
@media (max-width: 1024px) {
  .hiw__container {
    grid-template-columns: 1fr;
    gap: 48px;
  }
  .hiw__left {
    max-width: 100%;
  }
  .hiw__stepper-list {
    max-width: 100%;
  }
}

@media (max-width: 768px) {
  .hiw {
    padding: 80px 20px 100px;
  }
  .minimal-card {
    padding: 24px 20px;
    border-radius: 22px;
  }
  .scan-pill-grid {
    grid-template-columns: 1fr;
  }
  .card-pointer {
    display: none;
  }
  .drag-item-hand {
    display: none;
  }
}

@keyframes cursorBlink {
  50% { opacity: 0; }
}

@keyframes pulse {
  0%, 100% { transform: scale(1); opacity: 1; }
  50% { transform: scale(1.2); opacity: 0.7; }
}
</style>
