<script setup lang="ts">
// Fondo de estrellas (adaptado de Inspira UI, sin motion-v ni Tailwind):
// tres capas de estrellas que suben a distinta velocidad y se desplazan
// un poco en sentido contrario al cursor, con un muelle (parallax).
import { onBeforeUnmount, onMounted, ref, useTemplateRef } from 'vue'

const props = withDefaults(
  defineProps<{
    factor?: number
    speed?: number
    stiffness?: number
    damping?: number
    starColor?: string
  }>(),
  {
    factor: 0.05,
    speed: 50,
    stiffness: 50,
    damping: 20,
    starColor: '#fff',
  },
)

const TILE = 2000 // alto de cada capa; se repite para que el bucle no tenga cortes
const MARGIN = 100 // estrellas de sobra para que el parallax no deje bordes vacíos

interface Layer {
  size: number
  duration: number
  shadow: string
}
const layers = ref<Layer[]>([])
const group = useTemplateRef<HTMLElement>('group')

/** Cada estrella es una sombra de un mismo punto: cientos de estrellas, un solo elemento. */
function generateStars(count: number, color: string, width: number) {
  const shadows: string[] = []
  for (let i = 0; i < count; i++) {
    const x = Math.floor(Math.random() * (width + MARGIN)) - MARGIN
    const y = Math.floor(Math.random() * TILE)
    shadows.push(`${x}px ${y}px ${color}`)
  }
  return shadows.join(', ')
}

// --- Parallax con muelle ---
const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches
const target = { x: 0, y: 0 }
const pos = { x: 0, y: 0 }
const vel = { x: 0, y: 0 }
let frame = 0
let last = 0

function step(now: number) {
  const dt = Math.min((now - last) / 1000, 1 / 30)
  last = now
  for (const k of ['x', 'y'] as const) {
    const accel = -props.stiffness * (pos[k] - target[k]) - props.damping * vel[k]
    vel[k] += accel * dt
    pos[k] += vel[k] * dt
  }
  if (group.value) group.value.style.transform = `translate3d(${pos.x}px, ${pos.y}px, 0)`
  const settled =
    Math.abs(pos.x - target.x) + Math.abs(pos.y - target.y) < 0.1 &&
    Math.abs(vel.x) + Math.abs(vel.y) < 0.1
  frame = settled ? 0 : requestAnimationFrame(step)
}

function handlePointerMove(e: PointerEvent) {
  if (e.pointerType !== 'mouse') return
  target.x = -(e.clientX - window.innerWidth / 2) * props.factor
  target.y = -(e.clientY - window.innerHeight / 2) * props.factor
  if (!frame) {
    last = performance.now()
    frame = requestAnimationFrame(step)
  }
}

onMounted(() => {
  // Ancho para cubrir la pantalla también al girar el dispositivo;
  // la cantidad se ajusta a ese ancho para mantener la densidad del original.
  const width = Math.max(window.innerWidth, screen.width, screen.height)
  const density = (width + MARGIN) / 4000
  layers.value = [
    { size: 1, count: 1000, duration: props.speed },
    { size: 2, count: 400, duration: props.speed * 2 },
    { size: 3, count: 200, duration: props.speed * 3 },
  ].map(({ size, count, duration }) => ({
    size,
    duration,
    shadow: generateStars(Math.round(count * density), props.starColor, width),
  }))
  if (!reduceMotion) window.addEventListener('pointermove', handlePointerMove, { passive: true })
})

onBeforeUnmount(() => {
  window.removeEventListener('pointermove', handlePointerMove)
  cancelAnimationFrame(frame)
})
</script>

<template>
  <div class="stars-bg" aria-hidden="true">
    <div ref="group" class="stars-group">
      <div
        v-for="layer in layers"
        :key="layer.size"
        class="stars-layer"
        :style="{ animationDuration: `${layer.duration}s` }"
      >
        <span
          v-for="copy in 2"
          :key="copy"
          class="star"
          :style="{
            top: `${(copy - 1) * TILE}px`,
            width: `${layer.size}px`,
            height: `${layer.size}px`,
            boxShadow: layer.shadow,
          }"
        />
      </div>
    </div>
  </div>
</template>

<style scoped>
.stars-bg {
  position: fixed;
  inset: 0;
  z-index: -1;
  overflow: hidden;
  pointer-events: none;
  /* Gris más bajo que el original (#262626) para que el texto blanco resalte. */
  background: radial-gradient(ellipse at bottom, #141414 0%, #000 100%);
}

.stars-group {
  position: absolute;
  inset: 0;
  will-change: transform;
}

.stars-layer {
  position: absolute;
  top: -100px;
  left: 0;
  width: 100%;
  height: 2000px;
  animation: stars-drift linear infinite;
  will-change: transform;
}

.star {
  position: absolute;
  left: 0;
  border-radius: 50%;
  background: transparent;
}

@keyframes stars-drift {
  from {
    transform: translateY(0);
  }
  to {
    transform: translateY(-2000px);
  }
}

@media (prefers-reduced-motion: reduce) {
  .stars-layer {
    animation: none;
  }
}
</style>
