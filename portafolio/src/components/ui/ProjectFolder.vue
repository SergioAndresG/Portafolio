<script setup lang="ts">
// Carpeta que se abre y despliega en abanico las capturas de sus proyectos
// (adaptada de un componente React de carpetas animadas, sin Tailwind).
// Con mouse se abre al pasar el cursor; con teclado, con Enter. En táctil se abre
// sola la primera vez que se ve (y con un toque), porque ahí no hay hover.
import { computed, onBeforeUnmount, onMounted, ref, useId, watch } from 'vue'

export interface FolderProject {
  id: number
  title: string
  short: string
  icon: string
  status?: string
}

const props = defineProps<{
  title: string
  gradient: string
  accent: string
  projects: FolderProject[]
  /** Proyecto abierto en el visor: su miniatura se oculta para que parezca que salió de aquí. */
  hiddenId?: number | null
  /** El visor muestra un proyecto de esta carpeta: no se cierra mientras tanto. */
  held?: boolean
}>()

const emit = defineEmits<{ select: [index: number, el: HTMLElement] }>()

const fanId = useId()
const root = ref<HTMLElement | null>(null)
const toggleButton = ref<HTMLButtonElement | null>(null)
const hovered = ref(false)
const pinned = ref(false)
const open = computed(() => hovered.value || pinned.value || Boolean(props.held))

const count = computed(() => props.projects.length)
const countLabel = computed(() => `${count.value} ${count.value === 1 ? 'proyecto' : 'proyectos'}`)
// "Bogotando, Gestor F-165, Coffe-Bike y Mi Ser": cada nombre va entero, sin partirse en el guion.
const nameParts = computed(() =>
  new Intl.ListFormat('es', { type: 'conjunction' }).formatToParts(props.projects.map((project) => project.short)),
)

// Posición en el abanico: --o separa las tarjetas, --f (de -1 a 1) las gira y --f2 baja las de los lados.
// La primera queda encima: es el proyecto más reciente.
function slotStyle(index: number) {
  const middle = (count.value - 1) / 2
  const factor = count.value > 1 ? (index - middle) / middle : 0
  return { '--i': index, '--o': index - middle, '--f': factor, '--f2': factor * factor, '--z': 10 + count.value - index }
}

// Pequeña espera al entrar y al salir: el cursor que solo pasa por encima no la abre,
// y salir un instante del borde no la cierra.
let hoverTimer: ReturnType<typeof setTimeout> | undefined

function onPointerEnter(event: PointerEvent) {
  if (event.pointerType !== 'mouse') return
  clearTimeout(hoverTimer)
  hoverTimer = setTimeout(() => (hovered.value = true), 60)
}

function onPointerLeave(event: PointerEvent) {
  if (event.pointerType !== 'mouse') return
  clearTimeout(hoverTimer)
  hoverTimer = setTimeout(() => {
    hovered.value = false
    pinned.value = false
  }, 180)
}

const toggle = () => {
  pinned.value = !pinned.value
}

function onKeydown(event: KeyboardEvent) {
  if (event.key !== 'Escape' || !open.value || props.held) return
  pinned.value = false
  hovered.value = false
  toggleButton.value?.focus()
}

// Al volver del visor con el teclado, el foco regresa a la miniatura: la carpeta sigue abierta.
function onFocusIn(event: FocusEvent) {
  const target = event.target as HTMLElement
  if (target.closest('.folder__card') && target.matches(':focus-visible')) pinned.value = true
}

function onFocusOut(event: FocusEvent) {
  const next = event.relatedTarget as Node | null
  if (props.held || !next || root.value?.contains(next)) return
  pinned.value = false
}

// Se cierra con un toque o clic fuera. Con click y no con pointerdown: deslizar para
// hacer scroll no es un toque y no debe cerrarla.
function onDocumentClick(event: MouseEvent) {
  if (props.held || root.value?.contains(event.target as Node)) return
  pinned.value = false
}

watch(pinned, (isPinned) => {
  if (isPinned) document.addEventListener('click', onDocumentClick, true)
  else document.removeEventListener('click', onDocumentClick, true)
})

// En táctil se abre sola la primera vez que se ve casi entera: un toque menos.
let viewObserver: IntersectionObserver | undefined

onMounted(() => {
  if (!window.matchMedia('(hover: none)').matches || !root.value) return
  viewObserver = new IntersectionObserver(
    ([entry]) => {
      if (!entry?.isIntersecting) return
      pinned.value = true
      viewObserver?.disconnect()
    },
    { threshold: 0.6 },
  )
  viewObserver.observe(root.value)
})

onBeforeUnmount(() => {
  clearTimeout(hoverTimer)
  viewObserver?.disconnect()
  document.removeEventListener('click', onDocumentClick, true)
})
</script>

<template>
  <article
    ref="root"
    class="folder"
    :class="{ 'is-open': open }"
    :style="{ '--folder-gradient': gradient, '--folder-accent': accent }"
    @pointerenter="onPointerEnter"
    @pointerleave="onPointerLeave"
    @focusin="onFocusIn"
    @focusout="onFocusOut"
    @keydown="onKeydown"
  >
    <span class="folder__glow" aria-hidden="true" />

    <button
      ref="toggleButton"
      type="button"
      class="folder__toggle"
      :aria-expanded="open"
      :aria-controls="fanId"
      @click="toggle"
    >
      <span class="folder__stage" aria-hidden="true">
        <span class="folder__back" />
        <span class="folder__tab" />
        <span class="folder__front" />
        <span class="folder__shine" />
      </span>
      <span class="folder__title">{{ title }}</span>
      <span class="folder__count">{{ countLabel }}</span>
      <span class="folder__names"><template v-for="(part, i) in nameParts" :key="i"><span v-if="part.type === 'element'" class="folder__name">{{ part.value }}</span><template v-else>{{ part.value }}</template></template></span>
      <span class="folder__hint" aria-hidden="true">
        <span class="folder__hint-closed">
          <span class="folder__hint-mouse">Pasa el cursor para abrir</span>
          <span class="folder__hint-touch">Toca para abrir</span>
        </span>
        <span class="folder__hint-open">
          <span class="folder__hint-mouse">Haz clic en un proyecto</span>
          <span class="folder__hint-touch">Toca un proyecto</span>
        </span>
      </span>
    </button>

    <!-- Las tarjetas van fuera del botón (no se anidan botones), entre el fondo y el frente de la carpeta. -->
    <ul :id="fanId" class="folder__fan" :aria-label="`Proyectos de ${title}`" :inert="!open">
      <li v-for="(project, index) in projects" :key="project.id" class="folder__slot" :style="slotStyle(index)">
        <button
          type="button"
          class="folder__card"
          :class="{ 'is-hidden': project.id === hiddenId }"
          :data-project-card="project.id"
          :aria-label="`Ver ${project.title}${project.status === 'in-progress' ? ' (en progreso)' : ''}`"
          @click="emit('select', index, $event.currentTarget as HTMLElement)"
        >
          <img :src="project.icon" alt="" loading="lazy" decoding="async" draggable="false">
          <span class="folder__card-title">{{ project.short }}</span>
          <span v-if="project.status === 'in-progress'" class="folder__card-status" />
        </button>
      </li>
    </ul>
  </article>
</template>

<style scoped>
.folder {
  /* Todo se mide en --u para que la carpeta y el abanico quepan en cualquier ancho. */
  --u: min(1rem, calc(100cqw / 34));
  --stage-h: calc(var(--u) * 17);
  --anchor: calc(var(--u) * 11.5);
  --card-w: calc(var(--u) * 11);
  --card-h: calc(var(--u) * 6.875);
  --pad-top: 1.5rem;
  --ease-out: cubic-bezier(0.16, 1, 0.3, 1);
  position: relative;
  isolation: isolate;
  container-type: inline-size;
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 1.25rem;
  background: #171717;
  transition: transform 0.6s var(--ease-out), border-color 0.4s ease, box-shadow 0.4s ease;
}

.folder.is-open {
  transform: translateY(-6px) rotate(-0.6deg);
  border-color: color-mix(in srgb, var(--folder-accent) 40%, transparent);
  box-shadow: 0 40px 70px -35px color-mix(in srgb, var(--folder-accent) 45%, transparent);
}

.folder__glow {
  position: absolute;
  inset: 0;
  z-index: 0;
  border-radius: inherit;
  background: radial-gradient(circle at 50% 35%, var(--folder-accent) 0%, transparent 65%);
  opacity: 0;
  transition: opacity 0.6s ease;
  pointer-events: none;
}

.folder.is-open .folder__glow {
  opacity: 0.12;
}

/* Sin z-index propio: así sus piezas se apilan con las tarjetas, que están fuera del botón. */
.folder__toggle {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 100%;
  padding: var(--pad-top) 1.5rem 1.5rem;
  border: 0;
  border-radius: inherit;
  background: none;
  color: inherit;
  font: inherit;
  text-align: center;
  cursor: pointer;
  -webkit-tap-highlight-color: transparent;
}

.folder__toggle:focus-visible {
  outline: 2px solid #fafafa;
  outline-offset: 3px;
}

/* === La carpeta === */
.folder__stage {
  position: relative;
  display: block;
  width: 100%;
  height: var(--stage-h);
}

.folder__back,
.folder__tab,
.folder__front,
.folder__shine {
  position: absolute;
  left: 50%;
  display: block;
  transform-origin: 50% 100%;
  transition: transform 0.55s var(--ease-out);
}

.folder__back {
  z-index: 1;
  top: calc(var(--anchor) - var(--u) * 5);
  width: calc(var(--u) * 15);
  height: calc(var(--u) * 10);
  margin-left: calc(var(--u) * -7.5);
  border-radius: calc(var(--u) * 0.6);
  background: var(--folder-gradient);
  filter: brightness(0.72);
}

.folder__tab {
  z-index: 1;
  top: calc(var(--anchor) - var(--u) * 6.1);
  width: calc(var(--u) * 4.6);
  height: calc(var(--u) * 1.4);
  margin-left: calc(var(--u) * -6.5);
  border-radius: calc(var(--u) * 0.45) calc(var(--u) * 0.45) 0 0;
  background: var(--folder-gradient);
  filter: brightness(0.62);
}

.folder__front,
.folder__shine {
  z-index: 30;
  top: calc(var(--anchor) - var(--u) * 3.6);
  width: calc(var(--u) * 15);
  height: calc(var(--u) * 8.6);
  margin-left: calc(var(--u) * -7.5);
  border-radius: calc(var(--u) * 0.6);
}

.folder__front {
  background: var(--folder-gradient);
  box-shadow:
    inset 0 1px 0 rgba(255, 255, 255, 0.3),
    0 18px 30px -12px rgba(0, 0, 0, 0.6);
}

.folder__shine {
  z-index: 31;
  background: linear-gradient(135deg, rgba(255, 255, 255, 0.32) 0%, transparent 55%);
}

.is-open .folder__back {
  transform: perspective(70rem) rotateX(12deg) scaleY(1.02);
}

.is-open .folder__tab {
  transform: translateY(calc(var(--u) * 0.3)) perspective(70rem) rotateX(18deg);
}

.is-open .folder__front,
.is-open .folder__shine {
  transform: perspective(70rem) rotateX(-28deg) translateY(calc(var(--u) * 0.5));
}

/* === Abanico de capturas === */
.folder__fan {
  position: absolute;
  top: var(--pad-top);
  left: 0;
  right: 0;
  height: var(--stage-h);
  margin: 0;
  padding: 0;
  list-style: none;
  pointer-events: none;
}

/* Cerrada: asoman los bordes de las capturas, como papeles dentro de la carpeta. */
.folder__slot {
  position: absolute;
  z-index: var(--z);
  left: 50%;
  top: var(--anchor);
  width: var(--card-w);
  height: var(--card-h);
  margin: calc(var(--card-h) / -2) 0 0 calc(var(--card-w) / -2);
  transform: translate(calc(var(--o) * var(--u) * 1.5), calc(var(--u) * -3.3)) rotate(calc(var(--f) * 3deg)) scale(0.6);
  transition: transform 0.35s cubic-bezier(0.4, 0, 0.2, 1);
}

/* Abierta: salen escalonadas, 40ms entre una y otra. */
.is-open .folder__slot {
  transform: translate(calc(var(--o) * var(--u) * 6.6), calc(var(--u) * -6.9 + var(--f2) * var(--u) * 0.9)) rotate(calc(var(--f) * 12deg));
  transition: transform 0.55s var(--ease-out) calc(var(--i) * 40ms);
}

.folder__slot:hover,
.folder__slot:focus-within {
  z-index: 60;
}

.folder__card {
  position: relative;
  display: block;
  width: 100%;
  height: 100%;
  padding: 0;
  overflow: hidden;
  border: 1px solid rgba(255, 255, 255, 0.14);
  border-radius: calc(var(--u) * 0.55);
  background: #0a0a0a;
  box-shadow: 0 12px 24px -10px rgba(0, 0, 0, 0.8);
  cursor: pointer;
  -webkit-tap-highlight-color: transparent;
  transition: transform 0.45s var(--ease-out), border-color 0.3s ease, box-shadow 0.3s ease;
}

.is-open .folder__card {
  pointer-events: auto;
}

.is-open .folder__card:hover,
.folder__card:focus-visible {
  transform: translateY(calc(var(--u) * -0.9)) scale(1.1);
  border-color: rgba(255, 255, 255, 0.85);
  box-shadow: 0 24px 40px -14px color-mix(in srgb, var(--folder-accent) 60%, transparent);
}

.folder__card:focus-visible {
  outline: 2px solid #fafafa;
  outline-offset: 2px;
}

/* El visor ocupa su lugar: se oculta y reaparece sin transición para que no parpadee. */
.folder__card.is-hidden {
  opacity: 0;
}

.folder__card img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center top;
}

.folder__card::after {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(to top, rgba(0, 0, 0, 0.88) 0%, rgba(0, 0, 0, 0.15) 55%, transparent 100%);
  pointer-events: none;
}

.folder__card-title {
  position: absolute;
  z-index: 1;
  right: calc(var(--u) * 0.6);
  bottom: calc(var(--u) * 0.45);
  left: calc(var(--u) * 0.6);
  overflow: hidden;
  color: #fff;
  font-size: max(0.75rem, calc(var(--u) * 0.8));
  font-weight: 700;
  line-height: 1.2;
  text-align: left;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.folder__card-status {
  position: absolute;
  z-index: 1;
  top: calc(var(--u) * 0.5);
  right: calc(var(--u) * 0.5);
  width: 0.5rem;
  height: 0.5rem;
  border-radius: 50%;
  background: #f59e0b;
  box-shadow: 0 0 0 3px rgba(245, 158, 11, 0.3);
}

/* === Textos === */
.folder__title,
.folder__count,
.folder__names,
.folder__hint {
  position: relative;
  z-index: 2;
}

.folder__title {
  margin-top: 0.75rem;
  color: #fafafa;
  font-size: 1.375rem;
  font-weight: 700;
  letter-spacing: -0.01em;
}

.folder__count {
  margin-top: 0.15rem;
  color: #a3a3a3;
  font-size: 0.875rem;
  font-weight: 600;
}

.folder__names {
  max-width: 32ch;
  margin-top: 0.6rem;
  color: #cbd5e1;
  font-size: 0.875rem;
  line-height: 1.5;
  text-wrap: balance;
}

.folder__name {
  white-space: nowrap;
}

.folder__hint {
  margin-top: 1rem;
  color: #737373;
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.12em;
  text-transform: uppercase;
}

.folder__hint-open,
.is-open .folder__hint-closed {
  display: none;
}

.is-open .folder__hint-open {
  display: inline;
  color: #a3a3a3;
}

.folder__hint-touch {
  display: none;
}

@media (hover: none), (pointer: coarse) {
  .folder__hint-mouse {
    display: none;
  }

  .folder__hint-touch {
    display: inline;
  }
}

@media (prefers-reduced-motion: reduce) {
  .folder,
  .folder__back,
  .folder__tab,
  .folder__front,
  .folder__shine,
  .folder__slot,
  .is-open .folder__slot,
  .folder__card {
    transition-duration: 0.01ms;
    transition-delay: 0s;
  }

  .folder.is-open {
    transform: none;
  }
}
</style>
