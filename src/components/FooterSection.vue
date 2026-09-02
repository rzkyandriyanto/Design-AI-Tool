<template>
  <footer class="footer">
    <div class="footer__container">
      <div class="footer__main">
        <!-- Left Side: Big Logo + Tagline (Left-Aligned on Desktop) -->
        <div class="footer__brand">
          <a href="#" class="footer__logo-link" id="footer-logo" aria-label="Logo Monsta">
            <img src="/LogoMonsta.png" alt="Logo Monsta" class="footer__logo-img" />
          </a>
          <p class="footer__tagline">
            AI-powered design analysis.<br/>Study any design like a pro.
          </p>
        </div>

        <!-- Right Side: Feature Links Product & Company (Space-Between) -->
        <div class="footer__nav">
          <div v-for="group in linkGroups" :key="group.title" class="footer__group">
            <h4 class="footer__group-title">{{ group.title }}</h4>
            <ul>
              <li v-for="link in group.links" :key="link.label">
                <a :href="link.href">{{ link.label }}</a>
              </li>
            </ul>
          </div>
        </div>
      </div>

      <!-- Bottom Bar -->
      <div class="footer__bottom">
        <span>© 2025 Monsta. All rights reserved.</span>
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
  max-width: 1180px;
  margin: 0 auto;
}

/* 2-Column Desktop Split: Logo & Tagline (Left) vs Nav Links (Right) */
.footer__main {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 48px;
  padding-bottom: 56px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
  margin-bottom: 28px;
}

/* Left: Big Logo & Tagline */
.footer__brand {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  flex: 1;
  max-width: 520px;
}

.footer__logo-link {
  display: block;
  text-decoration: none;
  margin-bottom: 16px;
  width: 100%;
  max-width: 440px;
}

.footer__logo-img {
  width: 100%;
  max-width: 440px;
  height: auto;
  max-height: 220px;
  object-fit: contain;
  object-position: left center;
  display: block;
  transition: transform 0.35s cubic-bezier(0.16, 1, 0.3, 1), filter 0.35s ease;
  filter: drop-shadow(0 8px 24px rgba(255, 80, 0, 0.16));
}

.footer__logo-link:hover .footer__logo-img {
  transform: scale(1.02);
  filter: drop-shadow(0 12px 32px rgba(255, 80, 0, 0.30));
}

.footer__tagline {
  font-size: 15px;
  line-height: 1.7;
  color: rgba(255, 255, 255, 0.45);
  text-align: left;
  margin: 0;
}

/* Right: Navigation Columns (Product & Company) */
.footer__nav {
  display: flex;
  gap: 88px;
  flex-shrink: 0;
  padding-top: 14px;
}

.footer__group-title {
  font-size: 12px;
  font-weight: 700;
  color: rgba(255, 255, 255, 0.3);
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
  color: rgba(255, 255, 255, 0.5);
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
  color: rgba(255, 255, 255, 0.25);
}

.footer__bottom-links {
  display: flex;
  gap: 20px;
}

.footer__bottom-links a {
  font-size: 13px;
  color: rgba(255, 255, 255, 0.25);
  font-weight: 500;
  transition: color var(--transition-fast);
}

.footer__bottom-links a:hover { color: rgba(255, 255, 255, 0.6); }

/* Responsive: Mobile Stack */
@media (max-width: 768px) {
  .footer {
    padding: 40px 20px 28px;
  }

  .footer__main {
    flex-direction: column;
    align-items: center;
    text-align: center;
    gap: 32px;
    padding-bottom: 32px;
  }

  .footer__brand {
    align-items: center;
    max-width: 100%;
    width: 100%;
  }

  .footer__logo-link {
    max-width: 100%;
    margin-bottom: 10px;
  }

  .footer__logo-img {
    max-width: 100%;
    max-height: 190px;
    object-position: center;
  }

  .footer__tagline {
    font-size: 14px;
    text-align: center;
  }

  .footer__nav {
    width: 100%;
    justify-content: space-around;
    gap: 24px;
    padding-top: 0;
  }
}
</style>
