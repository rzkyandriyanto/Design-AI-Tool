<template>
  <nav class="navbar" :class="{ scrolled: isScrolled, hidden: isHidden }">
    <div class="navbar__inner">
      <a href="#" class="navbar__logo" id="nav-logo">
        <svg width="22" height="22" viewBox="0 0 22 22" fill="none">
          <rect width="22" height="22" rx="6" fill="currentColor"/>
          <path d="M5.5 11C5.5 8 8 5.5 11 5.5C14 5.5 16.5 8 16.5 11C16.5 14 14 16.5 11 16.5" stroke="var(--color-yellow)" stroke-width="2.5" stroke-linecap="round"/>
          <circle cx="11" cy="11" r="2.2" fill="var(--color-yellow)"/>
        </svg>
        <span>DesignLens</span>
      </a>

      <ul class="navbar__links">
        <li v-for="link in navLinks" :key="link.label">
          <a :href="link.href" class="navbar__link" :id="`nav-${link.label.toLowerCase().replace(/[\s\/]/g, '-')}`">
            {{ link.label }}
          </a>
        </li>
      </ul>

      <div class="navbar__actions">
        <a href="#" class="navbar__login" id="nav-login">Login</a>
        <InteractiveHoverButton
          href="#"
          id="nav-signup"
          variant="navbar"
          size="sm"
          text="Sign Up"
        />
      </div>

      <button class="navbar__burger" id="nav-burger" @click="mobileOpen = !mobileOpen" :aria-expanded="mobileOpen">
        <span :class="{ open: mobileOpen }"></span>
        <span :class="{ open: mobileOpen }"></span>
        <span :class="{ open: mobileOpen }"></span>
      </button>
    </div>

    <!-- Mobile -->
    <div class="navbar__mobile" :class="{ open: mobileOpen }">
      <ul>
        <li v-for="link in navLinks" :key="link.label">
          <a :href="link.href" @click="mobileOpen = false">{{ link.label }}</a>
        </li>
        <li><a href="#" @click="mobileOpen = false">Login</a></li>
      </ul>
      <InteractiveHoverButton
        href="#"
        variant="navbar"
        size="md"
        text="Sign Up"
        style="width: 100%; margin-top: 8px;"
      />
    </div>
  </nav>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import InteractiveHoverButton from './InteractiveHoverButton.vue'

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

const updateNavbar = () => {
  const currentScrollY = window.scrollY
  
  isScrolled.value = currentScrollY > 20

  // Near top of page -> always visible
  if (currentScrollY < 60) {
    isHidden.value = false
    lastScrollY = currentScrollY
    ticking = false
    return
  }

  // Scrolling down past threshold -> hide navbar
  if (currentScrollY > lastScrollY && currentScrollY > 100) {
    if (!mobileOpen.value) {
      isHidden.value = true
    }
  } 
  // Scrolling up -> reveal navbar
  else if (currentScrollY < lastScrollY - 4) {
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

onMounted(() => {
  lastScrollY = window.scrollY
  window.addEventListener('scroll', onScroll, { passive: true })
})

onUnmounted(() => {
  window.removeEventListener('scroll', onScroll)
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

.navbar.hidden {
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
  transition: box-shadow 0.4s ease;
}

.navbar.scrolled .navbar__inner {
  box-shadow:
    0 4px 16px rgba(0,0,0,0.08),
    0 16px 56px rgba(0,0,0,0.1);
}

/* Logo */
.navbar__logo {
  display: flex;
  align-items: center;
  gap: 8px;
  font-family: var(--font-display);
  font-size: 15px;
  font-weight: 800;
  color: var(--color-black);
  letter-spacing: -0.03em;
  flex-shrink: 0;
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
  font-size: 13.5px;
  font-weight: 600;
  color: #444;
  padding: 7px 14px;
  border-radius: 100px;
  transition: all var(--transition-fast);
  letter-spacing: 0.02em;
  text-transform: uppercase;
  font-family: var(--font-body);
  white-space: nowrap;
}

.navbar__link:hover {
  background: rgba(251, 188, 5, 0.2);
  color: var(--color-black);
}

/* Actions */
.navbar__actions {
  display: flex;
  align-items: center;
  gap: 4px;
  flex-shrink: 0;
}

.navbar__login {
  font-size: 13.5px;
  font-weight: 600;
  color: #444;
  padding: 8px 16px;
  border-radius: 100px;
  transition: all var(--transition-fast);
  text-transform: uppercase;
  letter-spacing: 0.02em;
}

.navbar__login:hover {
  color: var(--color-black);
}

.navbar__signup {
  display: inline-flex;
  align-items: center;
  background: var(--color-black);
  color: var(--color-white);
  font-size: 13.5px;
  font-weight: 700;
  padding: 10px 22px;
  border-radius: 100px;
  transition: all var(--transition-base);
  text-transform: uppercase;
  letter-spacing: 0.02em;
}

.navbar__signup:hover {
  background: #222;
  transform: translateY(-1px);
  box-shadow: 0 6px 24px rgba(0,0,0,0.2);
}

.navbar__signup--full {
  width: 100%;
  justify-content: center;
  margin-top: 8px;
}

/* Burger */
.navbar__burger {
  display: none;
  flex-direction: column;
  gap: 5px;
  background: none;
  padding: 10px;
  margin-left: auto;
}

.navbar__burger span {
  display: block;
  width: 20px;
  height: 2px;
  background: var(--color-black);
  border-radius: 2px;
  transition: all 0.3s ease;
}

/* Mobile */
.navbar__mobile {
  display: none;
  background: rgba(254,254,254,0.98);
  backdrop-filter: blur(16px);
  border-radius: 24px;
  margin-top: 8px;
  padding: 16px;
  box-shadow: 0 8px 40px rgba(0,0,0,0.12);
  flex-direction: column;
  gap: 4px;
  border: 1px solid rgba(0,0,0,0.06);
}

.navbar__mobile.open { display: flex; }

.navbar__mobile ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.navbar__mobile li a {
  display: block;
  padding: 12px 16px;
  font-size: 14px;
  font-weight: 600;
  color: var(--color-black);
  border-radius: 14px;
  transition: background var(--transition-fast);
  text-transform: uppercase;
  letter-spacing: 0.02em;
}

.navbar__mobile li a:hover { background: rgba(251,188,5,0.15); }

@media (max-width: 768px) {
  .navbar__links, .navbar__actions { display: none; }
  .navbar__burger { display: flex; }
}
</style>
