<script setup lang="ts" generic="T">
/* ── CurvedCarousel ───────────────────────────────────────────────
 * Carrusel 3D curvo, inspirado en "Scroll Tilted Grid" / TiltedGridHero:
 * las diapositivas viven en el interior de un cilindro visto desde dentro.
 * La del centro queda plana y de frente (legible e interactiva); las vecinas
 * se curvan hacia quien mira y se desvanecen en los bordes.
 *
 * El hero original es decorativo (auto-scroll, aria-hidden). Aquí hay texto
 * que leer, así que el carrusel:
 *   - nunca avanza solo: se mueve únicamente cuando el usuario lo pide;
 *   - se navega con botones, teclado (← →), clic en las vecinas, arrastre o
 *     swipe y gesto horizontal de trackpad. El arrastre nunca es la única vía
 *     (WCAG 2.5.7) y no secuestra el scroll vertical en móvil;
 *   - respeta prefers-reduced-motion.
 *
 * Toda la geometría es CSS (variables + unidades cqw). JS solo mueve un
 * número, --cc-pos: la posición continua del carrusel. Cada diapositiva
 * calcula su desfase (i - pos) y gira alrededor del eje del cilindro, así que
 * arrastre, muelle y cualquier indicador externo (p. ej. una línea de tiempo
 * en el slot "before") comparten la misma fuente de verdad.
 *
 * Personalización desde el padre (todas opcionales):
 *   --cc-slide-w    ancho de cada diapositiva    min(600px, 84cqw)
 *   --cc-gap-ratio  hueco, en anchos de tarjeta  0.06
 *   --cc-step       radianes entre vecinas       0.6 (~34°)
 *   --cc-camera     distancia de cámara, radios  1.6
 *   --cc-fade       desvanecido en cada borde    10%
 *   --cc-pad-y      aire vertical del escenario  2.5rem
 *   --cc-dim        opacidad perdida por paso    0.5
 * ─────────────────────────────────────────────────────────────── */
import { computed, nextTick, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import { FontAwesomeIcon } from '@fortawesome/vue-fontawesome'
import { faChevronLeft, faChevronRight } from '@fortawesome/free-solid-svg-icons'

const props = withDefaults(
  defineProps<{
    items: T[]
    /** Índice de la diapositiva activa (v-model). */
    modelValue?: number
    /** Nombre accesible del carrusel. */
    label?: string
    prevLabel?: string
    nextLabel?: string
    /** Texto con el que se anuncia una diapositiva al llegar a ella. */
    itemLabel?: (item: T, index: number) => string
  }>(),
  {
    modelValue: 0,
    label: 'Carrusel',
    prevLabel: 'Anterior',
    nextLabel: 'Siguiente',
  },
)

const emit = defineEmits<{ 'update:modelValue': [index: number] }>()

const count = computed(() => props.items.length)
const lastIndex = computed(() => Math.max(count.value - 1, 0))
const clampIndex = (i: number) => Math.min(Math.max(Math.round(i), 0), lastIndex.value)
const pad = (n: number) => String(n).padStart(2, '0')

const active = ref(clampIndex(props.modelValue))
const isDragging = ref(false)
const announcement = ref('')

const rootEl = ref<HTMLElement | null>(null)
const viewportEl = ref<HTMLElement | null>(null)
const trackEl = ref<HTMLElement | null>(null)
const slideEls: (HTMLElement | null)[] = []
const setSlideRef = (el: unknown, i: number) => {
  slideEls[i] = el instanceof HTMLElement ? el : null
}

/* ── movimiento: un muelle sobre una sola variable ─────────────── */

// Casi crítico (ζ ≈ 0.9): llega rápido y se asienta sin rebotar.
const STIFFNESS = 190
const DAMPING = 25
const MAX_VELOCITY = 14 // diapositivas por segundo

let pos = active.value // posición continua, en diapositivas
let vel = 0
let target = active.value
let frame = 0
let lastTime = 0
let reducedMotion = false

// Vue no enlaza --cc-pos en la plantilla (un re-render lo pisaría):
// se escribe solo desde aquí.
function paint() {
  rootEl.value?.style.setProperty('--cc-pos', String(Math.round(pos * 10000) / 10000))
}

function stopMotion() {
  if (frame) cancelAnimationFrame(frame)
  frame = 0
}

function tick(now: number) {
  let dt = Math.min(Math.max((now - lastTime) / 1000, 0), 1 / 15)
  lastTime = now
  while (dt > 0) {
    const h = Math.min(dt, 1 / 240)
    vel += (-STIFFNESS * (pos - target) - DAMPING * vel) * h
    pos += vel * h
    dt -= h
  }
  if (Math.abs(pos - target) < 5e-4 && Math.abs(vel) < 1e-2) {
    pos = target
    vel = 0
    frame = 0
    paint()
    return
  }
  paint()
  frame = requestAnimationFrame(tick)
}

function animateTo(index: number, velocity = vel) {
  target = index
  vel = Math.max(-MAX_VELOCITY, Math.min(MAX_VELOCITY, velocity))
  if (reducedMotion) {
    stopMotion()
    pos = target
    vel = 0
    paint()
    return
  }
  if (!frame) {
    lastTime = performance.now()
    frame = requestAnimationFrame(tick)
  }
}

/* ── navegación ────────────────────────────────────────────────── */

let focusFollows = false

function announce(i: number) {
  const name = props.itemLabel?.(props.items[i], i)
  announcement.value = `${name ? `${name}. ` : ''}${i + 1} de ${count.value}`
}

function go(index: number, velocity?: number) {
  const next = clampIndex(index)
  if (next !== active.value) {
    // Si el foco estaba dentro de la diapositiva que se va (que pasará a ser
    // inert), lo llevamos a la nueva en vez de dejarlo perdido en <body>.
    const leaving = slideEls[active.value]
    focusFollows = !!leaving && leaving.contains(document.activeElement)
    active.value = next
    emit('update:modelValue', next)
    announce(next)
  }
  animateTo(next, velocity ?? vel)
}

watch(active, async (i) => {
  if (!focusFollows) return
  focusFollows = false
  await nextTick()
  slideEls[i]?.focus({ preventScroll: true })
})

watch(
  () => props.modelValue,
  (value) => {
    if (clampIndex(value) !== active.value) go(value)
  },
)

watch(lastIndex, (max) => {
  if (active.value > max) go(max)
})

function onKeydown(e: KeyboardEvent) {
  if (e.defaultPrevented || e.altKey || e.ctrlKey || e.metaKey || e.shiftKey) return
  const dir = e.key === 'ArrowRight' ? 1 : e.key === 'ArrowLeft' ? -1 : 0
  if (!dir) return
  const el = e.target as HTMLElement
  if (el.closest('input, textarea, select, [contenteditable]')) return
  e.preventDefault()
  go(active.value + dir)
  // Un selector externo (data-cc-index) se comporta como pestañas: el foco
  // acompaña a la diapositiva activa.
  if (el.hasAttribute('data-cc-index')) {
    nextTick(() => {
      rootEl.value?.querySelector<HTMLElement>(`[data-cc-index="${active.value}"]`)?.focus()
    })
  }
}

/* ── arrastre / swipe ──────────────────────────────────────────── */

const DRAG_THRESHOLD = 6 // px antes de decidir si el gesto es horizontal

interface Gesture {
  id: number
  x0: number
  y0: number
  pos0: number
  pitch: number // px que hay que arrastrar para avanzar una diapositiva
  dragging: boolean
  caught: boolean // se tocó con el carrusel en movimiento
  samples: { t: number; x: number }[]
}

let gesture: Gesture | null = null
let suppressClick = false

function pitchPx() {
  const width = slideEls[active.value]?.offsetWidth || viewportEl.value?.clientWidth || 1
  const gap = trackEl.value
    ? parseFloat(getComputedStyle(trackEl.value).getPropertyValue('--_cc-gap'))
    : NaN
  return width * (1 + (Number.isFinite(gap) ? gap : 0))
}

// Más allá de los extremos el carrusel cede cada vez menos (máx. ~1/3).
const resist = (over: number) => (0.5 * over) / (1 + 1.5 * over)
function rubberBand(p: number) {
  if (p < 0) return -resist(-p)
  if (p > lastIndex.value) return lastIndex.value + resist(p - lastIndex.value)
  return p
}

function releaseVelocity(g: Gesture, now: number) {
  const recent = g.samples.filter((s) => now - s.t <= 100)
  if (recent.length < 2) return 0
  const first = recent[0]
  const last = recent[recent.length - 1]
  const dt = last.t - first.t
  return dt > 0 ? (last.x - first.x) / dt : 0 // px/ms, + = hacia la derecha
}

function endGesture(g: Gesture) {
  gesture = null
  isDragging.value = false
  if (viewportEl.value?.hasPointerCapture?.(g.id)) viewportEl.value.releasePointerCapture(g.id)
}

function onPointerDown(e: PointerEvent) {
  if (gesture || !e.isPrimary || count.value < 2) return
  if (e.pointerType === 'mouse' && e.button !== 0) return
  // Tocar un carrusel en movimiento lo detiene ahí mismo (animación interrumpible).
  const caught = frame !== 0
  if (caught) stopMotion()
  gesture = {
    id: e.pointerId,
    x0: e.clientX,
    y0: e.clientY,
    pos0: pos,
    pitch: pitchPx(),
    dragging: false,
    caught,
    samples: [{ t: e.timeStamp, x: e.clientX }],
  }
}

function onPointerMove(e: PointerEvent) {
  const g = gesture
  if (!g || e.pointerId !== g.id) return
  const dx = e.clientX - g.x0
  const dy = e.clientY - g.y0
  if (!g.dragging) {
    if (Math.abs(dx) < DRAG_THRESHOLD && Math.abs(dy) < DRAG_THRESHOLD) return
    if (Math.abs(dy) >= Math.abs(dx)) {
      // Gesto vertical: es scroll (o selección de texto), no es nuestro.
      endGesture(g)
      if (g.caught) animateTo(target)
      return
    }
    g.dragging = true
    isDragging.value = true
    viewportEl.value?.setPointerCapture?.(e.pointerId)
    window.getSelection()?.removeAllRanges()
  }
  pos = rubberBand(g.pos0 - dx / g.pitch)
  paint()
  g.samples.push({ t: e.timeStamp, x: e.clientX })
  if (g.samples.length > 12) g.samples.shift()
}

function onPointerUp(e: PointerEvent) {
  const g = gesture
  if (!g || e.pointerId !== g.id) return
  endGesture(g)
  if (!g.dragging) {
    if (g.caught) animateTo(target)
    return
  }
  const v = releaseVelocity(g, e.timeStamp)
  const slidesPerSecond = (-v * 1000) / g.pitch
  // Proyecta la inercia del gesto; un "flick" corto pero decidido también avanza.
  let next = Math.round(pos + slidesPerSecond * 0.12)
  const start = Math.round(g.pos0)
  if (next === start && Math.abs(v) > 0.35) next = start + (v < 0 ? 1 : -1)
  // El clic que sigue a un arrastre no debe activar nada de lo que hay debajo.
  suppressClick = true
  setTimeout(() => {
    suppressClick = false
  })
  go(next, slidesPerSecond)
}

function onPointerCancel(e: PointerEvent) {
  const g = gesture
  if (!g || e.pointerId !== g.id) return
  endGesture(g)
  if (g.dragging) go(Math.round(pos), 0)
  else if (g.caught) animateTo(target)
}

function onClickCapture(e: MouseEvent) {
  if (!suppressClick) return
  suppressClick = false
  e.preventDefault()
  e.stopImmediatePropagation()
}

// Las vecinas son inert (no reciben clics): un clic a un lado de la tarjeta
// activa lleva a la diapositiva que asoma por ese lado.
function onViewportClick(e: MouseEvent) {
  if (e.defaultPrevented) return
  const slide = slideEls[active.value]
  if (!slide || slide.contains(e.target as Node)) return
  const rect = slide.getBoundingClientRect()
  if (e.clientX < rect.left) go(active.value - 1)
  else if (e.clientX > rect.right) go(active.value + 1)
}

/* ── trackpad: deslizamiento horizontal con dos dedos ──────────── */

let wheelAccum = 0
let wheelLocked = false
let wheelTimer: number | undefined

function onWheel(e: WheelEvent) {
  // Solo gestos claramente horizontales; ctrlKey es el pellizco de zoom.
  if (e.ctrlKey || Math.abs(e.deltaX) <= Math.abs(e.deltaY)) return
  e.preventDefault() // evita también el "atrás" del navegador al deslizar
  const unit = e.deltaMode === 1 ? 16 : e.deltaMode === 2 ? (viewportEl.value?.clientWidth ?? 800) : 1
  wheelAccum += e.deltaX * unit
  window.clearTimeout(wheelTimer)
  // La inercia del trackpad sigue mandando eventos: un gesto = un paso.
  wheelTimer = window.setTimeout(() => {
    wheelAccum = 0
    wheelLocked = false
  }, 180)
  if (!wheelLocked && Math.abs(wheelAccum) >= 45) {
    wheelLocked = true
    go(active.value + Math.sign(wheelAccum))
  }
}

/* ── ciclo de vida ─────────────────────────────────────────────── */

let motionQuery: MediaQueryList | null = null
function syncMotion() {
  reducedMotion = !!motionQuery?.matches
  if (reducedMotion && frame) {
    stopMotion()
    pos = target
    vel = 0
    paint()
  }
}

/**
 * Entrada opcional: coloca el carrusel `from` diapositivas antes de la activa
 * y lo deja girar hasta ella. Comunica de un vistazo que el contenido se
 * desplaza en horizontal. No hace nada con movimiento reducido.
 */
function intro(from = -0.6) {
  if (reducedMotion || gesture || count.value < 2) return
  stopMotion()
  pos = active.value + from
  vel = 0
  paint()
  animateTo(active.value, 0)
}

onMounted(() => {
  paint()
  motionQuery = window.matchMedia('(prefers-reduced-motion: reduce)')
  syncMotion()
  motionQuery.addEventListener('change', syncMotion)
  // No pasivo: hay que poder cancelar el gesto horizontal del trackpad.
  viewportEl.value?.addEventListener('wheel', onWheel, { passive: false })
})

onBeforeUnmount(() => {
  stopMotion()
  motionQuery?.removeEventListener('change', syncMotion)
  viewportEl.value?.removeEventListener('wheel', onWheel)
  window.clearTimeout(wheelTimer)
})

defineExpose({ go, intro })
</script>

<template>
  <div
    ref="rootEl"
    class="cc"
    :class="{ 'is-dragging': isDragging }"
    role="region"
    aria-roledescription="carrusel"
    :aria-label="label"
    @keydown="onKeydown"
  >
    <slot name="before" :active="active" :count="count" :go="go" />

    <div
      ref="viewportEl"
      class="cc-viewport"
      @pointerdown="onPointerDown"
      @pointermove="onPointerMove"
      @pointerup="onPointerUp"
      @pointercancel="onPointerCancel"
      @click.capture="onClickCapture"
      @click="onViewportClick"
      @dragstart.prevent
    >
      <div ref="trackEl" class="cc-track">
        <div
          v-for="(item, i) in items"
          :key="i"
          :ref="(el) => setSlideRef(el, i)"
          class="cc-slide"
          :class="{ 'is-active': i === active }"
          :style="{ '--cc-i': i }"
          role="group"
          aria-roledescription="diapositiva"
          :aria-label="`${i + 1} de ${count}`"
          :inert="i !== active"
          tabindex="-1"
        >
          <slot :item="item" :index="i" :active="i === active" />
        </div>
      </div>
    </div>

    <div class="cc-controls">
      <button
        type="button"
        class="cc-btn cc-btn--prev"
        :aria-label="prevLabel"
        :aria-disabled="active === 0"
        @click="go(active - 1)"
      >
        <FontAwesomeIcon :icon="faChevronLeft" />
      </button>
      <p class="cc-counter" aria-hidden="true">
        <span class="cc-counter__now">{{ pad(active + 1) }}</span> / {{ pad(count) }}
      </p>
      <button
        type="button"
        class="cc-btn cc-btn--next"
        :aria-label="nextLabel"
        :aria-disabled="active === lastIndex"
        @click="go(active + 1)"
      >
        <FontAwesomeIcon :icon="faChevronRight" />
      </button>
    </div>

    <p class="cc-sr-only" aria-live="polite" aria-atomic="true">{{ announcement }}</p>
  </div>
</template>

<style scoped>
.cc {
  --cc-pos: 0; /* lo escribe paint(); este valor solo cubre el primer render */
  position: relative;
  container-type: inline-size;
}

/* === ESCENARIO ===
 * La máscara desvanece las diapositivas en los bordes, como en el hero
 * original. Recorta todo lo que sale de la caja, de ahí el padding vertical:
 * deja sitio a las vecinas, que crecen al acercarse a la cámara. */
.cc-viewport {
  --_cc-fade: var(--cc-fade, 10%);
  position: relative;
  padding-block: var(--cc-pad-y, 2.5rem);
  cursor: grab;
  /* El navegador conserva el scroll vertical y el zoom; el gesto horizontal es nuestro. */
  touch-action: pan-y pinch-zoom;
  -webkit-mask-image: linear-gradient(90deg, transparent, #000 var(--_cc-fade), #000 calc(100% - var(--_cc-fade)), transparent);
  mask-image: linear-gradient(90deg, transparent, #000 var(--_cc-fade), #000 calc(100% - var(--_cc-fade)), transparent);
}

.cc.is-dragging .cc-viewport {
  cursor: grabbing;
  -webkit-user-select: none;
  user-select: none;
}

/* Todas las diapositivas comparten la misma celda: la altura del escenario
 * es la de la más alta y todas se estiran a ella. */
.cc-track {
  --_cc-w: var(--cc-slide-w, min(600px, 84cqw));
  --_cc-gap: var(--cc-gap-ratio, 0.06);
  --_cc-step: var(--cc-step, 0.6);
  /* Radio que separa dos vecinas exactamente un ancho + hueco sobre el arco. */
  --_cc-radius: calc(var(--_cc-w) * (1 + var(--_cc-gap)) / var(--_cc-step));
  display: grid;
  justify-items: center;
  perspective: calc(var(--_cc-radius) * var(--cc-camera, 1.6));
  perspective-origin: 50% 50%;
}

/* Hacia la cámara hasta el eje del cilindro, giro, y de vuelta: la
 * diapositiva queda sobre la pared interior, en el ángulo de su desfase.
 * Las del lado derecho giran hacia el centro y se acercan, como en una
 * pantalla curva. */
.cc-slide {
  --_cc-off: calc(var(--cc-i) - var(--cc-pos));
  --_cc-dist: max(var(--_cc-off), -1 * var(--_cc-off));
  grid-area: 1 / 1;
  display: grid;
  width: var(--_cc-w);
  transform:
    translateZ(var(--_cc-radius))
    rotateY(calc(clamp(-2, var(--_cc-off), 2) * var(--_cc-step) * -1rad))
    translateZ(calc(var(--_cc-radius) * -1));
  opacity: clamp(0, 1 - var(--_cc-dist) * var(--cc-dim, 0.5), 1);
  z-index: calc(100 - var(--_cc-dist) * 10);
  outline: none;
  will-change: transform, opacity;
}

.cc-slide > :slotted(*) {
  min-width: 0;
}

.cc-slide:not(.is-active) {
  pointer-events: none;
}

.cc-slide:focus-visible {
  outline: 2px solid var(--cc-accent, #44a2ff);
  outline-offset: 6px;
  border-radius: 1.4rem;
}

/* === CONTROLES === */
.cc-controls {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1rem;
  margin-top: 0.25rem;
}

/* Blanco y negro como el botón de Proyectos: al pasar el cursor un círculo
 * blanco crece desde el centro, la flecha pasa a negro y avanza hacia su lado. */
.cc-btn {
  --cc-btn-ease: cubic-bezier(0.4, 0, 0.2, 1);
  position: relative;
  isolation: isolate;
  overflow: hidden;
  display: grid;
  place-items: center;
  inline-size: 3rem; /* 48px: cómodo en táctil */
  block-size: 3rem;
  padding: 0;
  border-radius: 999px;
  border: 1px solid rgba(255, 255, 255, 0.2);
  background: #0a0a0a;
  color: #fafafa;
  font-size: 1rem;
  cursor: pointer;
  touch-action: manipulation;
  -webkit-tap-highlight-color: transparent;
  transition:
    color 0.3s var(--cc-btn-ease),
    border-color 0.3s var(--cc-btn-ease),
    transform 0.15s ease;
}

.cc-btn::before {
  content: '';
  position: absolute;
  inset: 0;
  z-index: -1;
  border-radius: inherit;
  background: #fafafa;
  transform: scale(0);
  transition: transform 0.3s var(--cc-btn-ease);
}

.cc-btn > svg {
  transition: transform 0.3s var(--cc-btn-ease);
}

/* Solo con hover real: en táctil el relleno se quedaría pegado tras el toque. */
@media (hover: hover) {
  .cc-btn:hover:not([aria-disabled='true']) {
    border-color: #fafafa;
    color: #0a0a0a;
  }

  .cc-btn:hover:not([aria-disabled='true'])::before {
    transform: scale(1);
  }

  .cc-btn--prev:hover:not([aria-disabled='true']) > svg {
    transform: translateX(-3px);
  }

  .cc-btn--next:hover:not([aria-disabled='true']) > svg {
    transform: translateX(3px);
  }
}

.cc-btn:active:not([aria-disabled='true']) {
  transform: scale(0.94);
}

.cc-btn:focus-visible {
  outline: 2px solid #fafafa;
  outline-offset: 3px;
}

.cc-btn[aria-disabled='true'] {
  opacity: 0.35;
  cursor: not-allowed;
}

.cc-counter {
  margin: 0;
  min-inline-size: 5.5ch;
  text-align: center;
  color: #a3a3a3;
  font-size: 0.875rem;
  font-variant-numeric: tabular-nums;
  letter-spacing: 0.08em;
}

.cc-counter__now {
  color: #fafafa;
  font-weight: 600;
}

.cc-sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0 0 0 0);
  white-space: nowrap;
  border: 0;
}

@media (prefers-reduced-motion: reduce) {
  .cc-btn {
    transition: none;
  }
}

@media (prefers-reduced-motion: reduce) {
  .cc-btn,
  .cc-btn::before,
  .cc-btn > svg {
    transition: none;
  }
}
</style>
