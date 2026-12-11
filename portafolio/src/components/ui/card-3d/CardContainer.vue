<script setup lang="ts">
// Tarjeta 3D (adaptada de Inspira UI, sin Tailwind): se inclina siguiendo al cursor
// y avisa a sus CardItem para que se separen en profundidad.
import { provide, useTemplateRef } from 'vue'
import { useMouseState } from '../../../composables/useMouseState'

/** Cuanto mayor, menos se inclina la tarjeta (grados = distancia al centro en px / sensitivity). */
const { sensitivity = 25 } = defineProps<{ sensitivity?: number }>()

const containerRef = useTemplateRef<HTMLElement>('containerRef')

const mouseState = useMouseState()
provide('use3DCardMouseState', mouseState)

// Solo con ratón y sin "reducir movimiento": en táctil la tarjeta queda plana y quieta.
const canTilt = (e: PointerEvent) =>
  e.pointerType === 'mouse' && !window.matchMedia('(prefers-reduced-motion: reduce)').matches

function handlePointerEnter(e: PointerEvent) {
  if (canTilt(e)) mouseState.setMouseEntered(true)
}

function handlePointerMove(e: PointerEvent) {
  const el = containerRef.value
  if (!el || !canTilt(e)) return
  const { left, top, width, height } = el.getBoundingClientRect()
  const x = (e.clientX - left - width / 2) / sensitivity
  const y = (e.clientY - top - height / 2) / sensitivity
  el.style.transform = `rotateY(${x}deg) rotateX(${y}deg)`
}

function handlePointerLeave() {
  mouseState.setMouseEntered(false)
  if (containerRef.value) containerRef.value.style.transform = 'rotateY(0deg) rotateX(0deg)'
}
</script>

<template>
  <div class="card3d-container">
    <div
      ref="containerRef"
      class="card3d-tilt"
      @pointerenter="handlePointerEnter"
      @pointermove="handlePointerMove"
      @pointerleave="handlePointerLeave"
    >
      <slot />
    </div>
  </div>
</template>

<style scoped>
.card3d-container {
  display: flex;
  perspective: 1000px;
}

.card3d-tilt {
  position: relative;
  display: flex;
  flex: 1;
  transform-style: preserve-3d;
  transition: transform 0.2s linear;
}
</style>
