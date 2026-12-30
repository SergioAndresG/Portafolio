<script setup lang="ts">
// Visor de un proyecto: crece desde la miniatura de la carpeta y vuelve a ella al cerrarse.
// Flechas, puntos, teclado (←, →, Esc) y deslizar en táctil para pasar por todos los proyectos,
// de una carpeta a la otra, sin cerrar el visor.
import { computed, nextTick, onBeforeUnmount, ref, useId, watch } from 'vue'
import InteractiveHoverButton from './InteractiveHoverButton.vue'

export interface LightboxProject {
  id: number
  /** Carpeta del proyecto: "Full Stack", "Backend". */
  category: string
  title: string
  description: string
  icon: string
  status?: string
  githubRepositorie?: string
  demo?: string
  techList: { key: string; name: string; icon: string }[]
}

const props = defineProps<{
  projects: LightboxProject[]
  /** Proyecto mostrado; null con el visor cerrado. */
  index: number | null
  /** Miniatura desde la que se abre. */
  sourceEl: HTMLElement | null
  /** Miniatura de un proyecto, para volver a ella al cerrar. */
  findSource: (id: number) => HTMLElement | null
}>()

const emit = defineEmits<{ navigate: [index: number]; close: [] }>()

const titleId = useId()
const rendered = ref(false)
const phase = ref<'from' | 'open' | 'closing'>('from')
const settled = ref(false)
const flipClose = ref(false)
const current = ref(0)
const panel = ref<HTMLElement | null>(null)
const frame = ref<HTMLElement | null>(null)

const total = computed(() => props.projects.length)

const prefersReducedMotion = () => window.matchMedia('(prefers-reduced-motion: reduce)').matches
const wait = (ms: number) => new Promise((resolve) => setTimeout(resolve, ms))
let settleTimer: ReturnType<typeof setTimeout> | undefined

// Giro y escala con que se ve un elemento en pantalla (los de la carpeta y el abanico, sumados).
function screenMatrix(el: Element) {
  let matrix = new DOMMatrix()
  for (let node: Element | null = el; node && node !== document.body; node = node.parentElement) {
    const transform = getComputedStyle(node).transform
    if (transform && transform !== 'none') matrix = new DOMMatrix(transform).multiply(matrix)
  }
  return matrix
}

// Transformación que deja el marco de la imagen justo encima de la miniatura.
function transformTo(el: HTMLElement) {
  const target = frame.value!.getBoundingClientRect()
  const box = el.getBoundingClientRect()
  const matrix = screenMatrix(el)
  const scale = (el.offsetWidth * Math.hypot(matrix.a, matrix.b)) / target.width
  const angle = (Math.atan2(matrix.b, matrix.a) * 180) / Math.PI
  const dx = box.left + box.width / 2 - (target.left + target.width / 2)
  const dy = box.top + box.height / 2 - (target.top + target.height / 2)
  return `translate(${dx}px, ${dy}px) rotate(${angle}deg) scale(${scale})`
}

function isOnScreen(el: HTMLElement) {
  const box = el.getBoundingClientRect()
  return box.width > 0 && box.bottom > 0 && box.top < window.innerHeight && box.right > 0 && box.left < window.innerWidth
}

// === Bloqueo del scroll de la página mientras el visor está abierto ===
let previousOverflow = ''
let previousPadding = ''

function lockScroll() {
  const scrollbar = window.innerWidth - document.documentElement.clientWidth
  previousOverflow = document.documentElement.style.overflow
  previousPadding = document.body.style.paddingRight
  document.documentElement.style.overflow = 'hidden'
  if (scrollbar > 0) document.body.style.paddingRight = `${scrollbar}px`
}

function unlockScroll() {
  document.documentElement.style.overflow = previousOverflow
  document.body.style.paddingRight = previousPadding
}

async function open() {
  current.value = props.index ?? 0
  phase.value = 'from'
  settled.value = false
  flipClose.value = false
  rendered.value = true
  lockScroll()
  await nextTick()

  const panelEl = panel.value
  const frameEl = frame.value
  if (!panelEl || !frameEl) return
  const reduce = prefersReducedMotion()
  panelEl.style.transformOrigin = `${frameEl.offsetWidth / 2}px ${frameEl.offsetHeight / 2}px`
  if (!reduce && props.sourceEl?.isConnected) panelEl.style.transform = transformTo(props.sourceEl)
  panelEl.getBoundingClientRect() // fija la posición inicial antes de animar
  panelEl.focus({ preventScroll: true })

  requestAnimationFrame(() => {
    panelEl.style.transform = ''
    phase.value = 'open'
    settleTimer = setTimeout(() => (settled.value = true), reduce ? 0 : 280)
  })
}

async function requestClose() {
  if (!rendered.value || phase.value === 'closing') return
  clearTimeout(settleTimer)
  const project = props.projects[current.value]
  const target = project ? props.findSource(project.id) : null
  const panelEl = panel.value
  const reduce = prefersReducedMotion()
  flipClose.value = Boolean(panelEl && target && !reduce && isOnScreen(target))
  settled.value = false
  phase.value = 'closing'

  if (flipClose.value) {
    panelEl!.style.transform = transformTo(target!)
    await wait(360)
  } else {
    await wait(reduce ? 160 : 220)
  }

  rendered.value = false
  unlockScroll()
  emit('close')
  target?.focus({ preventScroll: true })
}

function go(next: number) {
  if (phase.value !== 'open' || next < 0 || next >= total.value || next === current.value) return
  emit('navigate', next)
}

watch(
  () => props.index,
  (value) => {
    if (value === null) return
    if (rendered.value) current.value = value
    else open()
  },
)

function onKeydown(event: KeyboardEvent) {
  if (event.key === 'Escape') {
    event.preventDefault()
    requestClose()
  } else if (event.key === 'ArrowRight') {
    event.preventDefault()
    go(current.value + 1)
  } else if (event.key === 'ArrowLeft') {
    event.preventDefault()
    go(current.value - 1)
  } else if (event.key === 'Tab') {
    trapFocus(event)
  }
}

// El foco no sale del visor mientras está abierto.
function trapFocus(event: KeyboardEvent) {
  const root = event.currentTarget as HTMLElement
  const items = [...root.querySelectorAll<HTMLElement>('button:not([disabled]), a[href]')].filter(
    (el) => !el.closest('[inert]'),
  )
  if (!items.length) return
  const first = items[0]
  const last = items[items.length - 1]
  const active = document.activeElement
  if (event.shiftKey && (active === first || active === panel.value)) {
    event.preventDefault()
    last.focus()
  } else if (!event.shiftKey && active === last) {
    event.preventDefault()
    first.focus()
  }
}

// Deslizar en táctil: la imagen sigue al dedo; al soltar pasa de proyecto o vuelve a su sitio.
const drag = ref(0)
let swipe: { x: number; y: number; id: number; axis: '' | 'x' | 'y' } | null = null

function onSwipeStart(event: PointerEvent) {
  if (event.pointerType === 'mouse' || phase.value !== 'open') return
  swipe = { x: event.clientX, y: event.clientY, id: event.pointerId, axis: '' }
}

function onSwipeMove(event: PointerEvent) {
  if (!swipe || event.pointerId !== swipe.id) return
  const dx = event.clientX - swipe.x
  const dy = event.clientY - swipe.y
  if (!swipe.axis) {
    if (Math.abs(dx) < 8 && Math.abs(dy) < 8) return
    swipe.axis = Math.abs(dx) > Math.abs(dy) ? 'x' : 'y'
  }
  if (swipe.axis !== 'x') return
  // En los extremos cede menos: no hay más proyectos hacia ese lado.
  const atEdge = (dx > 0 && current.value === 0) || (dx < 0 && current.value === total.value - 1)
  drag.value = atEdge ? dx * 0.3 : dx
}

function onSwipeEnd(event: PointerEvent) {
  if (!swipe || event.pointerId !== swipe.id) return
  const dx = drag.value
  swipe = null
  drag.value = 0
  const width = frame.value?.offsetWidth ?? 0
  if (Math.abs(dx) > Math.min(80, width * 0.18)) go(current.value + (dx < 0 ? 1 : -1))
}

function onSwipeCancel() {
  swipe = null
  drag.value = 0
}

onBeforeUnmount(() => {
  clearTimeout(settleTimer)
  if (rendered.value) unlockScroll()
})
</script>

<template>
  <Teleport to="body">
    <div
      v-if="rendered"
      class="lb"
      :class="[`is-${phase}`, { 'is-flip': flipClose, 'is-settled': settled }]"
      data-project-lightbox
      @keydown="onKeydown"
    >
      <div class="lb__backdrop" aria-hidden="true" />

      <div class="lb__scroller" @click.self="requestClose">
        <div ref="panel" class="lb__panel" role="dialog" aria-modal="true" :aria-labelledby="titleId" tabindex="-1">
          <div
            ref="frame"
            class="lb__frame"
            @pointerdown="onSwipeStart"
            @pointermove="onSwipeMove"
            @pointerup="onSwipeEnd"
            @pointercancel="onSwipeCancel"
          >
            <button type="button" class="lb__close" aria-label="Cerrar" @click="requestClose">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" aria-hidden="true">
                <path d="M18 6 6 18M6 6l12 12" />
              </svg>
            </button>
            <div class="lb__track" :class="{ 'is-dragging': drag !== 0 }" :style="{ '--current': current, '--drag': `${drag}px` }">
              <div v-for="(item, i) in projects" :key="item.id" class="lb__slide" :aria-hidden="i !== current">
                <img :src="item.icon" :alt="`Captura de ${item.title}`" draggable="false">
              </div>
            </div>
            <button
              type="button"
              class="lb__arrow lb__arrow--prev"
              :disabled="current === 0"
              aria-label="Proyecto anterior"
              @click="go(current - 1)"
            >
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <path d="m15 18-6-6 6-6" />
              </svg>
            </button>
            <button
              type="button"
              class="lb__arrow lb__arrow--next"
              :disabled="current === total - 1"
              aria-label="Proyecto siguiente"
              @click="go(current + 1)"
            >
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <path d="m9 18 6-6-6-6" />
              </svg>
            </button>
          </div>

          <div class="lb__info">
            <!-- Categoría a la izquierda; puntos y contador a la derecha -->
            <div class="lb__nav">
              <p class="lb__eyebrow">
                <span>{{ projects[current]?.category }}</span>
                <span v-if="projects[current]?.status === 'in-progress'" class="lb__badge">En progreso</span>
              </p>
              <div class="lb__pager">
                <p class="lb__count" aria-live="polite">
                  <span class="lb__sr">Proyecto </span>{{ current + 1 }}<span aria-hidden="true"> / </span><span class="lb__sr"> de </span>{{ total }}
                </p>
                <div class="lb__dots">
                  <button
                    v-for="(item, i) in projects"
                    :key="item.id"
                    type="button"
                    class="lb__dot"
                    :class="{ 'is-active': i === current }"
                    :aria-label="`Ver ${item.title}`"
                    :aria-current="i === current ? 'true' : undefined"
                    @click="go(i)"
                  >
                    <span />
                  </button>
                </div>
              </div>
            </div>
            <!-- Todos los textos ocupan la misma celda: el visor no cambia de alto al pasar de proyecto. -->
            <div class="lb__stack">
              <div
                v-for="(item, i) in projects"
                :key="item.id"
                class="lb__content"
                :class="{ 'is-current': i === current }"
                :inert="i !== current"
              >
                <!-- El botón va junto al título: así los textos ocupan menos alto. -->
                <div class="lb__head">
                  <h3 :id="i === current ? titleId : undefined" class="lb__title">{{ item.title }}</h3>
                  <InteractiveHoverButton
                    v-if="item.githubRepositorie"
                    :href="item.githubRepositorie"
                    text="Ver en GitHub"
                    target="_blank"
                    rel="noopener noreferrer"
                  />
                  <InteractiveHoverButton
                    v-else-if="item.demo"
                    :href="item.demo"
                    text="Ver sitio"
                    target="_blank"
                    rel="noopener noreferrer"
                  />
                  <span v-else class="lb__off">{{ item.status === 'in-progress' ? 'Repositorio pronto' : 'Código privado' }}</span>
                </div>
                <p class="lb__desc">{{ item.description }}</p>
                <ul class="lb__techs" aria-label="Tecnologías">
                  <li v-for="tech in item.techList" :key="tech.key" class="lb__tech">
                    <img :src="tech.icon" alt="" width="18" height="18" decoding="async">{{ tech.name }}
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </Teleport>
</template>

<style scoped>
.lb {
  --ease-out: cubic-bezier(0.16, 1, 0.3, 1);
  --radius: 1.25rem;
  position: fixed;
  inset: 0;
  z-index: 10050;
}

.lb__backdrop {
  position: absolute;
  inset: 0;
  background: rgba(5, 5, 5, 0.86);
  backdrop-filter: blur(14px);
  -webkit-backdrop-filter: blur(14px);
  opacity: 0;
  transition: opacity 0.5s var(--ease-out);
  pointer-events: none;
}

.lb.is-open .lb__backdrop {
  opacity: 1;
}

.lb.is-closing .lb__backdrop {
  transition-duration: 0.35s;
}

.lb__scroller {
  position: absolute;
  inset: 0;
  z-index: 1;
  display: flex;
  padding: 2rem 1rem;
  overflow-y: auto;
  overscroll-behavior: contain;
}

.lb__panel {
  position: relative;
  /* La imagen se achica lo necesario para que imagen y textos quepan en el alto de la pantalla. */
  width: min(56rem, 100%, calc((100dvh - 22.5rem) * 1.6));
  min-width: min(20rem, 100%);
  margin: auto;
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: var(--radius);
  background-color: #171717;
  box-shadow: 0 40px 80px -30px rgba(0, 0, 0, 0.8);
  outline: none;
  color: #fafafa;
  text-align: left;
  transition:
    transform 0.48s var(--ease-out),
    background-color 0.3s ease 0.2s,
    border-color 0.3s ease 0.2s,
    box-shadow 0.3s ease 0.2s,
    opacity 0.3s ease;
}

/* En vuelo solo se ve la imagen: el fondo y el texto aparecen al llegar. */
.lb.is-from .lb__panel {
  border-color: transparent;
  background-color: transparent;
  box-shadow: none;
  transition: none;
}

.lb.is-closing .lb__panel {
  border-color: transparent;
  background-color: transparent;
  box-shadow: none;
  transition:
    transform 0.34s cubic-bezier(0.4, 0, 0.2, 1),
    background-color 0.15s ease,
    border-color 0.15s ease,
    box-shadow 0.15s ease,
    opacity 0.26s ease;
}

/* Sin miniatura a la que volver: se desvanece. */
.lb.is-closing:not(.is-flip) .lb__panel {
  opacity: 0;
  transform: scale(0.94);
}

/* === Imagen === */
.lb__frame {
  position: relative;
  aspect-ratio: 16 / 10;
  overflow: hidden;
  border-radius: calc(var(--radius) - 1px);
  background: #0a0a0a;
  touch-action: pan-y;
  user-select: none;
  transition: border-radius 0.3s ease;
}

.lb.is-open .lb__frame {
  border-radius: calc(var(--radius) - 1px) calc(var(--radius) - 1px) 0 0;
}

.lb__track {
  display: flex;
  height: 100%;
  transform: translateX(calc(var(--current) * -100% + var(--drag, 0px)));
  transition: transform 0.45s var(--ease-out);
}

.lb__track.is-dragging {
  transition: none;
}

.lb__slide {
  flex: 0 0 100%;
  height: 100%;
}

.lb__slide img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: contain;
}

/* Flechas y cerrar en blanco y negro, como las del carrusel de Experiencia. */
.lb__arrow,
.lb__close {
  display: grid;
  place-items: center;
  width: 2.75rem;
  height: 2.75rem;
  padding: 0;
  border: 1px solid rgba(255, 255, 255, 0.22);
  border-radius: 50%;
  background: rgba(10, 10, 10, 0.8);
  color: #fafafa;
  cursor: pointer;
  opacity: 0;
  -webkit-tap-highlight-color: transparent;
  transition:
    opacity 0.3s ease,
    transform 0.4s var(--ease-out),
    background-color 0.25s ease,
    color 0.25s ease;
}

.lb__arrow svg,
.lb__close svg {
  width: 1.25rem;
  height: 1.25rem;
}

.lb__arrow {
  position: absolute;
  top: 50%;
  z-index: 2;
  margin-top: -1.375rem;
}

.lb__arrow--prev {
  left: 0.75rem;
}

.lb__arrow--next {
  right: 0.75rem;
}

.lb.is-settled .lb__arrow:not(:disabled) {
  opacity: 1;
}

.lb__arrow:disabled {
  pointer-events: none;
}

/* En la esquina de la imagen: siempre a mano y nunca encima del texto. */
.lb__close {
  position: absolute;
  top: 0.75rem;
  right: 0.75rem;
  z-index: 2;
}

.lb.is-settled .lb__close {
  opacity: 1;
}

@media (hover: hover) {
  .lb__arrow:hover,
  .lb__close:hover {
    background: #fafafa;
    color: #0a0a0a;
  }
}

.lb__arrow:active {
  transform: scale(0.94);
}

.lb__arrow:focus-visible,
.lb__close:focus-visible {
  outline: 2px solid #fafafa;
  outline-offset: 2px;
}

/* === Información === */
.lb__info {
  padding: 1.25rem 1.75rem 1.5rem;
  opacity: 0;
  transform: translateY(14px);
  transition: opacity 0.35s ease, transform 0.5s var(--ease-out);
}

.lb.is-open .lb__info {
  opacity: 1;
  transform: none;
  transition-delay: 0.16s;
}

.lb.is-closing .lb__info {
  transition-duration: 0.12s;
}

.lb__stack {
  display: grid;
}

.lb__content {
  grid-area: 1 / 1;
  opacity: 0;
  visibility: hidden;
  transform: translateY(8px);
  transition: opacity 0.15s ease, transform 0.3s ease, visibility 0s linear 0.15s;
}

.lb__content.is-current {
  opacity: 1;
  visibility: visible;
  transform: none;
  transition: opacity 0.3s ease 0.1s, transform 0.45s var(--ease-out) 0.1s, visibility 0s;
}

.lb__eyebrow {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.6rem;
  margin: 0;
  color: #a3a3a3;
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.12em;
  text-transform: uppercase;
}

.lb__badge {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  padding: 0.2rem 0.6rem;
  border-radius: 999px;
  background: rgba(217, 119, 6, 0.9);
  color: #fff;
  letter-spacing: 0.02em;
  text-transform: none;
}

.lb__badge::before {
  content: '';
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #fff;
  animation: lb-pulse 1.6s ease-in-out infinite;
}

@keyframes lb-pulse {
  0%,
  100% {
    opacity: 1;
  }
  50% {
    opacity: 0.3;
  }
}

.lb__title {
  margin: 0;
  color: #44a2ff;
  font-size: clamp(1.375rem, 2.6vw, 1.75rem);
  font-weight: 700;
  line-height: 1.2;
  text-wrap: balance;
}

.lb__desc {
  max-width: 65ch;
  margin: 0.6rem 0 0;
  color: #cbd5e1;
  font-size: 1rem;
  line-height: 1.55;
}

.lb__head {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 0.75rem 1rem;
}

.lb__techs {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
  margin: 1rem 0 0;
  padding: 0;
  list-style: none;
}

.lb__tech {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  padding: 0.25rem 0.6rem 0.25rem 0.4rem;
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.04);
  color: #e5e5e5;
  font-size: 0.8125rem;
  font-weight: 600;
}

.lb__tech img {
  width: 1.125rem;
  height: 1.125rem;
}

.lb__off {
  display: inline-flex;
  align-items: center;
  min-height: 2.75rem;
  padding: 0 1.5rem;
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 9999px;
  color: #94a3b8;
  font-size: 0.875rem;
  font-weight: 600;
  white-space: nowrap;
}

.lb__nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  margin: -0.6rem 0 0.1rem;
}

.lb__pager {
  display: flex;
  align-items: center;
  gap: 0.35rem;
  margin-right: -0.75rem;
}

.lb__dots {
  display: flex;
}

.lb__dot {
  display: grid;
  place-items: center;
  width: 2.25rem;
  height: 2.75rem;
  padding: 0;
  border: 0;
  border-radius: 999px;
  background: none;
  cursor: pointer;
  -webkit-tap-highlight-color: transparent;
}

.lb__dot span {
  width: 0.5rem;
  height: 0.5rem;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.28);
  transition: transform 0.35s var(--ease-out), background-color 0.25s ease;
}

.lb__dot:hover span {
  background: rgba(255, 255, 255, 0.6);
}

.lb__dot.is-active span {
  background: #fafafa;
  transform: scale(1.4);
}

.lb__dot:focus-visible {
  outline: 2px solid #fafafa;
  outline-offset: -6px;
}

.lb__count {
  margin: 0;
  white-space: nowrap;
  color: #a3a3a3;
  font-size: 0.75rem;
  font-weight: 700;
  letter-spacing: 0.14em;
  font-variant-numeric: tabular-nums;
}

.lb__sr {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip: rect(0 0 0 0);
  white-space: nowrap;
}

@media (max-width: 640px) {
  .lb__scroller {
    padding: 1.25rem 0.75rem;
  }

  .lb__info {
    padding: 1rem 1.1rem 1.25rem;
  }

  .lb__desc {
    font-size: 0.95rem;
  }

  .lb__dots {
    display: none;
  }
}

@media (prefers-reduced-motion: reduce) {
  .lb__panel,
  .lb__frame,
  .lb__track,
  .lb__info,
  .lb__content,
  .lb__content.is-current,
  .lb__arrow,
  .lb__close,
  .lb__dot span {
    transition-duration: 0.01ms;
    transition-delay: 0s;
  }

  .lb__backdrop {
    transition-duration: 0.15s;
  }

  .lb__badge::before {
    animation: none;
  }
}
</style>
