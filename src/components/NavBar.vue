<template>
  <nav class="navbar" :class="{ scrolled: isScrolled, hidden: isHidden, 'is-menu-open': mobileOpen }">
    <div class="navbar__inner">
      <a href="#" class="navbar__logo" id="nav-logo" aria-label="Logo Monsta" @click="mobileOpen = false">
        <img src="/LogoMonsta.png" alt="Logo Monsta" class="navbar__logo-img" />
      </a>

      <ul class="navbar__links">
        <li v-for="link in navLinks" :key="link.label">
          <a :href="link.href" class="navbar__link" :id="`nav-${link.label.toLowerCase().replace(/[\s\/]/g, '-')}`">
            <FlipText :text="link.label" />
          </a>
        </li>
      </ul>

      <div class="navbar__actions">
        <a href="#" class="navbar__login" id="nav-login">
          <FlipText text="Login" />
        </a>
        <InteractiveHoverButton
          href="#"
          id="nav-signup"
          variant="navbar"
          size="sm"
          text="Sign Up"
        />
      </div>

      <button 
        class="navbar__burger" 
        id="nav-burger" 
        @click="mobileOpen = !mobileOpen" 
        :aria-expanded="mobileOpen"
        :aria-label="mobileOpen ? 'Close navigation menu' : 'Open navigation menu'"
      >
        <span :class="{ open: mobileOpen }"></span>
        <span :class="{ open: mobileOpen }"></span>
        <span :class="{ open: mobileOpen }"></span>
      </button>
    </div>
  </nav>

  <!-- Fullscreen Mobile Overlay (Clip-Path & Scale Reveal) -->
  <Teleport to="body">
    <Transition name="overlay-reveal">
      <div v-if="mobileOpen" class="mobile-overlay" id="mobile-overlay" @click.self="mobileOpen = false">
        <div class="mobile-overlay__body">
          <!-- 2-Column Links Grid -->
          <div class="mobile-overlay__grid">
            <div class="mobile-overlay__col">
              <a href="#home" class="mobile-overlay__link" @click="mobileOpen = false">Home</a>
              <a href="#gallery" class="mobile-overlay__link" @click="mobileOpen = false">Gallery</a>
              <a href="#how-it-works" class="mobile-overlay__link" @click="mobileOpen = false">How It Works</a>
            </div>

            <div class="mobile-overlay__col">
              <a href="#features" class="mobile-overlay__link" @click="mobileOpen = false">Features</a>
              <a href="#blog" class="mobile-overlay__link" @click="mobileOpen = false">Articles</a>
              <a href="#cta" class="mobile-overlay__link" @click="mobileOpen = false">Pricing</a>
            </div>
          </div>

          <!-- Showcase / Vertical Marquee in Middle -->
          <div class="mobile-overlay__showcase">
            <div class="marquee-columns">
              <!-- Column 1: Moves UP -->
              <div class="marquee-col col-up">
                <div class="marquee-track">
                  <div v-for="(img, idx) in [...colA, ...colA]" :key="'a' + idx" class="masonry-card">
                    <img :src="img" alt="Design showcase" loading="lazy" />
                  </div>
                </div>
              </div>

              <!-- Column 2: Moves DOWN -->
              <div class="marquee-col col-down">
                <div class="marquee-track">
                  <div v-for="(img, idx) in [...colB, ...colB]" :key="'b' + idx" class="masonry-card">
                    <img :src="img" alt="Design showcase" loading="lazy" />
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Bottom Section: Tagline + Actions -->
          <div class="mobile-overlay__bottom-group">
            <p class="mobile-overlay__tagline">
              Understand any design in <span class="text-yellow">seconds.</span>
            </p>

            <!-- Bottom Action Buttons -->
            <div class="mobile-overlay__actions">
              <a href="#" class="mobile-overlay__btn-signup" @click="mobileOpen = false">
                <span>SIGN UP</span>
                <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round">
                  <line x1="5" y1="12" x2="19" y2="12"></line>
                  <polyline points="12 5 19 12 12 19"></polyline>
                </svg>
              </a>
              
              <a href="#" class="mobile-overlay__btn-login" @click="mobileOpen = false">
                LOGIN
              </a>
            </div>
          </div>
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<script setup>
import { ref, watch, onMounted, onUnmounted } from 'vue'
import InteractiveHoverButton from './InteractiveHoverButton.vue'
import FlipText from './FlipText.vue'

const isScrolled = ref(false)
const isHidden = ref(false)
const mobileOpen = ref(false)
let lastScrollY = 0
let ticking = false

const navLinks = [
  { label: 'Home', href: '#home' },
  { label: 'Gallery', href: '#gallery' },
  { label: 'How It Works', href: '#how-it-works' },
  { label: 'Blog/Resource', href: '#blog' },
]

const colA = [
  '/Photo/0095ecb2-9bb1-4dba-9cfb-80cd7993f008.webp',
  '/Photo/14607995-b138-49f2-894c-41c3e37bcab6.webp',
  '/Photo/2aa48744-db2c-40fe-9d66-e5c25c23c621.webp',
  '/Photo/357cc232-8bf8-497e-98fd-e8411f1c56fa.webp',
  '/Photo/5235aa4d-46de-457b-ae80-46cb705122d2.webp',
  '/Photo/5e983f02-c83e-4cce-8dc5-75c7f442bb02.webp',
  '/Photo/6ccb300d-0105-4a6b-8514-1ceee85f5a18.webp',
  '/Photo/787df4eb-6806-4022-bdaa-d2f6354ca67e.webp',
  '/Photo/7fe16c89-86c5-4bcd-a11b-9e62d8832130.webp',
  '/Photo/810ddd3a-b98d-4b73-a1b3-6482a68c14b5.webp',
  '/Photo/8e51798c-c426-4f25-a746-5fbb9de3326e.webp',
  '/Photo/96cffda5-8621-4127-a8d1-251a1c870323.webp',
  '/Photo/a5098023-f93c-4c93-a406-94dff1a11df4.webp',
  '/Photo/af56ef73-d617-460b-8b28-5f75854a3969.webp',
  '/Photo/b8768cf6-17db-4781-ada2-f88b792e3616.webp',
  '/Photo/cf84a96e-96cb-47d3-b086-c0dcbc6ef3b2.webp',
  '/Photo/dcc0f58e-c77a-48c3-bb6a-65f2a5cdba99.webp',
  '/Photo/e0edff9d-fd0f-4589-9324-169e079e410f.webp',
  '/Photo/e9e168a0-4102-4a95-95cc-a8d9d31c2399.webp',
  '/Photo/ea55230d-7c6b-4425-a872-5d5ed07b3290.webp'
]

const colB = [
  '/Photo/082ee026-351f-4189-a01d-1825d60e079e.webp',
  '/Photo/19601350-7056-4928-ad74-72cff7d687bd.webp',
  '/Photo/34f40a9d-3440-4c67-9719-991645127e24.webp',
  '/Photo/4c71abf0-c523-4f75-b15c-02e8ee230e70.webp',
  '/Photo/532c96f5-b0bf-4c92-bca9-2673dc303871.webp',
  '/Photo/65b6e3e8-225d-4a57-a775-923be9ab31a2.webp',
  '/Photo/7686c5ba-e630-4e74-aeef-1fc0dab5a0d3.webp',
  '/Photo/790b877c-2012-47f1-b402-79d240ba1668.webp',
  '/Photo/8010b980-cb03-434c-8f1f-f2fd6c6a0bef.webp',
  '/Photo/8d99e3b5-4d02-4449-8b73-bfe5df6247da.webp',
  '/Photo/93106965-22cd-4f5d-8fed-51575455df04.webp',
  '/Photo/9d77765c-e11e-459a-8f04-2a1c9e484fda.webp',
  '/Photo/aba5697e-5927-4347-81c6-048e828c7686.webp',
  '/Photo/b40733ba-0216-4242-920c-5b89f19db6ee.webp',
  '/Photo/ccec3f2c-94d0-4852-b1cd-94ab1d0ad876.webp',
  '/Photo/d0888426-109c-45d8-b81a-fd7c73ba491a.webp',
  '/Photo/e028aaf9-ea37-4834-ac83-36f34041bba2.webp',
  '/Photo/e37706b1-77af-4785-b802-2c75ef63aefa.webp',
  '/Photo/ea206fef-0e46-4cd1-9885-86ccfe0364f0.webp'
]

// Lock background scrolling when overlay is active
watch(mobileOpen, (isOpen) => {
  if (isOpen) {
    document.body.style.overflow = 'hidden'
  } else {
    document.body.style.overflow = ''
  }
})

const updateNavbar = () => {
  const currentScrollY = window.scrollY
  
  isScrolled.value = currentScrollY > 20

  if (currentScrollY < 60) {
    isHidden.value = false
    lastScrollY = currentScrollY
    ticking = false
    return
  }

  if (currentScrollY > lastScrollY && currentScrollY > 100) {
    if (!mobileOpen.value) {
      isHidden.value = true
    }
  } else if (currentScrollY < lastScrollY - 4) {
    isHidden.value = false
  }

  lastScrollY = currentScrollY
  ticking = false
}

const onScroll = () => {
  if (!ticking) {
    window.requestAnimationFrame(updateNavbar)
    ticking = true
  }
}

const handleKeydown = (e) => {
  if (e.key === 'Escape' && mobileOpen.value) {
    mobileOpen.value = false
  }
}

onMounted(() => {
  lastScrollY = window.scrollY
  window.addEventListener('scroll', onScroll, { passive: true })
  document.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  window.removeEventListener('scroll', onScroll)
  document.removeEventListener('keydown', handleKeydown)
  document.body.style.overflow = ''
})
</script>

<style scoped>
.navbar {
  position: fixed;
  top: 14px;
  left: 50%;
  transform: translate(-50%, 0);
  width: calc(100% - 32px);
  max-width: 1000px;
  z-index: 1000;
  transition: transform 0.38s cubic-bezier(0.16, 1, 0.3, 1), opacity 0.3s ease;
  will-change: transform, opacity;
}

.navbar.is-menu-open {
  z-index: 100000;
}

.navbar.hidden:not(.is-menu-open) {
  transform: translate(-50%, -130%);
  opacity: 0;
  pointer-events: none;
}

.navbar__inner {
  background: rgba(254, 254, 254, 0.92);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border-radius: 100px;
  border: 1.5px solid rgba(0,0,0,0.06);
  padding: 8px 8px 8px 22px;
  display: flex;
  align-items: center;
  gap: 6px;
  box-shadow:
    0 2px 8px rgba(0,0,0,0.04),
    0 8px 32px rgba(0,0,0,0.06);
  transition: background 0.3s cubic-bezier(0.16, 1, 0.3, 1), 
              border-color 0.3s ease, 
              box-shadow 0.3s ease;
}

/* Navbar turns vibrant yellow when mobile menu is open */
.navbar.is-menu-open .navbar__inner {
  background: var(--color-yellow);
  border-color: rgba(0, 0, 0, 0.12);
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.35);
  --nav-accent: var(--color-black);
}

.navbar.scrolled:not(.is-menu-open) .navbar__inner {
  box-shadow:
    0 4px 16px rgba(0,0,0,0.08),
    0 16px 56px rgba(0,0,0,0.1);
}

/* Logo */
.navbar__logo {
  display: flex;
  align-items: center;
  flex-shrink: 0;
  text-decoration: none;
  padding-right: 6px;
}

.navbar__logo-img {
  height: 32px;
  width: auto;
  object-fit: contain;
  display: block;
  transition: transform 0.25s cubic-bezier(0.16, 1, 0.3, 1);
}

.navbar__logo:hover .navbar__logo-img {
  transform: scale(1.06);
}

/* Links */
.navbar__links {
  display: flex;
  align-items: center;
  gap: 0;
  margin: 0 auto;
  list-style: none;
  padding: 0;
}

.navbar__link {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-size: 13.5px;
  font-weight: 600;
  color: #444;
  padding: 7px 14px;
  border-radius: 100px;
  transition: color var(--transition-fast);
  letter-spacing: 0.02em;
  text-transform: uppercase;
  font-family: var(--font-body);
  white-space: nowrap;
}

.navbar__link:hover {
  color: var(--color-black);
}

/* 3D Flip trigger for navbar link and login */
.navbar__link:hover :deep(.flip-char__front),
.navbar__login:hover :deep(.flip-char__front) {
  transform: translateY(-100%) rotateX(90deg);
  opacity: 0;
}

.navbar__link:hover :deep(.flip-char__back),
.navbar__login:hover :deep(.flip-char__back) {
  transform: translateY(0%) rotateX(0deg);
  opacity: 1;
}

/* Actions */
.navbar__actions {
  display: flex;
  align-items: center;
  gap: 4px;
  flex-shrink: 0;
}

.navbar__login {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-size: 13.5px;
  font-weight: 600;
  color: #444;
  padding: 8px 16px;
  border-radius: 100px;
  transition: color var(--transition-fast);
  text-transform: uppercase;
  letter-spacing: 0.02em;
}

.navbar__login:hover {
  color: var(--color-black);
}

/* Burger Button & Morphing Animation */
.navbar__burger {
  display: none;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 5px;
  background: none;
  padding: 8px;
  width: 38px;
  height: 38px;
  margin-left: auto;
  border-radius: 50%;
  transition: background-color 0.2s ease;
  position: relative;
  cursor: pointer;
}

.navbar__burger:hover {
  background-color: rgba(0, 0, 0, 0.05);
}

.navbar__burger span {
  display: block;
  width: 20px;
  height: 2px;
  background: var(--color-black);
  border-radius: 2px;
  transition: transform 0.35s cubic-bezier(0.16, 1, 0.3, 1), opacity 0.25s ease;
  transform-origin: center;
}

/* Morph to 'X' */
.navbar__burger span:nth-child(1).open {
  transform: translateY(7px) rotate(45deg);
}

.navbar__burger span:nth-child(2).open {
  opacity: 0;
  transform: scaleX(0);
}

.navbar__burger span:nth-child(3).open {
  transform: translateY(-7px) rotate(-45deg);
}

@media (max-width: 768px) {
  .navbar__links, .navbar__actions { display: none; }
  .navbar__burger { display: flex; }
}
</style>

<!-- Fullscreen Overlay Styles (Global / Unscoped for Teleport) -->
<style>
.mobile-overlay {
  position: fixed;
  inset: 0;
  width: 100vw;
  height: 100vh;
  height: 100dvh;
  max-height: 100dvh;
  background: #0A0A0A;
  color: #FFFFFF;
  z-index: 99999;
  display: flex;
  flex-direction: column;
  padding: calc(var(--nav-height) + 12px) 18px 18px;
  overflow: hidden;
  box-sizing: border-box;
}

/* Body */
.mobile-overlay__body {
  display: flex;
  flex-direction: column;
  flex: 1;
  min-height: 0;
  justify-content: space-between;
  overflow: hidden;
}

/* 2-Column Grid */
.mobile-overlay__grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 8px 20px;
  margin-bottom: 6px;
  flex-shrink: 0;
}

.mobile-overlay__col {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.mobile-overlay__link {
  font-family: var(--font-headline);
  font-size: 19px;
  font-weight: 800;
  color: #FFFFFF;
  letter-spacing: -0.02em;
  text-decoration: none;
  transition: color 0.2s ease, transform 0.2s ease;
  display: inline-block;
}

.mobile-overlay__link:active,
.mobile-overlay__link:hover {
  color: var(--color-yellow);
  transform: translateX(4px);
}

/* Showcase / Vertical Marquee in Middle */
.mobile-overlay__showcase {
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 100%;
  flex: 1;
  min-height: 0;
  margin: 4px 0;
  overflow: hidden;
}

/* Pinterest-Style 2-Column Vertical Marquee */
.marquee-columns {
  display: flex;
  gap: 10px;
  width: 100%;
  flex: 1;
  min-height: 0;
  overflow: hidden;
  position: relative;
  border-radius: 12px;
  -webkit-mask-image: linear-gradient(to bottom, transparent 0%, black 8%, black 72%, transparent 100%);
  mask-image: linear-gradient(to bottom, transparent 0%, black 8%, black 72%, transparent 100%);
}

.marquee-col {
  flex: 1;
  overflow: hidden;
  position: relative;
}

.marquee-track {
  display: flex;
  flex-direction: column;
  gap: 10px;
  width: 100%;
}

.masonry-card {
  width: 100%;
  height: 102px;
  border-radius: 10px;
  overflow: hidden;
  background: #141414;
  border: 1px solid rgba(255, 255, 255, 0.12);
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.45);
  flex-shrink: 0;
}

.masonry-card img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

/* Kolom 1 jalan ke ATAS */
.col-up .marquee-track {
  animation: masonryMoveUp 48s linear infinite;
}

/* Kolom 2 jalan ke BAWAH */
.col-down .marquee-track {
  animation: masonryMoveDown 48s linear infinite;
}

/* Pause on hover / touch */
.marquee-columns:hover .marquee-track,
.marquee-columns:active .marquee-track {
  animation-play-state: paused;
}

@keyframes masonryMoveUp {
  0% { transform: translateY(0); }
  100% { transform: translateY(-50%); }
}

@keyframes masonryMoveDown {
  0% { transform: translateY(-50%); }
  100% { transform: translateY(0); }
}

/* Bottom Group: Tagline + Actions */
.mobile-overlay__bottom-group {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
  width: 100%;
  flex-shrink: 0;
  padding-top: 6px;
}

.mobile-overlay__tagline {
  font-family: var(--font-headline);
  font-size: 14px;
  font-weight: 700;
  color: rgba(255, 255, 255, 0.9);
  text-align: center;
  margin: 0;
  letter-spacing: -0.01em;
}

.mobile-overlay__tagline .text-yellow {
  color: var(--color-yellow);
}

/* Bottom Actions */
.mobile-overlay__actions {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 16px;
  padding-top: 4px;
  padding-bottom: 2px;
  width: 100%;
  flex-shrink: 0;
}

.mobile-overlay__btn-signup {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  background: #FFFFFF;
  color: #0A0A0A;
  padding: 11px 24px;
  border-radius: 100px;
  font-size: 13px;
  font-weight: 800;
  letter-spacing: 0.05em;
  text-decoration: none;
  transition: transform 0.2s cubic-bezier(0.16, 1, 0.3, 1), background-color 0.2s ease;
  box-shadow: 0 4px 18px rgba(255, 255, 255, 0.15);
}

.mobile-overlay__btn-signup:active {
  transform: scale(0.96);
  background: var(--color-yellow);
}

.mobile-overlay__btn-login {
  color: #FFFFFF;
  font-size: 13px;
  font-weight: 800;
  letter-spacing: 0.06em;
  text-decoration: none;
  padding: 11px 16px;
  transition: opacity 0.2s ease;
}

.mobile-overlay__btn-login:active {
  opacity: 0.7;
}

/* =========================================================
   PREMIUM FULL-SCREEN MENU REVEAL (Clip-Path + Scale + Stagger)
   ========================================================= */

.overlay-reveal-enter-active {
  transition: 
    clip-path 0.52s cubic-bezier(0.16, 1, 0.3, 1), 
    transform 0.52s cubic-bezier(0.16, 1, 0.3, 1), 
    opacity 0.35s ease;
  will-change: clip-path, transform, opacity;
}

.overlay-reveal-leave-active {
  transition: 
    clip-path 0.38s cubic-bezier(0.4, 0, 0.2, 1), 
    transform 0.38s cubic-bezier(0.4, 0, 0.2, 1), 
    opacity 0.28s ease;
  will-change: clip-path, transform, opacity;
}

/* Membuka dari atas (area navbar) menyebar ke bawah */
.overlay-reveal-enter-from,
.overlay-reveal-leave-to {
  opacity: 0;
  transform: scale(0.96);
  clip-path: inset(0 0 100% 0 round 24px);
}

.overlay-reveal-enter-to,
.overlay-reveal-leave-from {
  opacity: 1;
  transform: scale(1);
  clip-path: inset(0 0 0% 0 round 0px);
}

/* Staggered Nav Links Entrance (Slide up & Fade) */
.overlay-reveal-enter-active .mobile-overlay__link {
  transition: transform 0.45s cubic-bezier(0.16, 1, 0.3, 1), opacity 0.35s ease;
}

.overlay-reveal-enter-from .mobile-overlay__link {
  transform: translateY(22px);
  opacity: 0;
}

/* Link Stagger Delays */
.overlay-reveal-enter-active .mobile-overlay__col:nth-child(1) a:nth-child(1) { transition-delay: 0.08s; }
.overlay-reveal-enter-active .mobile-overlay__col:nth-child(2) a:nth-child(1) { transition-delay: 0.11s; }
.overlay-reveal-enter-active .mobile-overlay__col:nth-child(1) a:nth-child(2) { transition-delay: 0.14s; }
.overlay-reveal-enter-active .mobile-overlay__col:nth-child(2) a:nth-child(2) { transition-delay: 0.17s; }
.overlay-reveal-enter-active .mobile-overlay__col:nth-child(1) a:nth-child(3) { transition-delay: 0.20s; }
.overlay-reveal-enter-active .mobile-overlay__col:nth-child(2) a:nth-child(3) { transition-delay: 0.23s; }

/* Showcase (Vertical Marquee) Smooth Zoom-in */
.overlay-reveal-enter-active .mobile-overlay__showcase {
  transition: transform 0.52s cubic-bezier(0.16, 1, 0.3, 1) 0.16s, opacity 0.45s ease 0.16s;
}

.overlay-reveal-enter-from .mobile-overlay__showcase {
  transform: scale(0.92) translateY(12px);
  opacity: 0;
}

/* Bottom Tagline & Action Buttons Slide-up */
.overlay-reveal-enter-active .mobile-overlay__bottom-group {
  transition: transform 0.48s cubic-bezier(0.16, 1, 0.3, 1) 0.24s, opacity 0.4s ease 0.24s;
}

.overlay-reveal-enter-from .mobile-overlay__bottom-group {
  transform: translateY(18px);
  opacity: 0;
}
</style>
