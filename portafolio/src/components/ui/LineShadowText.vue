<script setup lang="ts">
// Texto con sombra de líneas diagonales en movimiento (adaptado de Inspira UI
// "Line Shadow Text", sin Tailwind). Extra: `active` muestra u oculta la sombra
// con una transición suave, para poder pasarla de una palabra a otra.
import type { VNode } from 'vue'
import { useSlots } from 'vue'

const {
  shadowColor = 'black',
  as = 'span',
  active = true,
  offset = '0.04em',
} = defineProps<{
  shadowColor?: string
  as?: string
  active?: boolean
  /** Separación de la sombra respecto al texto. */
  offset?: string
}>()

const slots = useSlots() as Record<string, () => VNode[]>
const children = slots.default ? slots.default()[0]?.children : null
const content = typeof children === 'string' ? children : null

if (!content) {
  throw new Error('LineShadowText only accepts string content')
}
</script>

<template>
  <component
    :is="as"
    :data-text="content"
    class="line-shadow"
    :class="{ 'is-active': active }"
    :style="{ '--shadow-color': shadowColor, '--shadow-offset': offset }"
  >
    <slot />
  </component>
</template>

<style scoped>
.line-shadow {
  position: relative;
  z-index: 0;
  display: inline-flex;
}

/* La sombra es una copia del texto rellena de líneas diagonales, desplazada un poco. */
.line-shadow::after {
  content: attr(data-text);
  content: attr(data-text) / ''; /* el lector de pantalla no lee la copia */
  position: absolute;
  top: var(--shadow-offset);
  left: var(--shadow-offset);
  z-index: -1;
  background: linear-gradient(
    45deg,
    transparent 45%,
    var(--shadow-color) 45%,
    var(--shadow-color) 55%,
    transparent 0
  );
  background-size: 0.06em 0.06em;
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  animation: line-shadow 15s linear infinite;
  /* Oculta: pegada al texto y transparente. Al activarse se despega y aparece. */
  opacity: 0;
  transform: translate(calc(var(--shadow-offset) * -1), calc(var(--shadow-offset) * -1));
  transition:
    opacity 0.4s ease,
    transform 0.4s ease;
}

.line-shadow.is-active::after {
  opacity: 1;
  transform: none;
}

@keyframes line-shadow {
  0% {
    background-position: 0 0;
  }
  100% {
    background-position: 100% -100%;
  }
}

@media (prefers-reduced-motion: reduce) {
  .line-shadow::after {
    animation: none;
    transition: opacity 0.2s ease;
    transform: none;
  }
}
</style>
