<template>
  <component
    :is="as"
    :href="as === 'a' ? href : undefined"
    :id="id"
    :class="['interactive-btn', `interactive-btn--${variant}`, `interactive-btn--${size}`]"
  >
    <!-- Base content with dot and text -->
    <span class="interactive-btn__base">
      <span class="interactive-btn__dot"></span>
      <span class="interactive-btn__text">
        <slot>{{ text }}</slot>
      </span>
    </span>

    <!-- Expanding circle background on hover -->
    <span class="interactive-btn__bg"></span>

    <!-- Hover content sliding in -->
    <span class="interactive-btn__hover-content">
      <span class="interactive-btn__hover-text">
        <slot>{{ text }}</slot>
      </span>
      <svg class="interactive-btn__arrow" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
        <line x1="5" y1="12" x2="19" y2="12"></line>
        <polyline points="12 5 19 12 12 19"></polyline>
      </svg>
    </span>
  </component>
</template>

<script setup>
defineProps({
  text: {
    type: String,
    default: ''
  },
  href: {
    type: String,
    default: '#'
  },
  as: {
    type: String,
    default: 'a'
  },
  id: {
    type: String,
    default: undefined
  },
  variant: {
    type: String,
    default: 'dark' // 'dark' | 'yellow' | 'navbar'
  },
  size: {
    type: String,
    default: 'md' // 'sm' | 'md' | 'lg'
  }
})
</script>

<style scoped>
.interactive-btn {
  position: relative;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  border-radius: 9999px;
  cursor: pointer;
  text-decoration: none;
  font-family: var(--font-body);
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  user-select: none;
  border: 1.5px solid transparent;
  transition: transform var(--transition-base), box-shadow var(--transition-base), border-color var(--transition-base);
  box-sizing: border-box;
}

/* Sizes */
.interactive-btn--sm {
  padding: 8px 18px;
  font-size: 13px;
  letter-spacing: 0.04em;
}

.interactive-btn--md {
  padding: 14px 30px;
  font-size: 14px;
}

.interactive-btn--lg {
  padding: 16px 36px;
  font-size: 14.5px;
}

/* Base Content */
.interactive-btn__base {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  position: relative;
  z-index: 1;
  transition: transform 0.35s cubic-bezier(0.2, 0.8, 0.2, 1), opacity 0.3s ease;
}

.interactive-btn__dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  flex-shrink: 0;
  transition: transform 0.4s cubic-bezier(0.2, 0.8, 0.2, 1);
}

.interactive-btn__text {
  white-space: nowrap;
}

/* Expanding Dot Background */
.interactive-btn__bg {
  position: absolute;
  top: 50%;
  left: 20px;
  width: 10px;
  height: 10px;
  border-radius: 50%;
  transform: translate(-50%, -50%) scale(0);
  transition: transform 0.45s cubic-bezier(0.2, 0.8, 0.2, 1);
  z-index: 2;
  pointer-events: none;
}

.interactive-btn--sm .interactive-btn__bg {
  left: 15px;
}

/* Hover Content (Overlay) */
.interactive-btn__hover-content {
  position: absolute;
  inset: 0;
  z-index: 3;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  opacity: 0;
  transform: translateX(18px);
  transition: opacity 0.3s ease, transform 0.35s cubic-bezier(0.2, 0.8, 0.2, 1);
  pointer-events: none;
  white-space: nowrap;
}

.interactive-btn__arrow {
  flex-shrink: 0;
  transition: transform 0.3s ease;
}

/* Hover states */
.interactive-btn:hover {
  transform: translateY(-2px);
}

.interactive-btn:hover .interactive-btn__bg {
  transform: translate(-50%, -50%) scale(48);
}

.interactive-btn:hover .interactive-btn__base {
  opacity: 0;
  transform: translateX(18px);
}

.interactive-btn:hover .interactive-btn__hover-content {
  opacity: 1;
  transform: translateX(0);
}

.interactive-btn:hover .interactive-btn__arrow {
  transform: translateX(2px);
}

.interactive-btn:active {
  transform: translateY(0);
}

/* Variants */
/* Dark Variant (default) */
.interactive-btn--dark {
  background: var(--color-black);
  color: var(--color-white);
  border-color: rgba(0, 0, 0, 0.1);
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.15);
}

.interactive-btn--dark .interactive-btn__dot {
  background: var(--color-white);
}

.interactive-btn--dark .interactive-btn__bg {
  background: var(--color-white);
}

.interactive-btn--dark .interactive-btn__hover-content {
  color: var(--color-black);
}

.interactive-btn--dark:hover {
  box-shadow: 0 12px 36px rgba(0, 0, 0, 0.25);
  border-color: rgba(255, 255, 255, 0.4);
}

/* Navbar Variant */
.interactive-btn--navbar {
  background: var(--color-black);
  color: var(--color-white);
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.15);
}

.interactive-btn--navbar .interactive-btn__dot {
  background: var(--color-yellow);
}

.interactive-btn--navbar .interactive-btn__bg {
  background: var(--color-yellow);
}

.interactive-btn--navbar .interactive-btn__hover-content {
  color: var(--color-black);
}

.interactive-btn--navbar:hover {
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.22);
}

/* Yellow Variant (for dark sections) */
.interactive-btn--yellow {
  background: var(--color-yellow);
  color: var(--color-black);
  box-shadow: 0 4px 16px rgba(251, 188, 5, 0.3);
}

.interactive-btn--yellow .interactive-btn__dot {
  background: var(--color-black);
}

.interactive-btn--yellow .interactive-btn__bg {
  background: var(--color-black);
}

.interactive-btn--yellow .interactive-btn__hover-content {
  color: var(--color-yellow);
}

.interactive-btn--yellow:hover {
  box-shadow: 0 12px 36px rgba(0, 0, 0, 0.3);
}
</style>
