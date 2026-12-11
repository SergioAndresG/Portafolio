<script setup lang="ts">
import { ref, watch } from 'vue'
import { FontAwesomeIcon } from '@fortawesome/vue-fontawesome'
import {
  faCalendarDays,
  faCheck,
  faLocationDot,
} from '@fortawesome/free-solid-svg-icons'
import CurvedCarousel from './ui/CurvedCarousel.vue'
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

// En orden cronológico: el carrusel se lee como una línea de tiempo de
// izquierda (pasado) a derecha (actualidad).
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
      'Backend: APIs REST con Python y FastAPI, mantenimiento de servicios en Java y funcionalidades básicas en PHP.',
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

const describe = (exp: Experience) => `${exp.position} en ${exp.company}`

// Arranca en la experiencia actual, la más relevante; si no hay, en la más reciente.
const currentIndex = experiences.findIndex(isCurrent)
const active = ref(currentIndex === -1 ? experiences.length - 1 : currentIndex)

const carousel = ref<{ intro: (from?: number) => void } | null>(null)

// La primera vez que aparece la sección, el carrusel gira hasta la experiencia
// actual: así se entiende de un vistazo que el contenido se desplaza en horizontal.
const stopIntro = watch(ExperienceVisible, (visible) => {
  if (!visible) return
  carousel.value?.intro()
  stopIntro()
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

    <CurvedCarousel
      ref="carousel"
      v-model="active"
      class="xp-carousel"
      :class="{ visible: ExperienceVisible }"
      :items="experiences"
      :item-label="describe"
      label="Experiencia laboral"
      prev-label="Experiencia anterior"
      next-label="Experiencia siguiente"
    >
      <!-- Línea de tiempo: contexto cronológico y acceso directo a cada experiencia.
           El relleno y el punto luminoso siguen a --cc-pos, así acompañan
           también al arrastre, no solo al cambio de tarjeta. -->
      <template #before="{ active: current, go }">
        <div class="xp-timeline" :style="{ '--xp-steps': experiences.length }">
          <div class="xp-timeline__rail" aria-hidden="true">
            <span class="xp-timeline__fill"></span>
          </div>
          <div class="xp-timeline__runner" aria-hidden="true">
            <span class="xp-timeline__glow"></span>
          </div>

          <ol class="xp-timeline__list" aria-label="Línea de tiempo de experiencia">
            <li v-for="(exp, i) in experiences" :key="exp.company + exp.period">
              <button
                type="button"
                class="xp-timeline__node"
                :class="{ 'is-active': i === current, 'is-past': i < current }"
                :aria-current="i === current ? 'step' : undefined"
                :aria-label="`${splitPeriod(exp.period).start}, ${exp.short}: ${exp.position}${isCurrent(exp) ? ' (actual)' : ''}`"
                :data-cc-index="i"
                @click="go(i)"
              >
                <span class="xp-timeline__dot" aria-hidden="true"></span>
                <span class="xp-timeline__date">
                  {{ splitPeriod(exp.period).start }}
                  <span v-if="isCurrent(exp)" class="xp-timeline__now">Actual</span>
                </span>
                <span class="xp-timeline__company">{{ exp.short }}</span>
              </button>
            </li>
          </ol>
        </div>
      </template>

      <template #default="{ item: exp, active: isActive }">
        <!-- La misma tarjeta 3D de Proyectos, con menos inclinación: aquí se lee
             más texto. Ancha, se reparte en dos columnas (logros | tecnologías). -->
        <CardContainer :sensitivity="90" class="xp-card-wrap">
          <CardBody class="xp-card" :class="{ 'is-active': isActive }">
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
      </template>
    </CurvedCarousel>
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
  overflow: hidden; /* el escenario ocupa todo el ancho: nada de scroll horizontal */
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

/* === CARRUSEL === */
.xp-carousel {
  /* Geometría del cilindro (ver CurvedCarousel.vue).
   * El ancho siempre deja ~5.5rem por lado para que asomen las vecinas
   * (también en tablet y móvil apaisado), con tope de 860px: a ese ancho la
   * tarjeta va en dos columnas y los logros quedan en ~72 caracteres por
   * línea (65–75 es lo cómodo de leer). */
  --cc-slide-w: min(860px, max(78cqw, 100cqw - 11rem));
  --cc-gap-ratio: 0.06;
  --cc-step: 0.6; /* ~34° entre tarjetas contiguas */
  --cc-camera: 1.6;
  /* El desvanecido ocupa una parte del espacio lateral real, no un % fijo
   * del ancho: en pantallas medianas un % fijo se comía a las vecinas. */
  --cc-fade: calc((100% - var(--cc-slide-w)) * 0.2);
  --cc-pad-y: 3rem;
  position: relative;
  z-index: 1;
  opacity: 0;
  transform: translateY(32px);
  transition: opacity 0.7s ease 0.15s, transform 0.7s ease 0.15s;
}

.xp-carousel.visible {
  opacity: 1;
  transform: none;
}

/* === LÍNEA DE TIEMPO === */
.xp-timeline {
  --xp-dot: 12px;
  --xp-pad-top: 0.5rem;
  /* fracción recorrida: 0 en la primera experiencia, 1 en la última */
  --xp-progress: clamp(0, var(--cc-pos) / (var(--xp-steps) - 1), 1);
  position: relative;
  width: min(720px, 100% - 2rem);
  margin: 0 auto;
}

/* Carril y punto van del centro de la primera columna al de la última. */
.xp-timeline__rail,
.xp-timeline__runner {
  position: absolute;
  inset-inline: calc(50% / var(--xp-steps));
  top: calc(var(--xp-pad-top) + var(--xp-dot) / 2);
  pointer-events: none;
}

.xp-timeline__rail {
  height: 2px;
  margin-top: -1px;
  border-radius: 2px;
  background: rgba(148, 163, 184, 0.25);
  overflow: hidden;
}

.xp-timeline__fill {
  position: absolute;
  inset: 0;
  background: var(--xp-gradient);
  transform-origin: left center;
  transform: scaleX(var(--xp-progress));
}

.xp-timeline__runner {
  z-index: 2;
  height: 0;
  transform: translateX(calc(var(--xp-progress) * 100%));
}

/* El punto que antes bajaba por el timeline vertical, ahora en horizontal. */
.xp-timeline__glow {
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

.xp-timeline__list {
  position: relative;
  z-index: 1;
  display: grid;
  grid-template-columns: repeat(var(--xp-steps), minmax(0, 1fr));
  margin: 0;
  padding: 0;
  list-style: none;
}

.xp-timeline__node {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.4rem;
  width: 100%;
  min-height: 44px;
  padding: var(--xp-pad-top) 0.25rem 0.5rem;
  border: 0;
  border-radius: 0.75rem;
  background: none;
  color: #94a3b8;
  font: inherit;
  text-align: center;
  cursor: pointer;
  -webkit-tap-highlight-color: transparent;
  transition: color 0.25s ease;
}

.xp-timeline__node:hover {
  color: #e2e8f0;
}

.xp-timeline__node:focus-visible {
  outline: 2px solid #44a2ff;
  outline-offset: 2px;
}

.xp-timeline__dot {
  flex: none;
  width: var(--xp-dot);
  height: var(--xp-dot);
  border-radius: 50%;
  border: 2px solid rgba(148, 163, 184, 0.6);
  background: #020617;
  transition: background-color 0.3s ease, border-color 0.3s ease;
}

.xp-timeline__node.is-past .xp-timeline__dot,
.xp-timeline__node.is-active .xp-timeline__dot {
  border-color: #44a2ff;
  background: #44a2ff;
}

.xp-timeline__date {
  display: inline-flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: center;
  gap: 0.35rem;
  font-size: 0.875rem;
  font-weight: 700;
  font-variant-numeric: tabular-nums;
  color: #cbd5e1;
  transition: color 0.25s ease;
}

.xp-timeline__node.is-active .xp-timeline__date {
  color: #44a2ff;
}

.xp-timeline__now {
  padding: 0.1rem 0.45rem;
  border-radius: 999px;
  border: 1px solid rgba(34, 197, 94, 0.4);
  background: rgba(34, 197, 94, 0.12);
  color: #4ade80;
  font-size: 0.6875rem;
  letter-spacing: 0.06em;
  text-transform: uppercase;
}

.xp-timeline__company {
  font-size: 0.75rem;
  line-height: 1.35;
  color: #94a3b8;
  text-wrap: balance;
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

  /* En móvil la tarjeta ocupa casi todo el ancho: las vecinas asoman un
   * poco más opacas, como pista de que hay más. */
  .xp-carousel {
    --cc-slide-w: 82cqw;
    --cc-gap-ratio: 0.035;
    --cc-pad-y: 1.5rem;
    --cc-dim: 0.35;
  }

  .xp-timeline {
    width: calc(100% - 1rem);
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
  .xp-carousel,
  .linea-scroll {
    transition: none;
  }
}
</style>
