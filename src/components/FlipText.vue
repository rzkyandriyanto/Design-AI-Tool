<template>
  <component :is="as" class="flip-text" :aria-label="text">
    <span class="sr-only">{{ text }}</span>
    <span class="flip-text__track" aria-hidden="true">
      <span
        v-for="(char, idx) in chars"
        :key="idx"
        class="flip-char"
        :class="{ 'flip-char--space': char === ' ' }"
        :style="{ '--char-idx': idx }"
      >
        <span v-if="char === ' '" class="flip-char__space">&nbsp;</span>
        <template v-else>
          <span class="flip-char__front">{{ char }}</span>
          <span class="flip-char__back">{{ char }}</span>
        </template>
      </span>
    </span>
  </component>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  text: {
    type: String,
    required: true
  },
  as: {
    type: String,
    default: 'span'
  }
})

const chars = computed(() => {
  return props.text ? props.text.split('') : []
})
</script>

<style scoped>
.flip-text {
  display: inline-flex;
  align-items: center;
  position: relative;
  line-height: 1;
  vertical-align: middle;
}

.flip-text__track {
  display: inline-flex;
  align-items: center;
  line-height: 1;
}

.flip-char {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  position: relative;
  overflow: hidden;
  line-height: 1.25;
  perspective: 260px;
}

.flip-char--space {
  width: 0.28em;
}

.flip-char__space {
  display: inline-block;
  user-select: none;
}

.flip-char__front,
.flip-char__back {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  transition: transform 0.38s cubic-bezier(0.16, 1, 0.3, 1), opacity 0.26s ease;
  transition-delay: calc(var(--char-idx, 0) * 22ms);
  will-change: transform, opacity;
  backface-visibility: hidden;
  -webkit-backface-visibility: hidden;
}

.flip-char__front {
  transform: translateY(0%) rotateX(0deg);
  opacity: 1;
  transform-origin: 50% 100%;
}

.flip-char__back {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  transform: translateY(100%) rotateX(-90deg);
  opacity: 0;
  transform-origin: 50% 0%;
  color: inherit;
}

/* Default hover on flip-text itself if not controlled by parent */
.flip-text:hover .flip-char__front {
  transform: translateY(-100%) rotateX(90deg);
  opacity: 0;
}

.flip-text:hover .flip-char__back {
  transform: translateY(0%) rotateX(0deg);
  opacity: 1;
}
</style>
