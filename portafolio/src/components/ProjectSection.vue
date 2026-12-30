<script setup lang="ts">
import { computed, onMounted, ref, watch } from 'vue'
import { useRevealOnScroll } from '../composables/useRevealOnScroll'
import CardContainer from './ui/card-3d/CardContainer.vue'
import CardBody from './ui/card-3d/CardBody.vue'
import CardItem from './ui/card-3d/CardItem.vue'
import InteractiveHoverButton from './ui/InteractiveHoverButton.vue'

const sectionRef = ref(null)
const { isVisible: ProjectVisible } = useRevealOnScroll(sectionRef)

onMounted(() => {
    setTimeout(() => {
        visible.value = true
    }, 100)
})

const visible = ref(false)

const projectsIcons = ref({
    iconPython: "https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg",
    iconFatApi: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/fastapi/fastapi-original.svg',
    iconJavaScript: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/javascript/javascript-original.svg',
    iconVueJs: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/vuejs/vuejs-original.svg',
    iconReact: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/react/react-original.svg',
    iconMySQL: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/mysql/mysql-original.svg',
    iconGit: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/git/git-original.svg',
    iconGithub: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/github/github-original.svg',
    iconDocker: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/docker/docker-original.svg',
    iconVite: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/vitejs/vitejs-original.svg',
    iconSelenium: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/selenium/selenium-original.svg',
    iconTypeScript: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/typescript/typescript-original.svg',
    iconTailwind: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/tailwindcss/tailwindcss-original.svg',
    iconNuxt: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/nuxtjs/nuxtjs-original.svg',
    iconNextJs: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/nextjs/nextjs-original.svg',
    iconGo: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/go/go-original-wordmark.svg'
});

const coffeBikeImage = new URL('../assets/images/CoffeBike.png', import.meta.url).href
const empresasImage = new URL('../assets/images/Empresas.png', import.meta.url).href
// Captura del sitio publicado: el repositorio es privado y no trae imágenes.
const bogotandoImage = new URL('../assets/images/Bogotando.webp', import.meta.url).href

// Títulos con salto natural: los \n eran para el diseño centrado anterior.
const cleanTitle = (title: string) => title.replace(/\s*\n\s*/g, ' ').trim()
const techNames: Record<string, string> = { iconFatApi: 'FastAPI', iconVueJs: 'Vue.js', iconTailwind: 'Tailwind CSS', iconNextJs: 'Next.js' }
const techName = (key: string) => techNames[key] ?? key.replace('icon', '')

const projects = ref([
    // El más reciente primero. Repositorio privado: el botón lleva al sitio publicado.
    {
      id: 6,
      title: 'Bogotando',
      description: 'Mapa de los buses de TransMilenio en Bogotá, de la ciudad completa a un bus en la calle. Hoy reproduce una hora grabada; la vista 3D y los buses en vivo, con un servicio en Go, están en desarrollo.',
      icon: bogotandoImage,
      techs: ['iconNextJs', 'iconReact', 'iconTypeScript', 'iconTailwind', 'iconGo'],
      color: '#68a063',
      category: 'Full Stack',
      githubRepositorie: '',
      demo: 'https://bogotando.vercel.app',
      status: 'in-progress',
      featured: true
    },
    {
        id: 1,
        title: 'Automatización Masiva de \nInscripciones',
        description: 'Bot de automatización de ingreso repetitivo de usuarios a la APE (Agencia Publica de Empleo), con interfaz de escritorio.',
        icon: "https://i.postimg.cc/8Cv9fJXG/atomatizacion.png",
        techs: ['iconPython', 'iconSelenium'],
        color: '#68a063',
        category: 'Backend',
        githubRepositorie: "https://github.com/SergioAndresG/Inscritos-AgenciaPublicadeEmpleo-SENA"
    },
    {
        id: 2,
        title: 'Gestor de Formatos\nF-165',
        description: 'Aplicativo web encargado de generar y gestionar reportes f-165 (Etapa Productiva).',
        icon: "https://i.postimg.cc/26mgHG97/Captura-de-pantalla-2025-10-29-111936.png",
        techs: ['iconPython', 'iconFatApi', 'iconVueJs', 'iconMySQL', 'iconTypeScript'],
        color: '#68a063',
        category: 'Full Stack',
        githubRepositorie: "https://github.com/SergioAndresG/GestorF-165"

    },
    {
      id: 3,
      title: 'Coffe - Bike \n Sistema POS para Cafetería',
      description: 'Aplicación full-stack para gestión de inventario, pedidos de los clientes y ventas.',
      icon: coffeBikeImage,
      techs: ['iconPython', 'iconFatApi', 'iconVueJs', 'iconMySQL', 'iconDocker', 'iconTypeScript'],
      color: '#68a063',
      category: 'Full Stack',
      githubRepositorie: "https://github.com/SergioAndresG/CoffeBike"

    },
    {
      id: 4,
      title: 'Automatización \nConsultas de empresas',
      description: 'Automatización que obtiene información basica de las empresas registradas en la APE.',
      icon: empresasImage,
      techs: ['iconPython', 'iconSelenium'],
      color: '#68a063',
      category: 'Backend',
      githubRepositorie: "https://github.com/SergioAndresG/ObtenerEmpresas-AgenciaPublicaDeEmpleo-SENA"

    },
    {
      id: 5,
      title: 'Mi Ser\nTienda de Vinos Artesanales',
      description: 'Catálogo web para "Mi Ser", marca de vinos artesanales elaborados con frutas colombianas en distintos sabores, con pedidos gestionados por WhatsApp.',
      icon: 'https://i.ibb.co/S4KFvy2K/Captura-de-pantalla-2026-08-11-163614.png',
      techs: ['iconVueJs', 'iconNuxt', 'iconTailwind'],
      color: '#68a063',
      category: 'Full Stack',
      githubRepositorie: "",
      status: 'in-progress'
    }
]);

// === Filtros ===
// Para un portafolio la skill de UI/UX recomienda ver todos los proyectos a la vez
// y poder filtrarlos ("Portfolio Grid"), en vez de un carrusel que muestra uno solo.
type Filter = 'todos' | 'Full Stack' | 'Backend' | 'en-progreso'
type Project = (typeof projects.value)[number]

const filter = ref<Filter>('todos')

const matches = (project: Project, option: Filter) =>
  option === 'todos' ||
  (option === 'en-progreso' ? project.status === 'in-progress' : project.category === option)

const filterOptions = computed(() =>
  ([
    { id: 'todos', label: 'Todos' },
    { id: 'Full Stack', label: 'Full Stack' },
    { id: 'Backend', label: 'Backend' },
    { id: 'en-progreso', label: 'En progreso' },
  ] as { id: Filter; label: string }[]).map((option) => ({
    ...option,
    count: projects.value.filter((project) => matches(project, option.id)).length,
  })),
)

const visibleProjects = computed(() => projects.value.filter((project) => matches(project, filter.value)))

// En dos columnas, si la última tarjeta queda sola en su fila, se centra.
const loneId = computed(() => {
  const rest = visibleProjects.value.filter((project) => !project.featured)
  return rest.length % 2 === 1 ? rest[rest.length - 1].id : undefined
})

// Aviso para lectores de pantalla: "4 proyectos de Full Stack", "2 proyectos en progreso".
const announcement = computed(() => {
  const total = visibleProjects.value.length
  const noun = total === 1 ? 'proyecto' : 'proyectos'
  if (filter.value === 'todos') return `${total} ${noun}`
  if (filter.value === 'en-progreso') return `${total} ${noun} en progreso`
  return `${total} ${noun} de ${filter.value}`
})

// Las tarjetas entran escalonadas la primera vez que se ve la sección y en cada
// cambio de filtro, no cada vez que se vuelve a pasar por ella.
const revealed = ref(false)
const stopReveal = watch(ProjectVisible, (isVisible) => {
  if (!isVisible) return
  revealed.value = true
  stopReveal()
})
</script>

<template>


    <section class="project-section" ref="sectionRef" :class="{'visible': ProjectVisible}" id="projects">
        <!-- Línea animada con scroll -->
        <div class="linea-container" >
            <hr class="linea-scroll" :class="{ visible: ProjectVisible }">
        </div>
        <!-- Header principal -->
        <div class="header" :class="{ visible }">
            <h2 class="title">Proyectos</h2>
            <p class="subtitle">
                Algunos proyectos en los que he trabajado
            </p>
        </div>

        <div class="container">
            <div class="project-filters" role="group" aria-label="Filtrar proyectos">
              <button
                v-for="option in filterOptions"
                :key="option.id"
                type="button"
                class="project-filter"
                :class="{ 'is-active': filter === option.id }"
                :aria-pressed="filter === option.id"
                @click="filter = option.id"
              >
                {{ option.label }}
                <span class="project-filter__count">{{ option.count }}</span>
              </button>
            </div>
            <p class="project-sr-only" aria-live="polite">{{ announcement }}</p>

            <!-- Al cambiar de filtro, la cuadrícula sale con un fundido corto y las
                 tarjetas nuevas entran escalonadas (ver .is-revealed). -->
            <Transition name="project-grid" mode="out-in">
            <div :key="filter" class="project-grid" :class="{ 'is-revealed': revealed }">
              <CardContainer
                v-for="(project, index) in visibleProjects"
                :key="project.id"
                class="project-card-wrap"
                :class="{ 'is-featured': project.featured, 'is-lone': project.id === loneId }"
                :sensitivity="project.featured ? 50 : 25"
                :style="{ '--i': index }"
              >
                <CardBody class="project-card" :class="{ 'in-progress': project.status === 'in-progress' }">
                  <CardItem v-if="project.featured" as="p" :translate-z="40" class="project-eyebrow">Proyecto más reciente</CardItem>
                  <CardItem as="h3" :translate-z="50" class="project-title">{{ cleanTitle(project.title) }}</CardItem>
                  <CardItem as="p" :translate-z="60" class="project-description">{{ project.description }}</CardItem>
                  <CardItem :translate-z="100" class="project-media">
                    <span v-if="project.status === 'in-progress'" class="status-badge">En progreso</span>
                    <img :src="project.icon" :alt="`Captura de ${cleanTitle(project.title)}`" loading="lazy" decoding="async">
                  </CardItem>

                  <!-- Esquinas: tecnologías a la izquierda, repositorio a la derecha -->
                  <div class="project-footer">
                    <CardItem as="ul" :translate-z="20" class="project-techs" aria-label="Tecnologías">
                      <li v-for="tech in project.techs" :key="tech">
                        <img
                          :src="projectsIcons[tech]"
                          :alt="techName(tech)"
                          :title="techName(tech)"
                          class="tech-icon"
                          width="32"
                          height="32"
                          loading="lazy"
                          decoding="async"
                        >
                      </li>
                    </CardItem>
                    <CardItem :translate-z="20" class="project-action">
                      <InteractiveHoverButton
                        v-if="project.githubRepositorie"
                        :href="project.githubRepositorie"
                        text="Ver en GitHub"
                        target="_blank"
                        rel="noopener noreferrer"
                      />
                      <InteractiveHoverButton
                        v-else-if="project.demo"
                        :href="project.demo"
                        text="Ver sitio"
                        target="_blank"
                        rel="noopener noreferrer"
                      />
                      <span v-else class="project-repo-off">
                        {{ project.status === 'in-progress' ? 'Repositorio pronto' : 'Código privado' }}
                      </span>
                    </CardItem>
                  </div>
                </CardBody>
              </CardContainer>
            </div>
            </Transition>
        </div>
    </section>
</template>

<style scoped>
.linea-container {
  display: flex;
  justify-content: center;
  margin-top: 5rem;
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
/* Header */
.header {
  text-align: center;
  margin-bottom: 2.5rem;
  opacity: 0;
  transform: translateY(-40px);
  transition: all 0.7s ease;
}
.header.visible {
  opacity: 1;
  transform: translateY(0);
}
.title {
  font-size: clamp(2rem, 5vw, 3em);
  font-weight: 700;
  color: white;
  margin-bottom: 1rem;
}
.subtitle {
  font-size: clamp(1rem, 2.5vw, 1.25rem);
  color: #cbd5e1;
  transition-delay: 150ms;
}
.project-section{
  overflow: hidden;
}
.project-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr); 
  gap: 2rem;
  padding: 1.5rem;
  margin-bottom: 0;
  transition: border-color 0.3s ease;
}
.container {
  max-width: 1170px;
  margin: 0 auto;
  padding: 0 1.4rem;
  position: relative;
  z-index: 10;
  text-align: center;
}
/* === Filtros: blanco y negro, como los botones de Proyectos === */
.project-filters {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 0.5rem;
  margin: 0 auto 0.5rem;
}

.project-filter {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  min-height: 2.75rem; /* 44px: cómodo en táctil */
  padding: 0 1.1rem;
  border: 1px solid rgba(255, 255, 255, 0.16);
  border-radius: 999px;
  background: #0a0a0a;
  color: #d4d4d4;
  font: inherit;
  font-size: 0.875rem;
  font-weight: 600;
  cursor: pointer;
  -webkit-tap-highlight-color: transparent;
  transition: background-color 0.25s ease, border-color 0.25s ease, color 0.25s ease;
}

.project-filter:hover {
  border-color: rgba(255, 255, 255, 0.4);
  color: #fafafa;
}

.project-filter.is-active {
  border-color: #fafafa;
  background: #fafafa;
  color: #0a0a0a;
}

.project-filter:focus-visible {
  outline: 2px solid #fafafa;
  outline-offset: 3px;
}

.project-filter__count {
  min-width: 1.4rem;
  padding: 0.05rem 0.4rem;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.1);
  font-size: 0.75rem;
  font-variant-numeric: tabular-nums;
  text-align: center;
}

.project-filter.is-active .project-filter__count {
  background: rgba(10, 10, 10, 0.12);
}

.project-sr-only {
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

/* === Entrada escalonada: 45ms entre tarjetas; la salida es más corta === */
.project-grid:not(.is-revealed) .project-card-wrap {
  opacity: 0;
}

.project-grid.is-revealed .project-card-wrap {
  animation: project-in 0.5s cubic-bezier(0.2, 0.7, 0.2, 1) both;
  animation-delay: calc(var(--i) * 45ms);
}

@keyframes project-in {
  from {
    opacity: 0;
    transform: translateY(18px) scale(0.98);
  }
  to {
    opacity: 1;
    transform: none;
  }
}

.project-grid-leave-active {
  transition: opacity 0.16s ease;
}

.project-grid-leave-to {
  opacity: 0;
}

.project-eyebrow {
  margin: 0 0 0.5rem;
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: #a3a3a3;
}

/* === Tarjeta 3D === */
.project-card {
  display: flex;
  flex-direction: column;
  padding: 1.5rem;
  border: 1px solid rgba(255, 255, 255, 0.14);
  border-radius: 0.75rem;
  /* Gris neutro: se separa del fondo negro y va con la paleta blanco y negro. */
  background: #171717;
  text-align: left;
  transition: border-color 0.3s ease, box-shadow 0.3s ease;
}
.project-card:hover {
  border-color: rgba(68, 162, 255, 0.35);
  box-shadow: 0 25px 50px -12px rgba(68, 162, 255, 0.18);
}
.project-card.in-progress:hover {
  border-color: rgba(245, 158, 11, 0.4);
  box-shadow: 0 25px 50px -12px rgba(245, 158, 11, 0.15);
}
.project-title {
  margin: 0;
  font-size: 1.5rem;
  font-weight: 700;
  line-height: 1.25;
  color: #44a2ff;
  text-wrap: balance;
}
.project-card:hover .project-title {
  color: #60b5ff;
}
.project-description {
  margin: 0.6rem 0 0;
  font-size: 0.95rem;
  line-height: 1.6;
  color: #cbd5e1;
}
.project-media {
  position: relative;
  width: 100%;
  margin-top: 1.25rem;
}
.project-media img {
  display: block;
  width: 100%;
  height: 240px;
  object-fit: cover;
  border-radius: 0.75rem;
  filter: brightness(0.9);
  transition: filter 0.3s ease, box-shadow 0.3s ease;
}
.project-card:hover .project-media img {
  filter: brightness(1);
  box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.6);
}
.status-badge {
  position: absolute;
  top: 0.75rem;
  right: 0.75rem;
  z-index: 3;
  display: flex;
  align-items: center;
  gap: 0.4rem;
  background: rgba(217, 119, 6, 0.9);
  color: white;
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.3px;
  padding: 0.35rem 0.75rem;
  border-radius: 10rem;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
}
.status-badge::before {
  content: '';
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: white;
  animation: pulse-dot 1.6s ease-in-out infinite;
}
@keyframes pulse-dot {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.3; }
}

/* Pie: tecnologías en una esquina, repositorio en la otra. */
.project-footer {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  margin-top: auto;
  padding-top: 1.75rem;
  transform-style: preserve-3d;
}
.project-techs {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
  margin: 0;
  padding: 0;
  list-style: none;
}
.tech-icon {
  display: block;
  width: 2rem;
  height: 2rem;
  padding: 0.35rem;
  box-sizing: border-box;
  border: 1px solid rgba(68, 162, 255, 0.3);
  border-radius: 0.5rem;
  background: rgba(68, 162, 255, 0.06);
}
.project-action {
  margin-left: auto;
}
/* Sin repositorio público: misma forma que el botón, sin interacción. */
.project-repo-off {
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

/* Destacado: el proyecto más reciente ocupa las dos columnas, con el texto a la
 * izquierda y la captura a la derecha. Debajo de 1025px es una tarjeta más. */
@media (min-width: 1025px) {
  .project-card-wrap.is-featured {
    grid-column: 1 / -1;
  }

  .is-featured .project-card {
    display: grid;
    grid-template-columns: minmax(0, 1fr) minmax(0, 1.15fr);
    grid-template-rows: auto auto auto 1fr;
    grid-template-areas:
      'eyebrow media'
      'title media'
      'desc media'
      'foot media';
    column-gap: 2.25rem;
    padding: 2rem;
  }

  .is-featured .project-eyebrow {
    grid-area: eyebrow;
  }

  .is-featured .project-title {
    grid-area: title;
    font-size: 1.875rem;
  }

  .is-featured .project-description {
    grid-area: desc;
    font-size: 1rem;
  }

  .is-featured .project-media {
    grid-area: media;
    margin-top: 0;
  }

  .is-featured .project-media img {
    height: 100%;
    min-height: 320px;
  }

  .is-featured .project-footer {
    grid-area: foot;
    align-self: end;
  }

  .project-card-wrap.is-lone {
    grid-column: 1 / -1;
    justify-self: center;
    width: calc((100% - 2rem) / 2);
  }
}

@media (max-width: 1024px) {
  .project-grid {
    grid-template-columns: 1fr;
    gap: 1.5rem;
    max-width: 720px;
    margin: 0 auto;
  }
}

@media (max-width: 768px) {
  .project-grid {
    padding: 1.5rem 0;
  }
  .project-card {
    padding: 1.25rem;
  }
  .project-title {
    font-size: 1.25rem;
  }
  .project-media img {
    height: 200px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .project-card,
  .project-media img {
    transition: none;
  }
  .status-badge::before {
    animation: none;
  }

  .project-grid .project-card-wrap,
  .project-grid:not(.is-revealed) .project-card-wrap {
    opacity: 1;
    animation: none;
  }

  .project-grid-leave-active,
  .project-filter {
    transition: none;
  }
}
</style>