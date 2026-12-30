<script setup lang="ts">
import { onBeforeUnmount, onMounted, reactive, ref } from 'vue'
import { FontAwesomeIcon } from '@fortawesome/vue-fontawesome'
import {
  faCalendarDays,
  faCheck,
  faLocationDot,
} from '@fortawesome/free-solid-svg-icons'
import CardContainer from './ui/card-3d/CardContainer.vue'
import CardBody from './ui/card-3d/CardBody.vue'
import CardItem from './ui/card-3d/CardItem.vue'
import { useRevealOnScroll } from '../composables/useRevealOnScroll'

interface Experience {
  position: string
  company: string
  /** Nombre corto para la línea de tiempo. */
  short: string
  location: string
  period: string
  typeLabel: string
  logo: string
  description: string
  achievements: string[]
  technologies: string[]
}

const sectionRef = ref<HTMLElement | null>(null)
const { isVisible: ExperienceVisible } = useRevealOnScroll(sectionRef)

// Logos locales: el dominio que alojaba el del SENA (senaterritorium.com) dejó de existir.
const senaLogo = new URL('../assets/images/sena.svg', import.meta.url).href
const agroservicesLogo = new URL('../assets/images/agroservices.png', import.meta.url).href

// En orden cronológico; la sección las muestra de la más reciente a la más antigua.
const experiences: Experience[] = [
  {
    position: 'Desarrollador de Software',
    company: 'SENA - Centro de Biotecnología Agropecuaria',
    short: 'SENA · CBA',
    location: 'Mosquera, Cundinamarca, Colombia',
    period: '04/2025 - 10/2025',
    typeLabel: 'Presencial',
    logo: senaLogo,
    description: 'Desarrollé 2 sistemas de automatización para procesos administrativos del SENA, y una solución web reduciendo tiempos operativos.',
    achievements: [
      'Sistema F-165: Plataforma full-stack con autenticación JWT, firma digital con Canvas y generación de documentos (.xlsx).',
      'Arquitectura: escalable con FastAPI, Vue.js 3 y MySQL.',
      'RPA Inscripciones: Bot de Selenium que reduce tiempo en registro de aprendices dentro de la plataforma APE.',
      'Extractor de Empresas: Web scraping con validación de datos y generación automática de reportes Excel.',
    ],
    technologies: ['Vue.js', 'FastAPI', 'Python', 'Selenium', 'MySQL', 'JWT'],
  },
  {
    position: 'Desarrollador Full Stack Junior',
    company: 'AGROSERVICES P&D SAS',
    short: 'Agroservices',
    location: 'Madrid, Cundinamarca, Colombia',
    period: '10/2025 - 06/2026',
    typeLabel: 'Proyecto',
    logo: agroservicesLogo,
    description: 'Participación en proyectos de desarrollo, mantenimiento, automatización y despliegue de software como Desarrollador Full Stack Junior, bajo modalidad de proyectos prácticos y apoyo técnico.',
    achievements: [
      'Frontend: interfaces con HTML, CSS, JavaScript, Vue.js y React, consumo de APIs y manejo de formularios; uso inicial de TypeScript.',
      'Backend: APIs REST con Python y mantenimiento de servicios en Java.',
      'Bases de datos: operaciones CRUD sobre MySQL.',
      'Despliegue: frontend en Vercel y backend en Railway, separación de entornos y uso básico de Docker.',
    ],
    technologies: ['Vue.js', 'React', 'TypeScript', 'Python', 'Java', 'MySQL', 'Docker', 'Git'],
  },
  {
    position: 'Desarrollador Full Stack',
    company: 'SENA - Dirección General',
    short: 'SENA · Dirección General',
    location: 'Bogotá D.C., Colombia',
    period: '02/2026 - Actualidad',
    typeLabel: 'Híbrido',
    logo: senaLogo,
    description: 'Desarrollador Full Stack a cargo principalmente del frontend del proyecto SIIES (arquitectura de microfrontends federados), con apoyo en backend.',
    achievements: [
      'Frontend: responsable principal de su desarrollo y mantenimiento.',
      'Microfrontends: integración y documentación del proceso de paso a producción con la aplicación host (frontend federado).',
      'Dashboards: visualización dinámica de las metas del SENA a nivel nacional.',
      'Diseño y backend: wireframes para nuevas vistas y apoyo puntual en tareas de backend.',
    ],
    technologies: ['Vue.js', 'Nuxt', 'Python', 'FastAPI', 'PostgreSQL', 'Microfrontends'],
  },
]

// Logo y color de marca de cada tecnología: los mismos que en la sección Stack.
const devicon = (path: string) => `https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/${path}`
const TECH: Record<string, { icon?: string; color: string }> = {
  'Vue.js': { icon: devicon('vuejs/vuejs-original.svg'), color: '#42b883' },
  Nuxt: { icon: devicon('nuxtjs/nuxtjs-original.svg'), color: '#00dc82' },
  React: { icon: devicon('react/react-original.svg'), color: '#61dafb' },
  TypeScript: { icon: devicon('typescript/typescript-original.svg'), color: '#3178c6' },
  Python: { icon: devicon('python/python-original.svg'), color: '#4b8bbe' },
  FastAPI: { icon: devicon('fastapi/fastapi-original.svg'), color: '#14b8a6' },
  Java: { icon: devicon('java/java-original.svg'), color: '#f89820' },
  PHP: { icon: devicon('php/php-original.svg'), color: '#777bb4' },
  Selenium: { icon: devicon('selenium/selenium-original.svg'), color: '#43b02a' },
  MySQL: { icon: devicon('mysql/mysql-original.svg'), color: '#4f9cc8' },
  PostgreSQL: { icon: devicon('postgresql/postgresql-original.svg'), color: '#5b8fc7' },
  Docker: { icon: devicon('docker/docker-original.svg'), color: '#2496ed' },
  Git: { icon: devicon('git/git-original.svg'), color: '#f05032' },
  // Sin logo en devicon: un punto con su color.
  JWT: { color: '#d63aff' },
  Microfrontends: { color: '#44a2ff' },
}
const techInfo = (name: string) => TECH[name] ?? { color: '#a3a3a3' }

/** "Frontend: interfaces…" → ['Frontend', 'Interfaces…']; sin título → ['', texto]. */
function splitLead(text: string): [string, string] {
  const i = text.indexOf(':')
  if (i <= 0 || i > 40) return ['', text]
  const body = text.slice(i + 1).trim()
  return [text.slice(0, i), body.charAt(0).toUpperCase() + body.slice(1)]
}

const isCurrent = (exp: Experience) => exp.period.includes('Actualidad')

/** "04/2025 - 10/2025" → { start: '04/2025', end: '10/2025' } */
function splitPeriod(period: string) {
  const [start = '', end = ''] = period.split('-').map((part) => part.trim())
  return { start, end }
}

/** "04/2025" → "2025-04", para <time datetime>. */
function toISO(date: string) {
  const [month, year] = date.split('/')
  return month && year ? `${year}-${month}` : undefined
}

/** Duración contada como en LinkedIn (meses inclusive): 04/2025 – 10/2025 → "7 meses". */
function duration(exp: Experience) {
  const { start, end } = splitPeriod(exp.period)
  const toMonths = (date: string) => {
    const [month = 1, year = 0] = date.split('/').map(Number)
    return year * 12 + month - 1
  }
  const now = new Date()
  const last = isCurrent(exp) ? now.getFullYear() * 12 + now.getMonth() : toMonths(end)
  const total = Math.max(1, last - toMonths(start) + 1)
  const years = Math.floor(total / 12)
  const months = total % 12
  const parts: string[] = []
  if (years) parts.push(`${years} ${years === 1 ? 'año' : 'años'}`)
  if (months) parts.push(`${months} ${months === 1 ? 'mes' : 'meses'}`)
  return parts.join(' y ')
}

// === Mazo de tarjetas ===
// Arriba la experiencia actual; al bajar se va hacia atrás en el tiempo. Cada tarjeta
// se queda fija bajo el menú y la siguiente sube y se apila encima; las de atrás se
// hunden un poco (escala, giro y sombra) para que se lea la profundidad.
const ordered = [...experiences].reverse()

// Medidas en rem, las mismas del CSS (--xp-stick y --xp-peek). El espacio entre
// tarjetas (--xp-gap) depende del alto de la pantalla: se lee del CSS ya calculado.
const STICK = 6
const PEEK = 1.25

const stageRef = ref<HTMLElement | null>(null)
const items: HTMLElement[] = []
const setItem = (el: unknown, i: number) => {
  if (el) items[i] = el as HTMLElement
}

const active = ref(0)
// Si una tarjeta no cabe en la pantalla bajo el menú (móvil), no se apila: se leería cortada.
const flat = ref(false)
const shown = reactive(ordered.map(() => false))

let heights: number[] = []
let sticks: number[] = []
let gap = 0
let metricsDirty = true
let frame = 0
const rem = () => parseFloat(getComputedStyle(document.documentElement).fontSize) || 16
const clamp01 = (value: number) => Math.min(1, Math.max(0, value))
const prefersReducedMotion = () => window.matchMedia('(prefers-reduced-motion: reduce)').matches

// Todas las tarjetas con el alto de la más alta: así el mazo queda parejo.
function measure() {
  const stage = stageRef.value
  if (!stage || !items.length) return
  stage.style.setProperty('--xp-card-h', 'auto')
  const natural = items.map((el) => el.offsetHeight)
  const tallest = Math.max(...natural)
  flat.value = tallest + (STICK + PEEK * (items.length - 1)) * rem() + 16 > window.innerHeight
  stage.style.setProperty('--xp-card-h', flat.value ? 'auto' : `${tallest}px`)
  heights = flat.value ? natural : natural.map(() => tallest)
  metricsDirty = true
  schedule()
}

// Dónde se fija cada tarjeta y cuánto espacio las separa, tal como quedó en el CSS.
function refreshMetrics() {
  if (!metricsDirty || flat.value || !items.length) return
  sticks = items.map((el) => parseFloat(getComputedStyle(el).top) || 0)
  gap = parseFloat(getComputedStyle(items[0]).marginBottom) || 0
  metricsDirty = false
}

// Posición de scroll en que la tarjeta i queda arriba del mazo.
function stackedAt(i: number) {
  const deck = items[0].parentElement as HTMLElement
  let offset = 0
  for (let j = 0; j < i; j++) offset += heights[j] + gap
  return deck.getBoundingClientRect().top + window.scrollY + offset - sticks[i]
}

function setProgress(current: number, value: number) {
  active.value = current
  stageRef.value?.style.setProperty('--xp-progress', value.toFixed(4))
}

function update() {
  frame = 0
  const n = items.length
  if (!n) return

  if (flat.value) {
    // En lista: activa la más cercana al centro de la pantalla.
    let best = 0
    let bestDistance = Infinity
    items.forEach((el, i) => {
      const box = el.getBoundingClientRect()
      const distance = Math.abs(box.top + box.height / 2 - window.innerHeight / 2)
      if (distance < bestDistance) {
        bestDistance = distance
        best = i
      }
      el.style.setProperty('--depth', '0')
    })
    setProgress(best, n > 1 ? best / (n - 1) : 0)
    return
  }

  refreshMetrics()
  // arrival[i]: 0 cuando la tarjeta i llega al borde inferior de la anterior, 1 cuando ya se
  // apiló. Mientras sube por el espacio que las separa, la de arriba sigue intacta: da
  // tiempo de leerla antes de que la tapen.
  const arrival = items.map((el, i) => {
    if (i === 0) return 1
    const travel = Math.max(1, heights[i - 1] - (sticks[i] - sticks[i - 1]))
    return clamp01(1 - (el.getBoundingClientRect().top - sticks[i]) / travel)
  })

  let current = 0
  for (let i = 1; i < n; i++) if (arrival[i] >= 0.5) current = i
  // Profundidad: cuántas tarjetas (o partes de ellas) tiene encima.
  items.forEach((el, i) => {
    let depth = 0
    for (let j = i + 1; j < n; j++) depth += arrival[j]
    el.style.setProperty('--depth', depth.toFixed(3))
  })
  // La línea de tiempo avanza con el scroll, también mientras se lee una tarjeta.
  const start = stackedAt(0)
  const end = stackedAt(n - 1)
  setProgress(current, end > start ? clamp01((window.scrollY - start) / (end - start)) : 0)
}

const schedule = () => {
  if (!frame) frame = requestAnimationFrame(update)
}

// La línea de tiempo lleva a cada experiencia: hasta el punto en que su tarjeta queda arriba del mazo.
function goTo(i: number) {
  const el = items[i]
  if (!el) return
  refreshMetrics()
  const target = flat.value ? el.getBoundingClientRect().top + window.scrollY - STICK * rem() : stackedAt(i)
  window.scrollTo({ top: Math.max(0, Math.round(target)), behavior: prefersReducedMotion() ? 'instant' : 'smooth' })
}

let revealObserver: IntersectionObserver | undefined
let resizeObserver: ResizeObserver | undefined

onMounted(() => {
  // Cada tarjeta entra con un fundido la primera vez que aparece.
  revealObserver = new IntersectionObserver(
    (entries) => {
      for (const entry of entries) {
        if (!entry.isIntersecting) continue
        const i = items.indexOf(entry.target as HTMLElement)
        if (i >= 0) shown[i] = true
        revealObserver?.unobserve(entry.target)
      }
    },
    { rootMargin: '0px 0px -10% 0px' },
  )
  items.forEach((el) => revealObserver?.observe(el))

  resizeObserver = new ResizeObserver(() => requestAnimationFrame(measure))
  if (stageRef.value) resizeObserver.observe(stageRef.value)
  window.addEventListener('scroll', schedule, { passive: true })
  window.addEventListener('resize', measure)
  document.fonts?.ready.then(measure)
  measure()
})

onBeforeUnmount(() => {
  revealObserver?.disconnect()
  resizeObserver?.disconnect()
  window.removeEventListener('scroll', schedule)
  window.removeEventListener('resize', measure)
  cancelAnimationFrame(frame)
})
</script>

<template>
  <section class="experience-section" id="experience" ref="sectionRef">
    <!-- Línea divisora -->
    <div class="linea-container">
      <hr class="linea-scroll" :class="{ visible: ExperienceVisible }">
    </div>

    <!-- Header -->
    <div class="header" :class="{ visible: ExperienceVisible }">
      <h2 class="title">Experiencia Laboral</h2>
      <p class="subtitle">Mi trayectoria profesional</p>
    </div>

    <!-- Efectos de fondo -->
    <div class="background-effects" aria-hidden="true">
      <div class="blob blob-1"></div>
      <div class="blob blob-2"></div>
    </div>

    <div ref="stageRef" class="xp-stage" :class="{ visible: ExperienceVisible, 'is-flat': flat }" :style="{ '--xp-steps': ordered.length }">
      <!-- Línea de tiempo fija junto al mazo: se llena al bajar y lleva a cada experiencia. -->
      <nav class="xp-rail" aria-label="Línea de tiempo de experiencia">
        <span class="xp-rail__line" aria-hidden="true"><span class="xp-rail__fill"></span></span>
        <span class="xp-rail__runner" aria-hidden="true"><span class="xp-rail__glow"></span></span>
        <ol class="xp-rail__list">
          <li v-for="(exp, i) in ordered" :key="exp.company + exp.period">
            <button
              type="button"
              class="xp-rail__node"
              :class="{ 'is-active': i === active, 'is-past': i < active }"
              :aria-current="i === active ? 'step' : undefined"
              :aria-label="`${splitPeriod(exp.period).start}, ${exp.short}: ${exp.position}${isCurrent(exp) ? ' (actual)' : ''}`"
              @click="goTo(i)"
            >
              <span class="xp-rail__dot" aria-hidden="true"></span>
              <span class="xp-rail__text">
                <span class="xp-rail__date">
                  {{ splitPeriod(exp.period).start }}
                  <span v-if="isCurrent(exp)" class="xp-rail__now">Actual</span>
                </span>
                <span class="xp-rail__company">{{ exp.short }}</span>
              </span>
            </button>
          </li>
        </ol>
      </nav>

      <!-- Mazo: cada tarjeta se queda fija y la siguiente se apila encima. -->
      <ol class="xp-deck" aria-label="Experiencia laboral">
        <li
          v-for="(exp, i) in ordered"
          :key="exp.company + exp.period"
          :ref="(el) => setItem(el, i)"
          class="xp-deck__item"
          :class="{ 'is-in': shown[i] }"
          :style="{ '--i': i }"
        >
            <CardContainer :sensitivity="90" class="xp-card-wrap">
              <CardBody class="xp-card" :class="{ 'is-active': i === active }">
                <!-- Cabecera: quién (cargo, empresa, lugar) y cuándo. -->
                <CardItem as="header" :translate-z="40" class="xp-card__head">
                  <span class="xp-card__logo" aria-hidden="true">
                    <img
                      :src="exp.logo"
                      alt=""
                      width="40"
                      height="40"
                      loading="lazy"
                      decoding="async"
                      draggable="false"
                    >
                  </span>
                  <div class="xp-card__heading">
                    <h3 class="xp-card__role">{{ exp.position }}</h3>
                    <p class="xp-card__company">{{ exp.company }}</p>
                    <p class="xp-card__location">
                      <FontAwesomeIcon :icon="faLocationDot" class="xp-card__icon" />
                      {{ exp.location }}
                    </p>
                  </div>
                  <div class="xp-card__when">
                    <p class="xp-card__period">
                      <FontAwesomeIcon :icon="faCalendarDays" class="xp-card__icon" />
                      <span>
                        <time :datetime="toISO(splitPeriod(exp.period).start)">{{ splitPeriod(exp.period).start }}</time>
                        <span aria-hidden="true"> — </span>
                        <span class="xp-sr-only"> a </span>
                        <span v-if="isCurrent(exp)" class="xp-card__now">Actualidad</span>
                        <time v-else :datetime="toISO(splitPeriod(exp.period).end)">{{ splitPeriod(exp.period).end }}</time>
                      </span>
                    </p>
                    <p class="xp-card__facts">
                      <span>{{ duration(exp) }}</span>
                      <span class="xp-card__mode">{{ exp.typeLabel }}</span>
                    </p>
                  </div>
                </CardItem>

                <div class="xp-card__body">
                  <div class="xp-card__main">
                    <p class="xp-card__desc">{{ exp.description }}</p>
                    <div>
                      <h4 class="xp-card__label">Logros clave</h4>
                      <ul class="xp-card__achievements">
                        <li v-for="[title, text] in exp.achievements.map(splitLead)" :key="title + text">
                          <FontAwesomeIcon :icon="faCheck" class="xp-card__check" />
                          <p class="xp-ach"><strong v-if="title" class="xp-ach__title">{{ title }}</strong> {{ text }}</p>
                        </li>
                      </ul>
                    </div>
                  </div>

                  <!-- Tecnologías: al pie en una columna, a la derecha en dos. El color
                       de marca va en el logo y en un borde tenue. -->
                  <CardItem :translate-z="20" class="xp-card__aside">
                    <h4 class="xp-card__label">Tecnologías</h4>
                    <ul class="xp-card__tech">
                      <li v-for="tech in exp.technologies" :key="tech" :style="{ '--brand': techInfo(tech).color }">
                        <img
                          v-if="techInfo(tech).icon"
                          :src="techInfo(tech).icon"
                          alt=""
                          width="16"
                          height="16"
                          loading="lazy"
                          decoding="async"
                          draggable="false"
                        >
                        <span v-else class="xp-card__tech-dot" aria-hidden="true"></span>
                        {{ tech }}
                      </li>
                    </ul>
                  </CardItem>
                </div>
              </CardBody>
            </CardContainer>
        </li>
        <!-- Deja el mazo completo a la vista un momento antes de que siga la página. -->
        <li class="xp-deck__spacer" aria-hidden="true"></li>
      </ol>
    </div>
  </section>
</template>

<style scoped>
*,
*::before,
*::after {
  box-sizing: border-box;
}

/* === LÍNEA DIVISORA (igual que en el resto de secciones) === */
.linea-container {
  display: flex;
  justify-content: center;
  padding: 0 2rem;
}

.linea-scroll {
  width: 200px;
  height: 2px;
  background: linear-gradient(90deg,
    rgba(154, 154, 154, 0.2) 0%,
    rgba(240, 248, 255, 0.6) 50%,
    rgba(154, 154, 154, 0.2) 100%
  );
  border: none;
  transition: width 0.5s cubic-bezier(0.4, 0, 0.2, 1);
  max-width: 880px;
}

.linea-scroll.visible {
  width: 880px;
}

/* === SECCIÓN Y FONDO === */
.experience-section {
  /* Acento de bordes y línea de tiempo: "gradient-blue-cyan" de la paleta.
   * Va del azul del sitio (#44a2ff) al cian, sin el morado de antes. */
  --xp-gradient: linear-gradient(89deg, #1c58a4 -11.42%, #00ccde 187.94%);
  position: relative;
  padding: 5rem 0;
  /* clip y no hidden: hidden la volvería contenedor de scroll y las tarjetas
   * dejarían de quedarse fijas al bajar. */
  overflow: clip;
}

.background-effects {
  position: absolute;
  inset: 0;
  opacity: 0.2;
  pointer-events: none;
  overflow: hidden;
}

.blob {
  position: absolute;
  border-radius: 50%;
  filter: blur(80px);
}

.blob-1 {
  top: 10rem;
  left: -5rem;
  width: min(18rem, 50vw);
  height: min(18rem, 50vw);
  background: #a855f7;
  animation: float 8s ease-in-out infinite;
}

.blob-2 {
  bottom: 5rem;
  right: -5rem;
  width: min(24rem, 60vw);
  height: min(24rem, 60vw);
  background: #3b82f6;
  animation: float 10s ease-in-out infinite reverse;
}

@keyframes float {
  0%, 100% { transform: translate(0, 0) scale(1); }
  50% { transform: translate(30px, -30px) scale(1.1); }
}

/* === HEADER === */
.header {
  text-align: center;
  margin-bottom: 2.5rem;
  padding: 0 1rem;
  opacity: 0;
  transform: translateY(-40px);
  transition: all 0.7s ease;
}

.header.visible {
  opacity: 1;
  transform: translateY(0);
}

.title {
  font-size: clamp(2rem, 5vw, 3rem);
  font-weight: 700;
  color: white;
  margin-bottom: 1rem;
}

.subtitle {
  font-size: clamp(1rem, 2vw, 1.25rem);
  color: #cbd5e1;
}

/* === ESCENARIO: línea de tiempo + mazo === */
.xp-stage {
  --xp-stick: 6rem; /* bajo el menú fijo */
  --xp-peek: 1.25rem; /* lo que asoma de cada tarjeta de atrás */
  /* Lo que se hace scroll con la tarjeta ya fija y entera antes de que la siguiente la tape. */
  --xp-gap: clamp(2.5rem, 22vh, 12rem);
  --xp-progress: 0;
  position: relative;
  z-index: 1;
  display: grid;
  grid-template-columns: minmax(0, 860px);
  justify-content: center;
  column-gap: 3rem;
  max-width: 1170px;
  margin: 0 auto;
  padding: 1rem 1.4rem 0;
  opacity: 0;
  transform: translateY(32px);
  transition: opacity 0.7s ease 0.15s, transform 0.7s ease 0.15s;
}

.xp-stage.visible {
  opacity: 1;
  transform: none;
}

/* === LÍNEA DE TIEMPO (vertical, fija mientras pasan las tarjetas) === */
.xp-rail {
  --node-h: 5.75rem;
  --dot: 12px;
  --dot-y: calc(0.3rem + var(--dot) / 2);
  display: none;
  position: sticky;
  top: var(--xp-stick);
  align-self: start;
}

@media (min-width: 1000px) {
  .xp-stage:not(.is-flat) {
    grid-template-columns: 11rem minmax(0, 860px);
  }

  .xp-stage:not(.is-flat) .xp-rail {
    display: block;
  }
}

/* Hasta 1200px la línea de tiempo se acerca a las tarjetas para dejarles ancho. */
@media (min-width: 1000px) and (max-width: 1199.98px) {
  .xp-stage:not(.is-flat) {
    column-gap: 1.5rem;
  }
}

.xp-rail__list {
  position: relative;
  z-index: 1;
  display: grid;
  grid-auto-rows: var(--node-h);
  margin: 0;
  padding: 0;
  list-style: none;
}

.xp-rail__line,
.xp-rail__runner {
  position: absolute;
  top: var(--dot-y);
  left: calc(var(--dot) / 2);
  pointer-events: none;
}

.xp-rail__line {
  width: 2px;
  height: calc((var(--xp-steps) - 1) * var(--node-h));
  margin-left: -1px;
  overflow: hidden;
  border-radius: 2px;
  background: rgba(148, 163, 184, 0.25);
}

.xp-rail__fill {
  position: absolute;
  inset: 0;
  background: linear-gradient(180deg, #1c58a4 -11.42%, #00ccde 187.94%);
  transform-origin: top center;
  transform: scaleY(var(--xp-progress));
}

.xp-rail__runner {
  z-index: 2;
  transform: translateY(calc(var(--xp-progress) * (var(--xp-steps) - 1) * var(--node-h)));
}

.xp-rail__glow {
  position: absolute;
  top: 0;
  left: 0;
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: #44a2ff;
  border: 3px solid #020617;
  box-shadow:
    0 0 0 2px rgba(68, 162, 255, 0.35),
    0 0 16px rgba(68, 162, 255, 0.7),
    0 0 32px rgba(0, 204, 222, 0.4);
  transform: translate(-50%, -50%);
}

.xp-rail__node {
  display: flex;
  align-items: flex-start;
  gap: 0.85rem;
  width: 100%;
  height: 100%;
  padding: 0;
  border: 0;
  border-radius: 0.5rem;
  background: none;
  color: #94a3b8;
  font: inherit;
  text-align: left;
  cursor: pointer;
  -webkit-tap-highlight-color: transparent;
}

.xp-rail__node:focus-visible {
  outline: 2px solid #44a2ff;
  outline-offset: 4px;
}

.xp-rail__dot {
  flex: none;
  width: var(--dot);
  height: var(--dot);
  margin-top: 0.3rem;
  border-radius: 50%;
  border: 2px solid rgba(148, 163, 184, 0.6);
  background: #020617;
  transition: background-color 0.3s ease, border-color 0.3s ease;
}

.xp-rail__node.is-past .xp-rail__dot,
.xp-rail__node.is-active .xp-rail__dot {
  border-color: #44a2ff;
  background: #44a2ff;
}

.xp-rail__text {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
  min-width: 0;
}

.xp-rail__date {
  display: inline-flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.4rem;
  font-size: 0.875rem;
  font-weight: 700;
  font-variant-numeric: tabular-nums;
  color: #cbd5e1;
  transition: color 0.25s ease;
}

.xp-rail__node:hover .xp-rail__date {
  color: #fafafa;
}

.xp-rail__node.is-active .xp-rail__date {
  color: #44a2ff;
}

.xp-rail__now {
  padding: 0.1rem 0.45rem;
  border-radius: 999px;
  border: 1px solid rgba(34, 197, 94, 0.4);
  background: rgba(34, 197, 94, 0.12);
  color: #4ade80;
  font-size: 0.6875rem;
  letter-spacing: 0.06em;
  text-transform: uppercase;
}

.xp-rail__company {
  font-size: 0.75rem;
  line-height: 1.35;
  color: #94a3b8;
  text-wrap: balance;
}

/* === MAZO ===
 * Cada tarjeta se queda fija un poco más abajo que la anterior (asoma su borde).
 * --depth (desde el script) cuenta cuántas tiene encima: la hunde y la oscurece. */
.xp-deck {
  min-width: 0;
  margin: 0;
  padding: 0;
  list-style: none;
}

.xp-deck__item {
  --depth: 0;
  position: sticky;
  top: calc(var(--xp-stick) + var(--i) * var(--xp-peek));
  margin-bottom: var(--xp-gap);
  border-radius: 1rem;
  transform-origin: 50% 0;
  transform: perspective(1400px) rotateX(calc(min(var(--depth), 1) * 3deg)) scale(calc(1 - var(--depth) * 0.05));
  will-change: transform;
}

/* Sombra sobre las tarjetas de atrás (por encima de sus capas 3D). */
.xp-deck__item::after {
  content: '';
  position: absolute;
  inset: 0;
  border-radius: inherit;
  background: #050505;
  opacity: calc(min(var(--depth), 1.4) * 0.5);
  pointer-events: none;
}

.xp-deck__spacer {
  height: 12vh;
}

/* Entrada: sube con un fundido la primera vez que aparece. */
.xp-deck__item .xp-card-wrap {
  transition: opacity 0.6s ease, transform 0.7s cubic-bezier(0.16, 1, 0.3, 1);
}

.xp-deck__item:not(.is-in) .xp-card-wrap {
  opacity: 0;
  transform: translateY(40px);
}

/* En lista (la tarjeta no cabe en pantalla): sin apilar. */
.xp-stage.is-flat .xp-deck__item {
  position: relative;
  top: auto;
  margin-bottom: 1.5rem;
  transform: none;
  will-change: auto;
}

.xp-stage.is-flat .xp-deck__item::after,
.xp-stage.is-flat .xp-deck__spacer {
  display: none;
}

/* === TARJETA ===
 * Misma superficie que Proyectos (#171717 y borde blanco tenue): gris neutro
 * que se separa del fondo negro. El azul queda para el cargo y la tarjeta
 * activa, así marca jerarquía en vez de teñirlo todo. */
.xp-card-wrap {
  min-width: 0;
  container-type: inline-size;
}

.xp-card {
  position: relative;
  display: flex;
  flex-direction: column;
  gap: 1rem;
  min-height: var(--xp-card-h, auto);
  padding: 1.5rem;
  border-radius: 1rem;
  border: 1px solid rgba(255, 255, 255, 0.14);
  background: #171717;
  box-shadow: 0 24px 60px -28px rgba(0, 0, 0, 0.9);
  color: #d4d4d4;
  text-align: left;
  transition: border-color 0.4s ease, box-shadow 0.4s ease;
}

/* Borde con el degradado en la tarjeta activa: la máscara deja solo un anillo
 * de 1px justo encima del borde neutro, así aparece y se va con un fundido. */
.xp-card::before {
  content: '';
  position: absolute;
  inset: -1px;
  padding: 1px;
  border-radius: inherit;
  background: var(--xp-gradient);
  -webkit-mask:
    linear-gradient(#000 0 0) content-box,
    linear-gradient(#000 0 0);
  -webkit-mask-composite: xor;
  mask-composite: exclude;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.4s ease;
}

.xp-card.is-active {
  box-shadow:
    0 30px 80px -40px rgba(0, 204, 222, 0.22),
    0 24px 60px -28px rgba(0, 0, 0, 0.9);
}

.xp-card.is-active::before {
  opacity: 1;
}

/* Cabecera: quién a la izquierda; cuándo debajo (una columna) o a la derecha (dos). */
.xp-card__head {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-start;
  gap: 0.75rem 1rem;
  padding-bottom: 1.1rem;
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
}

.xp-card__logo {
  flex: none;
  display: grid;
  place-items: center;
  width: 3rem;
  height: 3rem;
  padding: 0.35rem;
  border-radius: 0.75rem;
  background: white;
}

.xp-card__logo img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.xp-card__heading {
  flex: 1 1 12rem;
  min-width: 0;
}

.xp-card__role {
  margin: 0;
  font-size: clamp(1.15rem, 2vw, 1.375rem);
  font-weight: 700;
  line-height: 1.25;
  color: #44a2ff;
  text-wrap: balance;
}

.xp-card__company {
  margin: 0.2rem 0 0;
  font-size: 1rem;
  font-weight: 600;
  color: #fafafa;
}

.xp-card__location {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  margin: 0.3rem 0 0;
  font-size: 0.8125rem;
  color: #a3a3a3;
}

.xp-card__icon {
  flex: none;
  color: #a3a3a3;
}

/* Fechas: el dato que más se busca, en blanco y con cifras tabulares;
 * junto a ellas, la duración calculada y la modalidad. */
.xp-card__when {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.4rem 0.75rem;
  flex-basis: 100%;
}

.xp-card__period {
  display: inline-flex;
  align-items: center;
  gap: 0.45rem;
  margin: 0;
  font-size: 0.9375rem;
  font-weight: 700;
  color: #fafafa;
  font-variant-numeric: tabular-nums;
  white-space: nowrap;
}

.xp-card__facts {
  display: inline-flex;
  align-items: center;
  gap: 0.6rem;
  margin: 0;
  font-size: 0.8125rem;
  color: #a3a3a3;
}

.xp-card__now {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  font-weight: 600;
  color: #4ade80;
}

.xp-card__now::before {
  content: '';
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: currentColor;
  box-shadow: 0 0 8px rgba(74, 222, 128, 0.8);
}

.xp-card__mode {
  padding: 0.15rem 0.55rem;
  border-radius: 999px;
  border: 1px solid rgba(255, 255, 255, 0.16);
  color: #e5e5e5;
  font-size: 0.7rem;
  font-weight: 600;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

/* Cuerpo: en una columna las tecnologías quedan al pie (margin-top: auto
 * las alinea en todas las tarjetas, que tienen la misma altura). */
.xp-card__body {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 1.1rem;
}

.xp-card__main {
  display: flex;
  flex-direction: column;
  gap: 1.1rem;
}

.xp-card__desc {
  margin: 0;
  font-size: 0.9375rem;
  line-height: 1.6;
  color: #d4d4d4;
  text-wrap: pretty;
}

.xp-card__label {
  margin: 0 0 0.7rem;
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: #a3a3a3;
}

.xp-card__achievements {
  display: grid;
  gap: 0.7rem;
  margin: 0;
  padding: 0;
  list-style: none;
}

.xp-card__achievements li {
  display: flex;
  gap: 0.6rem;
  font-size: 0.875rem;
}

.xp-card__check {
  flex: none;
  margin-top: 0.4em;
  font-size: 0.85em;
  color: #44a2ff;
}

.xp-ach {
  margin: 0;
  line-height: 1.55;
  color: #bdbdbd;
  text-wrap: pretty;
}

/* Título de cada logro en negrita blanca: la tarjeta se puede leer en diagonal.
 * En una columna va en línea ("Frontend: …"); en dos, en su propia línea. */
.xp-ach__title {
  font-weight: 700;
  color: #fafafa;
}

.xp-ach__title::after {
  content: ':';
}

.xp-card__aside {
  margin-top: auto;
  padding-top: 1rem;
  border-top: 1px solid rgba(255, 255, 255, 0.08);
}

.xp-card__tech {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
  margin: 0;
  padding: 0;
  list-style: none;
}

.xp-card__tech li {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  padding: 0.3rem 0.6rem;
  border-radius: 0.5rem;
  border: 1px solid color-mix(in srgb, var(--brand) 35%, transparent);
  background: color-mix(in srgb, var(--brand) 8%, #0f0f0f);
  color: #e5e5e5;
  font-size: 0.78rem;
  font-weight: 500;
  line-height: 1.2;
}

.xp-card__tech img {
  width: 1rem;
  height: 1rem;
  object-fit: contain;
}

.xp-card__tech-dot {
  width: 0.5rem;
  height: 0.5rem;
  border-radius: 50%;
  background: var(--brand);
}

/* Tarjeta ancha (escritorio y tablet horizontal): dos columnas. Se decide por
 * el ancho de la propia tarjeta, no de la ventana. */
@container (min-width: 760px) {
  .xp-card {
    gap: 1.25rem;
    padding: 1.75rem 2rem;
  }

  .xp-card__head {
    flex-wrap: nowrap;
    padding-bottom: 1.25rem;
  }

  .xp-card__when {
    flex: none;
    flex-direction: column;
    align-items: flex-end;
    gap: 0.45rem;
  }

  .xp-card__body {
    display: grid;
    grid-template-columns: minmax(0, 1fr) 14rem;
    gap: 2rem;
  }

  .xp-card__aside {
    margin-top: 0;
    padding: 0 0 0 1.75rem;
    border-top: 0;
    border-left: 1px solid rgba(255, 255, 255, 0.08);
  }

  .xp-ach__title {
    display: block;
    margin-bottom: 0.1rem;
    font-size: 0.9375rem;
  }

  .xp-ach__title::after {
    content: none;
  }
}

.xp-sr-only {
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

/* === RESPONSIVE === */
@media (max-width: 768px) {
  .blob-1,
  .blob-2 {
    width: 10rem;
    height: 10rem;
  }
}

@media (max-width: 576px) {
  .experience-section {
    padding: 3rem 0;
  }

  .header {
    margin-bottom: 2rem;
  }

  .xp-stage {
    padding-inline: 1rem;
  }

  .xp-card {
    gap: 0.9rem;
    padding: 1.15rem;
    border-radius: 0.9rem;
  }

  .xp-card__logo {
    width: 2.6rem;
    height: 2.6rem;
  }

  .xp-card__role {
    font-size: 1.1rem;
  }

  .xp-card__tech li {
    font-size: 0.75rem;
    padding: 0.25rem 0.5rem;
  }
}

@media (prefers-reduced-motion: reduce) {
  .blob {
    animation: none;
  }

  .header,
  .xp-stage,
  .linea-scroll,
  .xp-deck__item .xp-card-wrap {
    transition: none;
  }

  .xp-deck__item:not(.is-in) .xp-card-wrap {
    opacity: 1;
    transform: none;
  }

  /* Se siguen apilando, pero sin hundirse ni girar. */
  .xp-deck__item {
    transform: none;
  }
}
</style>
