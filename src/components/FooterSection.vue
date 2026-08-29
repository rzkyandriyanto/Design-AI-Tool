<template>
  <footer class="footer">
    <div class="footer__container">
      <div class="footer__top">
        <div class="footer__brand">
          <a href="#" class="footer__logo" id="footer-logo">
            <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
              <rect width="20" height="20" rx="6" fill="var(--color-yellow)"/>
              <path d="M5 10C5 7.24 7.24 5 10 5C12.76 5 15 7.24 15 10C15 12.76 12.76 15 10 15" stroke="#0A0A0A" stroke-width="2" stroke-linecap="round"/>
              <circle cx="10" cy="10" r="2" fill="#0A0A0A"/>
            </svg>
            <span>DesignLens</span>
          </a>
          <p class="footer__tagline">
            AI-powered design analysis.<br/>Study any design like a pro.
          </p>
        </div>

        <div v-for="group in linkGroups" :key="group.title" class="footer__group">
          <h4 class="footer__group-title">{{ group.title }}</h4>
          <ul>
            <li v-for="link in group.links" :key="link.label">
              <a :href="link.href">{{ link.label }}</a>
            </li>
          </ul>
        </div>
      </div>

      <div class="footer__bottom">
        <span>© 2025 DesignLens. All rights reserved.</span>
        <div class="footer__bottom-links">
          <a href="#">Privacy</a>
          <a href="#">Terms</a>
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup>
const linkGroups = [
  {
    title: 'Product',
    links: [
      { label: 'Gallery', href: '#gallery' },
      { label: 'How It Works', href: '#how-it-works' },
      { label: 'Pricing', href: '#' },
      { label: 'Blog', href: '#' },
    ],
  },
  {
    title: 'Company',
    links: [
      { label: 'About', href: '#' },
      { label: 'Contact', href: '#' },
      { label: 'Careers', href: '#' },
      { label: 'Community', href: '#' },
    ],
  },
]
</script>

<style scoped>
.footer {
  background: #060606;
  padding: 64px 24px 32px;
}

.footer__container {
  max-width: 1100px;
  margin: 0 auto;
}

.footer__top {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr;
  gap: 48px;
  padding-bottom: 48px;
  border-bottom: 1px solid rgba(255,255,255,0.07);
  margin-bottom: 28px;
}

.footer__logo {
  display: flex;
  align-items: center;
  gap: 8px;
  font-family: var(--font-display);
  font-size: 16px;
  font-weight: 800;
  color: var(--color-white);
  letter-spacing: -0.02em;
  margin-bottom: 14px;
}

.footer__tagline {
  font-size: 14px;
  line-height: 1.7;
  color: rgba(255,255,255,0.35);
}

.footer__group-title {
  font-size: 12px;
  font-weight: 700;
  color: rgba(255,255,255,0.3);
  letter-spacing: 0.1em;
  text-transform: uppercase;
  margin-bottom: 18px;
  font-family: var(--font-body);
}

.footer__group ul {
  list-style: none;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.footer__group a {
  font-size: 14px;
  color: rgba(255,255,255,0.5);
  font-weight: 500;
  transition: color var(--transition-fast);
}

.footer__group a:hover { color: var(--color-yellow); }

.footer__bottom {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 16px;
}

.footer__bottom span {
  font-size: 13px;
  color: rgba(255,255,255,0.25);
}

.footer__bottom-links {
  display: flex;
  gap: 20px;
}

.footer__bottom-links a {
  font-size: 13px;
  color: rgba(255,255,255,0.25);
  font-weight: 500;
  transition: color var(--transition-fast);
}

.footer__bottom-links a:hover { color: rgba(255,255,255,0.6); }

@media (max-width: 768px) {
  .footer__top { grid-template-columns: 1fr; gap: 32px; }
}
</style>
