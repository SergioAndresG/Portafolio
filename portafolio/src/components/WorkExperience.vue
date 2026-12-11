<script setup lang="ts">
import { ref, watch } from 'vue'
import { FontAwesomeIcon } from '@fortawesome/vue-fontawesome'
import {
  faCalendarDays,
  faCheck,
  faChevronDown,
  faLocationDot,
} from '@fortawesome/free-solid-svg-icons'
import CurvedCarousel from './ui/CurvedCarousel.vue'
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
      'Arquitectura escalable con FastAPI, Vue.js 3 y MySQL',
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
    technologies: ['Vue.js', 'React', 'TypeScript', 'Python', 'FastAPI', 'Java', 'PHP', 'MySQL', 'Docker', 'Git'],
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
      'Responsable principal del desarrollo y mantenimiento del frontend del proyecto.',
      'Microfrontends: integración y documentación del proceso de paso a producción con la aplicación host (frontend federado).',
      'Dashboards dinámicos para la visualización de metas a nivel nacional del SENA.',
      'Wireframes para el diseño de nuevas vistas y apoyo puntual en tareas de backend.',
    ],
    technologies: ['Vue.js', 'Nuxt', 'Python', 'FastAPI', 'PostgreSQL', 'Microfrontends'],
  },
]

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

const describe = (exp: Experience) => `${exp.position} en ${exp.company}`

// Arranca en la experiencia actual, la más relevante; si no hay, en la más reciente.
const currentIndex = experiences.findIndex(isCurrent)
const active = ref(currentIndex === -1 ? experiences.length - 1 : currentIndex)

// "Ver más detalles" comparte estado entre tarjetas: si se abre en una, las
// demás llegan abiertas al navegar y se pueden comparar sin desplegar cada una.
const showDetails = ref(false)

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

      <template #default="{ item: exp, index, active: isActive }">
        <article class="xp-card" :class="{ 'is-active': isActive }">
          <header class="xp-card__head">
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
            </div>
          </header>

          <ul class="xp-card__meta">
            <li>
              <FontAwesomeIcon :icon="faCalendarDays" class="xp-card__icon" />
              <span>
                <time :datetime="toISO(splitPeriod(exp.period).start)">{{ splitPeriod(exp.period).start }}</time>
                <span aria-hidden="true"> — </span>
                <span class="xp-sr-only"> a </span>
                <span v-if="isCurrent(exp)" class="xp-card__now">Actualidad</span>
                <time v-else :datetime="toISO(splitPeriod(exp.period).end)">{{ splitPeriod(exp.period).end }}</time>
              </span>
            </li>
            <li>
              <FontAwesomeIcon :icon="faLocationDot" class="xp-card__icon" />
              <span>{{ exp.location }}</span>
            </li>
            <li class="xp-card__mode">{{ exp.typeLabel }}</li>
          </ul>

          <p class="xp-card__desc">{{ exp.description }}</p>

          <ul class="xp-card__tech" aria-label="Tecnologías">
            <li v-for="tech in exp.technologies" :key="tech">{{ tech }}</li>
          </ul>

          <!-- En el DOM el botón va antes que los logros (patrón disclosure de
               WAI-ARIA: el lector de pantalla anuncia el botón y luego lo que
               despliega). En pantalla, `order` lo pinta al pie: los logros se
               abren encima y el botón no salta aunque las tarjetas igualen su
               altura con la más alta. -->
          <div class="xp-card__footer">
            <button
              type="button"
              class="xp-card__toggle"
              :aria-expanded="showDetails"
              :aria-controls="`xp-detalles-${index}`"
              @click="showDetails = !showDetails"
            >
              {{ showDetails ? 'Ver menos' : 'Ver más detalles' }}
              <FontAwesomeIcon
                :icon="faChevronDown"
                class="xp-card__chevron"
                :class="{ 'is-open': showDetails }"
              />
            </button>
          </div>

          <div :id="`xp-detalles-${index}`" class="xp-card__details" :class="{ 'is-open': showDetails }">
            <div class="xp-card__details-inner">
              <ul class="xp-card__achievements">
                <li v-for="achievement in exp.achievements" :key="achievement">
                  <FontAwesomeIcon :icon="faCheck" class="xp-card__check" />
                  <span>{{ achievement }}</span>
                </li>
              </ul>
            </div>
          </div>
        </article>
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
   * (también en tablet y móvil apaisado), con tope de 620px para la lectura. */
  --cc-slide-w: min(620px, max(78cqw, 100cqw - 11rem));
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
  background: linear-gradient(90deg, #44a2ff, #7d4af5);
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
    0 0 32px rgba(125, 74, 245, 0.45);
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

/* === TARJETA === */
.xp-card {
  position: relative;
  display: flex;
  flex-direction: column;
  gap: 1.1rem;
  padding: 1.75rem;
  border-radius: 1.25rem;
  border: 1px solid rgba(148, 163, 184, 0.22);
  /* Superficie casi opaca: el texto mantiene el contraste sobre cualquier fondo. */
  background: linear-gradient(160deg, rgba(30, 41, 59, 0.94), rgba(15, 23, 42, 0.96));
  box-shadow: 0 24px 60px -28px rgba(0, 0, 0, 0.9);
  color: #cbd5e1;
  text-align: left;
  transition: border-color 0.4s ease, box-shadow 0.4s ease;
}

/* Filo iluminado en la tarjeta activa. */
.xp-card::before {
  content: '';
  position: absolute;
  top: -1px;
  left: 12%;
  right: 12%;
  height: 1px;
  background: linear-gradient(90deg, transparent, #44a2ff, #7d4af5, transparent);
  opacity: 0;
  transition: opacity 0.4s ease;
}

.xp-card.is-active {
  border-color: rgba(68, 162, 255, 0.45);
  box-shadow:
    0 30px 80px -34px rgba(68, 162, 255, 0.45),
    0 24px 60px -28px rgba(0, 0, 0, 0.9);
}

.xp-card.is-active::before {
  opacity: 1;
}

.xp-card__head {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.xp-card__logo {
  flex: none;
  display: grid;
  place-items: center;
  width: 3.25rem;
  height: 3.25rem;
  padding: 0.4rem;
  border-radius: 0.75rem;
  background: white;
}

.xp-card__logo img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.xp-card__heading {
  min-width: 0;
}

.xp-card__role {
  margin: 0;
  font-size: clamp(1.15rem, 2.2vw, 1.4rem);
  font-weight: 700;
  line-height: 1.25;
  color: #44a2ff;
  text-wrap: balance;
}

.xp-card__company {
  margin: 0.25rem 0 0;
  font-size: 0.95rem;
  font-weight: 500;
  color: #e2e8f0;
}

.xp-card__meta {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.5rem 1.1rem;
  margin: 0;
  padding: 0;
  list-style: none;
  font-size: 0.875rem;
  color: #94a3b8;
}

.xp-card__meta li {
  display: inline-flex;
  align-items: center;
  gap: 0.45rem;
}

.xp-card__icon {
  flex: none;
  color: #60a5fa;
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

.xp-card__meta .xp-card__mode {
  padding: 0.2rem 0.6rem;
  border-radius: 0.375rem;
  border: 1px solid rgba(59, 130, 246, 0.35);
  background: rgba(59, 130, 246, 0.1);
  color: #93c5fd;
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.06em;
  text-transform: uppercase;
}

.xp-card__desc {
  margin: 0;
  font-size: 1rem;
  line-height: 1.7;
  color: #cbd5e1;
  text-wrap: pretty;
}

.xp-card__tech {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin: 0;
  padding: 0;
  list-style: none;
}

.xp-card__tech li {
  padding: 0.3rem 0.7rem;
  border-radius: 0.375rem;
  border: 1px solid rgba(68, 162, 255, 0.3);
  background: rgba(68, 162, 255, 0.1);
  color: #60a5fa;
  font-size: 0.8125rem;
  font-weight: 500;
}

/* margin-top: auto alinea el botón al pie en todas las tarjetas (misma altura);
 * order: 1 lo pinta después de los logros, que en el DOM le siguen. Los logros
 * no tienen nada enfocable, así que el orden de tabulación no cambia. */
.xp-card__footer {
  order: 1;
  margin-top: auto;
  padding-top: 1.1rem;
  border-top: 1px solid rgba(71, 85, 105, 0.5);
}

/* Acción secundaria dentro de la tarjeta: estilo "ghost" con contraste AA. */
.xp-card__toggle {
  display: inline-flex;
  align-items: center;
  gap: 0.55rem;
  min-height: 2.75rem;
  padding: 0.65rem 1.3rem;
  border-radius: 999px;
  border: 1px solid rgba(68, 162, 255, 0.45);
  background: rgba(68, 162, 255, 0.12);
  color: #93c5fd;
  font: inherit;
  font-size: 0.9rem;
  font-weight: 600;
  cursor: pointer;
  -webkit-tap-highlight-color: transparent;
  transition: background-color 0.25s ease, border-color 0.25s ease, color 0.25s ease;
}

.xp-card__toggle:hover {
  border-color: #44a2ff;
  background: rgba(68, 162, 255, 0.22);
  color: #fff;
  animation: jello-boton 0.9s both;
}

.xp-card__toggle:focus-visible {
  outline: 2px solid #44a2ff;
  outline-offset: 3px;
}

/* El mismo jello de "Ver en GitHub" en Proyectos, sobre translateY(-2px). */
@keyframes jello-boton {
  0% { transform: translateY(-2px) scale3d(1, 1, 1); }
  30% { transform: translateY(-2px) scale3d(1.25, 0.75, 1); }
  40% { transform: translateY(-2px) scale3d(0.75, 1.25, 1); }
  50% { transform: translateY(-2px) scale3d(1.15, 0.85, 1); }
  65% { transform: translateY(-2px) scale3d(0.95, 1.05, 1); }
  75% { transform: translateY(-2px) scale3d(1.05, 0.95, 1); }
  100% { transform: translateY(-2px) scale3d(1.05, 1.05, 1); }
}

.xp-card__chevron {
  font-size: 0.75rem;
  transition: transform 0.3s ease;
}

.xp-card__chevron.is-open {
  transform: rotate(180deg);
}

/* Desplegable con grid 0fr → 1fr; visibility lo saca del árbol de
 * accesibilidad y del orden de tabulación mientras está cerrado. */
.xp-card__details {
  display: grid;
  grid-template-rows: 0fr;
  opacity: 0;
  visibility: hidden;
  margin-top: -1.1rem; /* compensa el gap de la tarjeta mientras está cerrado */
  transition:
    grid-template-rows 0.45s cubic-bezier(0.4, 0, 0.2, 1),
    opacity 0.3s ease,
    margin-top 0.45s cubic-bezier(0.4, 0, 0.2, 1),
    visibility 0s linear 0.45s;
}

.xp-card__details.is-open {
  grid-template-rows: 1fr;
  opacity: 1;
  visibility: visible;
  margin-top: 0;
  transition:
    grid-template-rows 0.45s cubic-bezier(0.4, 0, 0.2, 1),
    opacity 0.3s ease 0.1s,
    margin-top 0.45s cubic-bezier(0.4, 0, 0.2, 1),
    visibility 0s;
}

.xp-card__details-inner {
  min-height: 0;
  overflow: hidden;
}

.xp-card__achievements {
  display: grid;
  gap: 0.75rem;
  margin: 0;
  padding: 0;
  list-style: none;
}

.xp-card__achievements li {
  display: flex;
  gap: 0.7rem;
  line-height: 1.6;
  color: #cbd5e1;
}

.xp-card__check {
  flex: none;
  margin-top: 0.35em;
  color: #4ade80;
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
    gap: 0.95rem;
    padding: 1.25rem;
    border-radius: 1rem;
  }

  .xp-card__details {
    margin-top: -0.95rem;
  }

  .xp-card__logo {
    width: 2.75rem;
    height: 2.75rem;
  }

  .xp-card__role {
    font-size: 1.125rem;
  }

  .xp-card__tech li {
    font-size: 0.75rem;
    padding: 0.25rem 0.55rem;
  }
}

@media (prefers-reduced-motion: reduce) {
  .blob {
    animation: none;
  }

  .header,
  .xp-carousel,
  .linea-scroll,
  .xp-card__details,
  .xp-card__details.is-open,
  .xp-card__chevron {
    transition: none;
  }

  .xp-card__toggle:hover {
    animation: none;
  }
}
</style>
