<script lang="ts">
export interface LogoItem {
  name: string
  icon: string
  /** Color de marca: tiñe la casilla al elevarse. */
  color?: string
  invert?: boolean
}
</script>

<script setup lang="ts">
// Rejilla de logos inclinada en 3D (adaptada de Inspira UI, sin Tailwind ni VueUse).
// La casilla bajo el cursor se eleva y sus vecinas (lados, arriba y abajo) la acompañan.
import { onBeforeUnmount, ref, useTemplateRef } from 'vue'

const {
  items,
  label,
  columns = 4,
  perspective = 600,
  rotateX = -1,
  rotateY = -15,
} = defineProps<{
  items: LogoItem[]
  label: string
  columns?: number
  perspective?: number
  rotateX?: number
  rotateY?: number
}>()

const grid = useTemplateRef<HTMLElement>('grid')
const active = ref<number | null>(null)
const near = ref(new Set<number>())
let timer = 0

// Las columnas cambian con el ancho de pantalla: se leen del CSS en el momento.
const columnCount = () =>
  grid.value ? getComputedStyle(grid.value).gridTemplateColumns.split(' ').length : columns

function raise(i: number) {
  window.clearTimeout(timer)
  const cols = columnCount()
  const col = i % cols
  near.value = new Set(
    [col > 0 ? i - 1 : -1, col < cols - 1 ? i + 1 : -1, i - cols, i + cols].filter(
      (j) => j >= 0 && j < items.length,
    ),
  )
  active.value = i
}

// Bajar con un pequeño retraso evita parpadeos al pasar de una casilla a otra.
function lower(delay: number) {
  window.clearTimeout(timer)
  timer = window.setTimeout(() => {
    active.value = null
    near.value = new Set()
  }, delay)
}

function onEnter(e: PointerEvent, i: number) {
  if (e.pointerType === 'mouse') raise(i)
}
function onLeave(e: PointerEvent) {
  if (e.pointerType === 'mouse') lower(200)
}
// En táctil no hay hover: un toque eleva la casilla un momento.
function onDown(e: PointerEvent, i: number) {
  if (e.pointerType !== 'mouse') {
    raise(i)
    lower(1200)
  }
}

onBeforeUnmount(() => window.clearTimeout(timer))
</script>

<template>
  <ul
    ref="grid"
    class="logo-grid"
    :aria-label="label"
    :style="{
      transform: `perspective(${perspective}px) rotateX(${rotateX}deg) rotateY(${rotateY}deg)`,
      '--cols': Math.min(items.length, columns),
      '--cols-sm': Math.min(items.length, 3),
    }"
  >
    <li
      v-for="(item, i) in items"
      :key="item.name"
      class="logo-tile"
      :class="{ 'is-raised': active === i, 'is-near': near.has(i) }"
      :style="{ zIndex: active === i ? items.length + 1 : i + 1, '--brand': item.color ?? '#ffffff' }"
      @pointerenter="onEnter($event, i)"
      @pointerleave="onLeave"
      @pointerdown="onDown($event, i)"
    >
      <img
        :src="item.icon"
        alt=""
        width="40"
        height="40"
        loading="lazy"
        decoding="async"
        :class="{ 'is-inverted': item.invert }"
      >
      <span class="logo-name">{{ item.name }}</span>
    </li>
  </ul>
</template>

<style scoped>
.logo-grid {
  display: grid;
  grid-template-columns: repeat(var(--cols), minmax(0, 1fr));
  gap: 0.5rem;
  max-width: calc(var(--cols) * 8.5rem);
  margin: 0 auto;
  padding: 0;
  list-style: none;
}

.logo-tile {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.6rem;
  padding: 1.25rem 0.5rem;
  border: 1px solid transparent;
  border-radius: 0.5rem;
  box-shadow:
    2px 2px 5px rgba(0, 0, 0, 0.2),
    3px 3px 10px rgba(0, 0, 0, 0.2),
    6px 6px 20px rgba(0, 0, 0, 0.1);
  transition:
    transform 0.2s ease,
    border-color 0.2s ease,
    background-color 0.2s ease,
    box-shadow 0.2s ease,
    filter 0.2s ease;
}

.logo-tile img {
  display: block;
  width: 2.5rem;
  height: 2.5rem;
  object-fit: contain;
  opacity: 0.8;
  transition: opacity 0.2s ease;
}

.logo-tile img.is-inverted {
  filter: invert(1) brightness(2);
}

.logo-name {
  font-size: 0.85rem;
  font-weight: 600;
  line-height: 1.2;
  color: #e2e8f0;
  text-align: center;
}

/* Vecinas: se levantan un poco, con un borde del color de su marca. */
.logo-tile.is-near {
  border-color: color-mix(in srgb, var(--brand) 30%, transparent);
  transform: scale(1.05) translateX(-5px) translateY(-5px);
}

/* Casilla activa: se eleva con el color de su marca como tinte (no relleno sólido,
   para que el texto blanco mantenga el contraste) y un brillo suave, sin bucle infinito. */
.logo-tile.is-raised {
  border-color: color-mix(in srgb, var(--brand) 65%, transparent);
  background-color: color-mix(in srgb, var(--brand) 16%, #0a0a0a);
  transform: scale(1.15) translateX(-20px) translateY(-20px);
  box-shadow:
    3px 3px 5px rgba(0, 0, 0, 0.6),
    5px 5px 10px rgba(0, 0, 0, 0.6),
    10px 10px 20px rgba(0, 0, 0, 0.6);
  filter: drop-shadow(0 1px 10px color-mix(in srgb, var(--brand) 45%, transparent));
}

.logo-tile.is-raised img,
.logo-tile.is-near img {
  opacity: 1;
}

@media (max-width: 640px) {
  .logo-grid {
    grid-template-columns: repeat(var(--cols-sm), minmax(0, 1fr));
    max-width: calc(var(--cols-sm) * 8rem);
  }

  /* Casillas estrechas: nombres como "JavaScript" deben caber sin cortarse. */
  .logo-tile {
    padding: 1rem 0.2rem;
  }

  .logo-name {
    font-size: 0.75rem;
  }
}

/* Reducir movimiento: se resalta sin desplazar ni escalar. */
@media (prefers-reduced-motion: reduce) {
  .logo-tile,
  .logo-tile img {
    transition: none;
  }

  .logo-tile.is-near,
  .logo-tile.is-raised {
    transform: none;
  }
}
</style>
