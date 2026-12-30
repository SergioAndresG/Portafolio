<script setup lang="ts">
import { computed, onMounted, ref, watch } from 'vue'
import { useRevealOnScroll } from '../composables/useRevealOnScroll'
import ProjectFolder from './ui/ProjectFolder.vue'
import ProjectLightbox from './ui/ProjectLightbox.vue'

const sectionRef = ref(null)
const { isVisible: ProjectVisible } = useRevealOnScroll(sectionRef)

onMounted(() => {
    setTimeout(() => {
        visible.value = true
    }, 100)
})

const visible = ref(false)

const projectsIcons = ref<Record<string, string>>({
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
      short: 'Bogotando',
      description: 'Mapa de los buses de TransMilenio en Bogotá, de la ciudad completa a un bus en la calle. Hoy reproduce una hora grabada; la vista 3D y los buses en vivo, con un servicio en Go, están en desarrollo.',
      icon: bogotandoImage,
      techs: ['iconNextJs', 'iconReact', 'iconTypeScript', 'iconTailwind', 'iconGo'],
      color: '#68a063',
      category: 'Full Stack',
      githubRepositorie: '',
      demo: 'https://bogotando.vercel.app',
      status: 'in-progress'
    },
    {
        id: 1,
        title: 'Automatización Masiva de \nInscripciones',
        short: 'Inscripciones APE',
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
        short: 'Gestor F-165',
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
      short: 'Coffe-Bike',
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
      short: 'Consultas de empresas',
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
      short: 'Mi Ser',
      description: 'Catálogo web para "Mi Ser", marca de vinos artesanales elaborados con frutas colombianas en distintos sabores, con pedidos gestionados por WhatsApp.',
      icon: 'https://i.ibb.co/S4KFvy2K/Captura-de-pantalla-2026-08-11-163614.png',
      techs: ['iconVueJs', 'iconNuxt', 'iconTailwind'],
      color: '#68a063',
      category: 'Full Stack',
      githubRepositorie: "",
      status: 'in-progress'
    }
]);

// === Carpetas ===
// Una carpeta por categoría; al abrirla despliega sus proyectos y cada miniatura abre el visor.
// Colores: degradados de la paleta del portafolio (azul-cian y verde-cian).
type Project = (typeof projects.value)[number]

const toView = (project: Project) => ({
  id: project.id,
  title: cleanTitle(project.title),
  short: project.short,
  description: project.description,
  icon: project.icon,
  status: project.status,
  githubRepositorie: project.githubRepositorie,
  demo: project.demo,
  techList: project.techs.map((key) => ({ key, name: techName(key), icon: projectsIcons.value[key] })),
})

const folderDefs = [
  {
    id: 'full-stack',
    title: 'Full Stack',
    gradient: 'linear-gradient(89deg, #1c58a4 -11.42%, #00ccde 187.94%)',
    accent: '#00ccde',
  },
  {
    id: 'backend',
    title: 'Backend',
    gradient: 'linear-gradient(62deg, #007832 -29.08%, #33d6e5 292.94%)',
    accent: '#2bd48f',
  },
]

const folders = computed(() =>
  folderDefs.map((folder) => ({
    ...folder,
    projects: projects.value.filter((project) => project.category === folder.title).map(toView),
  })),
)

// === Visor ===
// Recorre todos los proyectos en orden (Full Stack y luego Backend): desde cualquiera se
// llega a los demás con las flechas. La carpeta del proyecto que se ve queda abierta
// detrás, para que al cerrar el visor vuelva a su miniatura.
const allProjects = computed(() =>
  folders.value.flatMap((folder) => folder.projects.map((project) => ({ ...project, folderId: folder.id, category: folder.title }))),
)

const lightbox = ref<{ index: number; source: HTMLElement } | null>(null)
const activeProject = computed(() => (lightbox.value ? allProjects.value[lightbox.value.index] : undefined))

const openProject = (folderId: string, index: number, source: HTMLElement) => {
  const start = allProjects.value.findIndex((project) => project.folderId === folderId)
  lightbox.value = { index: start + index, source }
}

const navigate = (index: number) => {
  if (lightbox.value) lightbox.value.index = index
}

const findSource = (id: number) =>
  (sectionRef.value as HTMLElement | null)?.querySelector<HTMLElement>(`[data-project-card="${id}"]`) ?? null

// Las carpetas entran escalonadas la primera vez que se ve la sección, no en cada pasada.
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
            <div class="project-folders" :class="{ 'is-revealed': revealed }">
              <div
                v-for="(folder, index) in folders"
                :key="folder.id"
                class="project-folder-wrap"
                :style="{ '--i': index }"
              >
                <ProjectFolder
                  :title="folder.title"
                  :gradient="folder.gradient"
                  :accent="folder.accent"
                  :projects="folder.projects"
                  :hidden-id="activeProject?.folderId === folder.id ? activeProject.id : null"
                  :held="activeProject?.folderId === folder.id"
                  @select="(projectIndex, el) => openProject(folder.id, projectIndex, el)"
                />
              </div>
            </div>
        </div>

        <ProjectLightbox
          :projects="allProjects"
          :index="lightbox?.index ?? null"
          :source-el="lightbox?.source ?? null"
          :find-source="findSource"
          @navigate="navigate"
          @close="lightbox = null"
        />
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
.container {
  max-width: 1170px;
  margin: 0 auto;
  padding: 0 1.4rem;
  position: relative;
  z-index: 10;
  text-align: center;
}
/* === Carpetas === */
.project-folders {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 2rem;
  max-width: 1080px;
  margin: 0 auto;
  padding: 1.5rem 1.5rem 0;
}

.project-folders:not(.is-revealed) .project-folder-wrap {
  opacity: 0;
}

.project-folders.is-revealed .project-folder-wrap {
  animation: project-in 0.6s cubic-bezier(0.2, 0.7, 0.2, 1) both;
  animation-delay: calc(var(--i) * 90ms);
}

@keyframes project-in {
  from {
    opacity: 0;
    transform: translateY(24px) scale(0.98);
  }
  to {
    opacity: 1;
    transform: none;
  }
}

@media (max-width: 860px) {
  .project-folders {
    grid-template-columns: minmax(0, 1fr);
    gap: 1.5rem;
    max-width: 560px;
    padding: 1rem 0 0;
  }
}

@media (prefers-reduced-motion: reduce) {
  .project-folders .project-folder-wrap,
  .project-folders:not(.is-revealed) .project-folder-wrap {
    opacity: 1;
    animation: none;
  }
}
</style>
